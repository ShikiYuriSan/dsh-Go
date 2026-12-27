# ภาพรวมรันไทม์ในเครื่องบน HarmonyOS

เวอร์ชัน HarmonyOS ใช้หน้าตา UI และโปรโตคอล Flutter/Dart ชุดเดียวกับ Android แต่เปลี่ยนฝั่งโฮสต์มาเป็น ArkTS (`app/ohos/`) เอนจินในเครื่องรันเป็น Node 24.22.1 (`--jitless`) ในโพรเซสเดียวกัน (`runtime/ohos/`) เปลี่ยนการควบคุมมือถือเป็นการสั่งงานระบบ (`app/ohos/entry/src/main/ets/phone/`) และรองรับสภาพแวดล้อม Linux แบบเลือกติดตั้งเพิ่มได้ด้วย (TinyEMU guest อยู่ที่ `runtime/ohos/linux/`) ความต่างฝั่งผู้ใช้ดูได้ใน `docs/guide/harmony/`

## ภาพรวมสถาปัตยกรรม

```mermaid
flowchart TD
  Flutter["โปรโตคอลและ UI ร่วมฝั่ง Flutter"] --> Ark["โฮสต์ ArkTS และ MethodChannel"]
  Flutter --> Remote["โฮสต์ระยะไกล (SSH / Relay / WebRTC)"]
  Ark --> Installer["ติดตั้งจากไฟล์เดียว runtime.zip พร้อมตรวจทุกไฟล์"]
  Installer --> Tree["โครงสร้างรันไทม์ส่วนตัวของแอป"]
  Ark --> Lazy["โหลด NativeHost แบบไดนามิกเมื่อใช้งานครั้งแรก"]
  Lazy --> Host["libdsh_host.so (Ark N-API)"]
  Host -->|"C ABI dsh_node_start / stop"| Node["libnode.so (เธรดเอนจินแยก)"]
  Tree --> Node
  Node --> Services["DSH / โพรเซสเสมือน / Publication / Lifecycle / Capabilities"]
  Services -->|"HTTP / WS ยืนยันตัวตนผ่าน loopback"| Flutter
```

- **บิลด์และเกตตรวจสอบ**: ขั้นตอนบิลด์และติดตั้งดูใน [`app/ohos/README.th.md`](../../../../app/ohos/README.th.md) คอมไพล์ ArkTS แบบเข้มงวดใช้ `tooling/ohos/check-arkts.sh` ส่วนเกตตรวจสอบครบชุดรันผ่าน `tooling/ohos/run-gates.sh` ([`GATES.th.md`](../../../../tooling/ohos/GATES.th.md))
- **หลักการแพตช์เอนจิน**: ยึดลำดับใน `runtime/patches/series` เป็นแหล่งเดียว โดย `targetSets.ohos` ใน `pins.json` จะซ้อนแพตช์ทับกลุ่ม `ohos-*` ต่อท้ายสายแพตช์ร่วมของ Android และห้ามกระทบไบต์หรือพฤติกรรมรันไทม์ฝั่ง Android เด็ดขาด
- **ขอบเขตความสามารถ**: เวอร์ชัน HarmonyOS ไม่รองรับการควบคุมมือถือผ่าน Accessibility สัตว์เลี้ยง/แถบลอยนอกแอป การอนุมัติตรงจากแถบแจ้งเตือน การอัปเดตตัวเองในแอป และการติดตั้งปลั๊กอินในเครื่องผ่าน pnpm (เปิด-ปิดปลั๊กอินที่ติดมากับแพ็กเกจได้ หรือเชื่อมคอมพิวเตอร์เพื่อจัดการแทน)

## สารบัญเอกสาร (ดัชนีครบทั้งโฟลเดอร์)

| เอกสาร | เนื้อหา |
|---|---|
| [runtime-architecture.md](runtime-architecture.md) | สัญญาโฮสต์ Node ในโพรเซสเดียวกัน การแยกสัญลักษณ์ N-API ไลบรารีเนทีฟใน HAP และไฟล์เดียว `runtime.zip` โครงสร้างโฟลเดอร์คงที่ การติดตั้งสกิลที่ระบบดูแล รายการความสามารถ (`/dsh-go/v1/runtime-capabilities`) การกู้คืนสถานะเบื้องหน้า/เบื้องหลัง และการปฏิเสธติดตั้งปลั๊กอิน |
| [platform-channels.md](platform-channels.md) | สัญญา MethodChannel / EventChannel ฝั่ง ArkTS ทั้งหมด: เครือข่าย แอปและดีปลิงก์ ไฟล์/อัลบั้ม/PDF/ไฟล์แนบ/ตัวเลือกไฟล์ WebView ไฟล์และสื่อของปลั๊กอินเนทีฟ การแจ้งเตือน การแชร์ผ่าน HMS ประสิทธิภาพและวินิจฉัย พิกัดคีย์บอร์ด เล่นวิดีโอ ชอร์ตคัตรูปภาพ และการ์ดเพื่อนคู่ใจบนหน้าจอโฮม |
| [voice-and-speech.md](voice-and-speech.md) | การพิมพ์ด้วยเสียงและอัดเสียง (`dsh/voice`) การอ่านออกเสียงและเล่น PCM สายสนทนา (`dsh/speech`) การรับเสียงสายสนทนาพร้อมตรวจจับจังหวะหยุดพูดด้วยพลังงานเสียง และคำบรรยายสดออฟไลน์ของระบบ (`dsh/streaming_asr`) |
| [speech-pcm.md](speech-pcm.md) | สัญญาระดับล่างของแบ็กเอนด์ PCM เนทีฟสำหรับอ่านออกเสียง (อินพุตตรวจสอบของ `runtime/tests/ohos/pcm-stream-native.py` — ต้นฉบับล็อกแฮชห้ามแก้ไข) |
| [first-device.md](first-device.md) | คู่มือลงมือจริงในการเซ็นชื่อและไซด์โหลด HAP จาก Linux ลงเครื่อง HarmonyOS พร้อมวิธีเก็บล็อกและตรวจแอนิเมชัน |
| [distribution-builds.md](distribution-builds.md) | ไฟล์เซ็นชื่อและการตัดสิทธิ์แบบจำกัดสำหรับบิลด์ดีบัก บิลด์เจาะจงอุปกรณ์ (`device`) และบิลด์ลงสโตร์ (`store`) |
| [device-validation.md](device-validation.md) | รายการตรวจสอบบนเครื่องจริง เกตบิลด์ และรูปแบบบันทึกผลการอนุมัติปล่อยผ่าน |
