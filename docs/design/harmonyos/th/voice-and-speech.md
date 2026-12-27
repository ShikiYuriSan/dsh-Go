# สัญญาเสียงพูด อ่านออกเสียง สายสนทนา และคำบรรยายสดบน HarmonyOS

เอกสารนี้รวบรวมสัญญาโปรโตคอลและกฎแยกทรัพยากรฝั่ง HarmonyOS สำหรับการรับเสียงพูด (`dsh/voice`) การอ่านออกเสียงพร้อมเล่น/รับเสียงสายสนทนา (`dsh/speech`) และคำบรรยายสดออฟไลน์ของระบบ (`dsh/streaming_asr`) รายละเอียดระดับล่างของแบ็กเอนด์ PCM เนทีฟสำหรับอ่านออกเสียงดูเพิ่มเติมใน [speech-pcm.md](speech-pcm.md)

## 1. การแบ่งหน้าที่ซอร์สโค้ด (`app/ohos/entry/src/main/ets/plugins/`)

| โมดูล | หน้าที่ |
|---|---|
| `VoicePlugin.ets` / `OhosVoiceRecorder.ets` | จุดเข้าของ `dsh/voice` สำหรับพิมพ์ด้วยเสียง อัดเสียง และแยกสาย `streamingPcm` (`pcm`/`pcmReset`) |
| `SpeechPlugin.ets` / `OhosSpeechCall.ets` | MethodChannel สองทาง `dsh/speech` จ่ายงานทั้ง 13 เมธอดอ่านออกเสียง/สายสนทนา จัดการ duck เมื่อโดนขัดจังหวะ และเปิดจอค้างไว้ขณะอยู่เบื้องหน้า |
| `OhosCallCapture.ets` / `CallEnergyGate.ets` / `VoicePcmTap.ets` | ตัวรับเสียงสายสนทนาด้วย `AudioCapturer` เดี่ยว (เฟรม 640B, pre-roll 300ms, เพดาน WAV 110s) ตรวจจับจังหวะหยุดพูดด้วยพลังงานเสียงระดับ `quick`/`normal`/`patient` ที่ใช้ค่าคงที่เดียวกับ Android และแยกสาย PCM แบบสมาชิกเดียว |
| `StreamingAsrPlugin.ets` | คำบรรยายสดออฟไลน์ของระบบ `dsh/streaming_asr` (รับข้อมูลจาก `VoicePcmTap`) |

## 2. การรับเสียงพูดและอัดเสียง (`dsh/voice` + `dsh/voice/events`)

ฝั่งเรียกใช้: `app/lib/ui/chat/voice/voice_bridge.dart`, `voice_controller.dart`

- **เมธอด**:
  - `capabilities`: คืน `{recognizer, recorder, systemUnreliable, environmentId}` (รายงาน `recognizer` เฉพาะเมื่อสร้าง recognizer factory สำเร็จ ส่วนการอัดเสียงตรวจจาก `SystemCapability.Multimedia.Audio.Core`)
  - `permission` / `requestPermission` / `openSettings`: ตรวจหรือขอสิทธิ์ `MICROPHONE` (คืน `blocked` เฉพาะเมื่อถูกปฏิเสธและ `dialogShownResults[0] === false`) ส่วน `openSettings` ใช้ `requestPermissionOnSetting`
  - `startRecognizer(sessionId)`: ค่าเริ่มต้นคือ `zh-CN` ถ้าระบุภาษาอื่นชัดเจนจะคืน `details.code = 12`
  - `startRecorder(sessionId, maxSeconds)`: จำกัดความยาว `1–600s` (16 kHz / โมโน / PCM16LE WAV)
  - `stop` / `cancel`: `stop` จบการถอดเสียง (ข้อความสุดท้ายส่งผ่านอีเวนต์) หรือรอคืนทรัพยากรจริงแล้วค่อยคืน WAV `Uint8Array` (ถ้าอัดว่างเปล่าคืน `null`) ส่วน `cancel` บล็อกอีเวนต์เก่าก่อนแล้วค่อยรอปล่อยทรัพยากรจริง (ถ้าปล่อยพลาดให้คงการครอบครองไว้เพื่อลองใหม่ภายหลัง)
- **สตรีมอีเวนต์ (`dsh/voice/events`)**: ทุกอีเวนต์ต้องแนบตัวเลข `sessionId` ประเภทประกอบด้วย `level`, `partial`, `final`, `error`, `limit`, `end`
- **ข้อจำกัดทรัพยากรร่วม**: การพิมพ์ด้วยเสียงทั่วไป การรับเสียงสายสนทนา และการอัดเสียงผ่านปลั๊กอินสื่อ ใช้สัญญาเช่าไมค์จริงตัวเดียวในโพรเซสคือ `VoiceMicLease` ร่วมกัน ส่วนการถอดเสียงระบบ (`HmsVoiceRecognizer`) กับคำบรรยายสด (`HmsStreamingAsr`) ใช้โทเค็นสิทธิ์เข้าใช้เอนจิน ASR ตัวเดียวร่วมกัน (ตัวถอดเสียงที่อุ่นเครื่องไว้แบบว่างอยู่ยอมสละสิทธิ์ให้ได้ แต่ถ้ากำลังทำงานอยู่จะคืน `busy` ให้กัน)

## 3. การอ่านออกเสียงและสายสนทนา (`dsh/speech`)

`dsh/speech` เป็น MethodChannel สองทาง (ฝั่งเนทีฟเรียกกลับผ่าน `invokeMethod('event', map)` ไม่มี EventChannel แยก)

### 3.1 การเล่น PCM และระดับเสียงสายสนทนา

- `open(id, rate, call, levels)`: บังคับ `24 kHz / mono / PCM16LE` (อัตราสุ่มอื่นคืน `false` ก่อนสร้าง renderer) ถ้า `call=true` ใช้ `STREAM_USAGE_VOICE_COMMUNICATION` และเรียก `setDefaultOutputDevice` ก่อน `start` (ค่าเริ่มต้นเป็น `SPEAKER` ภายในมี `setSpeaker` สลับเป็น `EARPIECE` ได้ แต่ถ้าเสียบหูฟังเส้นทางฮาร์ดแวร์จะได้สิทธิ์ก่อน)
- `write` / `waiting` / `end` / `stop` / `duck`: คงคิว backpressure แบบมีเพดานและการลดเสียง `0.25`/`1.0` พอเรียก `stop` จะยกเลิกงานวัดระดับเสียงทันทีแล้วรอปล่อยทรัพยากรจริง
- อีเวนต์ `playLevel`: เมื่อ `levels=true` จะเช็ก `getAudioTimestampInfoSync().framePos` ของ API 19 ให้มั่นใจก่อนว่าแต่ละหน้าต่าง 40ms (960 ตัวอย่าง) ออกเสียงจริงแล้วจึงรายงาน `{id, value}` (แปลง signed RMS ผ่านช่วง `(-50, -10) dBFS` ให้อยู่ในช่วง `0..1`) ห้ามใช้จำนวนไบต์ที่ส่งเข้า `writeData` หรือเวลานาฬิกาเครื่องมาประมาณความคืบหน้าการฟัง ถ้าส่ง PCM ไปแล้วเกิด `outputDeviceChangeWithInfo` หรือ `framePos` ถอยหลัง ให้จบการเล่นรอบนั้นด้วย `error` ทันทีเพื่อกันการสะสมค่าผิดพลาด ภายในคอลแบ็ก `writeData` ทำแค่คัดลอกหน่วยความจำและสะสมค่าเท่านั้น ห้ามเรียก timestamp/MethodChannel/AudioRenderer API

### 3.2 การรับเสียงสายสนทนาและการพูดแทรก

- `callStart(bargeIn, pause)`: คืน `ok` เฉพาะเมื่อสิทธิ์ไมโครโฟน `VoiceMicLease` และการเปิดหน้าจอค้างไว้ในเบื้องหน้าพร้อมครบทั้งหมด ไม่อย่างนั้นจะคืน `permission`, `microphone` หรือ `unavailable` อย่างชัดเจน
- ตัวรับเสียงใช้ `AudioCapturer` เดี่ยวส่งออกเฟรมขนาด 640 ไบต์ มี pre-roll 300ms และเพดาน WAV 110s ในตัว ผ่าน `CallEnergyGate` ตรวจจับจังหวะหยุดพูด 3 ระดับ (`quick`/`normal`/`patient`) แล้วส่งต่อทาง `VoicePcmTap` ให้คำบรรยายสดรับไปใช้แบบสมาชิกเดียว (ไม่ต้องจองไมค์เพิ่ม)

## 4. คำบรรยายสดออฟไลน์ของระบบ (`dsh/streaming_asr`)

เป็นช่องทางที่เพิ่มเฉพาะ HarmonyOS (ฝั่ง Android ใช้ Dart isolate / sherpa FFI) โดยอาศัยการถอดเสียงภาษาจีนกลางแบบออฟไลน์ของ Core Speech Kit รับข้อมูลจาก PCM tap ของตัวรับเสียงสายสนทนา ไม่ต้องดาวน์โหลดโมเดลเพิ่มหรือพึ่ง NDK

| จุดเข้า / อีเวนต์ | เพย์โหลด | ข้อจำกัด |
|---|---|---|
| `start` | `{run}` (จำนวนเต็มบวกปลอดภัยที่เพิ่มขึ้นเรื่อย ๆ) | ต้องอยู่บน Ability เบื้องหน้า และรอให้เอนจินเก่ายืนยัน `shutdown` เสร็จก่อนค่อยจัดสรรเอนจินใหม่ |
| `feed` | `{run, bytes: Uint8Array(640)}` | 16 kHz / mono / PCM16LE คัดลอกทันที คิวรอได้สูงสุด 50 เฟรม ถ้าล้นให้แจ้ง `error` ชัดเจน ห้ามทิ้งเฟรมเงียบ ๆ |
| `stop` | `{run, finalize}` | `finalize=false` ทำให้ผลลัพธ์เก่าหมดอายุทันทีพร้อมล้างคิวรอเขียน ส่วน `true` เขียนคิวที่รับไว้ให้ครบ รอคอลแบ็กแล้วค่อย `shutdown` |
| `event` | `{run, type: 'partial'\|'final', text}` หรือ `{run, type: 'error', reason}` | `text` คือข้อความของประโยคปัจจุบัน ไม่ใช่ข้อความสะสมทั้งรอบ ถ้าพลาดให้ส่งทางสาย error ห้ามปลอมเป็นข้อความถอดเสียง |

แฮนเดิลจริงแยกอิสระจากเซสชันเชิงตรรกะฝั่ง Flutter ถ้า `shutdown` ไม่สำเร็จจะยึดโทเค็น ASR ร่วมไว้ไม่จัดสรรเอนจินตัวที่สอง แล้วรอให้ `stop` แบบเจาะจงหรือ `start` รอบถัดไปลองเก็บกวาดซ้ำ
