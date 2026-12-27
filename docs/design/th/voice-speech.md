# การอ่านออกเสียง การป้อนด้วยเสียง การโทรเสียง และ ASR แบบสตรีมบนเครื่อง

หน้าที่: กำหนดโปรโตคอลและสัญญาด้านสถานะของ TTS/ASR บนคลาวด์ของ DeepSeek (ทั้งต่อตรงและผ่าน Bridge proxy) การอ่านออกเสียงทีละประโยค การโทรเสียงแบบ full-duplex และแบ็กเอนด์ถอดเสียงแบบสตรีม Sherpa-ONNX บนเครื่อง Android ส่วนสัญญาแชนเนลฝั่ง HarmonyOS ดูที่ [../harmonyos/th/voice-and-speech.md](../harmonyos/th/voice-and-speech.md)

## เส้นทางไฟล์หลัก

| โมดูล | เส้นทาง |
|---|---|
| คอนโทรลเลอร์อ่านออกเสียง/โทรเสียง และไปป์ไลน์เสียง | `app/lib/speech/` (`deepseek_speech.dart`, `read_aloud.dart`, `speech_audio.dart`), `app/lib/ui/speech/voice_call_page.dart` |
| การป้อนด้วยเสียงและ ASR แบบสตรีมบนเครื่อง | `app/lib/voice/`, `app/lib/state/{voice,streaming_asr,streaming_pcm}_state.dart`, `app/lib/ui/chat/voice/` |
| ไคลเอนต์และ Bridge proxy | `packages/dsh_client/lib/src/speech_api.dart`, `runtime/bridge/dsh-go-bridge/lib/speech.js` |
| ระบบเสียงและการรับเสียงเนทีฟ Android | `app/android/app/src/main/kotlin/io/github/ccch1mneyyy/dsh_app/{speech,voice}/` |

## 1. อินเทอร์เฟซเสียง DeepSeek และลำดับความสำคัญของข้อมูลรับรอง

- **คุณลักษณะความสามารถ**: TTS สังเคราะห์ไปส่งกลับไปเป็น PCM ดิบ `24 kHz / 16-bit / mono` (รองรับการสังเคราะห์แบบสตรีมผ่าน WebSocket ด้วย) ไม่รองรับการปรับความเร็วเสียงและการเล่นต่อจากจุดค้าง ส่วน ASR คืนผลทั้งก้อนเป็น `{text, duration_ms}` ไม่มีผลลัพธ์ระหว่างทาง
- **ลำดับการเลือกข้อมูลรับรอง** (`deepseek_speech.dart` แคชผลตรวจความสามารถของ Bridge ไว้ 2 นาทีต่อการเชื่อมต่อ):
  1. **การล็อกอินบัญชี DeepSeek** (token อยู่ในเอนจินเท่านั้น เรียกผ่าน Bridge `POST /dsh-go/v1/speech` ชื่อความสามารถ `speech` ถ้าต้นทางปฏิเสธจะถอยกลับและแจ้ง `speech/sign-in-required`)
  2. **DeepSeek API Key ในการตั้งค่าแอป** (ต่อตรงไป `api.deepseek.com`)
  3. **Key ที่ตั้งค่าไว้บนโฮสต์** (ให้ Bridge อ่านจาก `DEEPSEEK_API_KEY`)
  4. ถ้าไม่มีเลยจะแจ้งให้ล็อกอินหรือกรอก Key

## 2. เงื่อนไขการอ่านออกเสียงและการโทรเสียง

- **อ่านออกเสียงได้ทีละรายการเดียว (`read_aloud.dart`)**: ณ เวลาหนึ่งอ่านได้แค่คำตอบเดียว ถ้าส่งข้อความใหม่ เปลี่ยนบทสนทนา หรือเข้าโหมดโทรจะหยุดทันที ก่อนส่งเข้า TTS ต้องผ่าน `speakable()` เพื่อตัดบล็อกโค้ด ตาราง รูปภาพ และ URL ออก (พร้อมเปิด `filter_markdown` ฝั่งเซิร์ฟเวอร์) ชิ้นแรกส่งทันทีที่เจอจบประโยคแรกและยาว ≥8 ตัวอักษร (ลดเวลารอเสียงแรก) ชิ้นถัดๆ ไปตัดราว ~120 ตัวอักษรต่อชิ้น (≤300 ตัวอักษร) และดึงล่วงหน้าได้ไม่เกิน 2 ชิ้น
- **การโทรเสียง**: ใช้การจับช่วงหยุดพูดจากพลังงานเสียง (`quick`/`normal`/`patient`) ร่วมกับระดับเสียงที่กำลังเล่น (`playLevel`) เพื่อรองรับการพูดแทรก (barge-in duck) ไม่ใช้นาฬิกาจริงมาเดาระยะที่ฟังไปแล้ว

## 3. แบ็กเอนด์ถอดเสียงแบบสตรีมบนเครื่อง (Android Sherpa-ONNX)

- **สัญญา Provider**:
  - `streamingAsrModelProvider`: จัดการ `download/cancel/delete/refresh` ก่อนลบโมเดลต้องหยุดเส้นทางคู่ขนาน PCM และตัวถอดเสียง พร้อมรอให้การดาวน์โหลดลงดิสก์จบก่อน
  - `streamingAsrManifestProvider`: รองรับการสลับแหล่งดาวน์โหลด แต่บังคับตรวจค่า SHA-256 คงที่อย่างเคร่งครัด
  - `streamingAsrProvider`: รันอินเฟอเรนซ์ใน Dart isolate ระยะยาว `StreamingAsrPartial` คือสมมติฐานของช่วงปัจจุบัน และพอได้ `StreamingAsrFinal` จะรีเซ็ตสตรีมอัตโนมัติ (เงียบจบประโยค 1.0 วินาที ยาวสุดต่อช่วง 110 วินาที)
  - `streamingPcmCaptureProvider`: เปิดเฉพาะเส้นทางคู่ขนาน PCM เท่านั้น ไม่แย่งไมโครโฟนหรือขอสิทธิ์แยกเอง
- **แชนเนลเนทีฟ (`dsh/voice` + `dsh/voice/events`)**:
  - `streamingPcm({source: 'call'|'dictation', pcmSession})` เพื่อเปิด / `{pcmSession}` เพื่อหยุด อีเวนต์ที่ส่งออกมาคือ `{type: 'pcm', bytes: Uint8List(640), rate: 16000, source, pcmSession}` (ถ้าอุปกรณ์ถอยไปใช้ 48/44.1 kHz จะรีแซมเปิลต่อเนื่องให้เป็น 16 kHz / 20 ms)
  - `voicePlatformEvents` แชร์การ subscribe เนทีฟเส้นเดียว ปิดการส่ง PCM ไว้เป็นค่าเริ่มต้น เฟรมค้างคิวหลังจากปิดใช้งาน ปิดไมค์ หรือปลด session เก่าแล้วจะทิ้งทันที
- **โมเดลและรันไทม์**: `sherpa-onnx-streaming-zipformer-bilingual-zh-en-2023-02-20` (Apache-2.0 ติดตั้งเฉพาะไฟล์ ONNX int8 3 ไฟล์ + tokens) และแชร์ไลบรารี ORT ตัวเดียวกับแอป

## คำสั่งตรวจสอบขั้นต่ำ

```bash
(cd app && flutter test test/speech/ test/voice/)
node --test runtime/tests/*speech*.test.mjs
```
