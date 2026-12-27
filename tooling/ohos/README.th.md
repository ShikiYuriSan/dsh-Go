# tooling/ohos

ชุดเครื่องมือสำหรับ HarmonyOS ครอบคลุมการตรวจคอมไพล์ ArkTS แบบเข้มงวด การแพ็กและตรวจบัญชี HAP การแพตช์ไลบรารีที่พึ่งพา และเกตตรวจสอบครบชุด วิธีรันเกตแบบจุดเข้าเดียวดูใน [GATES.th.md](GATES.th.md) ภาพรวมโปรเจกต์ดูใน [app/ohos/README.th.md](../../app/ohos/README.th.md)

## เครื่องมือหลัก

- `check-arkts.sh` / `build-hap.sh` / `audit-hap.py` / `device.sh`: คอมไพล์ ArkTS เข้มงวด ประกอบ HAP ตรวจบัญชี ELF/รันไทม์ทีละรายการ และเซ็นชื่อติดตั้งลงเครื่องจริง
- `run-gates.sh` / `run-gates.py`: เกตตรวจสอบออฟไลน์แบบจุดเข้าเดียวสำหรับ OHOS (รายละเอียดดูใน [GATES.th.md](GATES.th.md))
- `make-launcher-icons.py`, `bundle-companion-pack.py`, `build-linux-assets.py`, `vendor_platform_switches.py`, `patch_framework.py`: เครื่องมือเตรียมไอคอน แพ็กเพื่อนคู่ใจ แอสเซต Linux และกิ่งแพลตฟอร์มของเฟรมเวิร์ก Flutter

## การแพ็กปล่อยเวอร์ชันบน CI (`ci/`)

- หลังออก Release บนคลังสาธารณะ `.github/workflows/ohos-release-dispatch.yml` จะส่ง commit SHA เต็มที่รวมเข้า `main` แล้วไปยังคลังบิลด์ส่วนตัว `ccch1mneyyy/dsh-go-ohos-build` (ตั้งค่า `harmony-hap.yml` กับ fine-grained Secret `OHOS_BUILD_DISPATCH_TOKEN`)
- คลังส่วนตัวจะคอมไพล์ Dart AOT บน macOS แล้วรัน `ci/package-hap.sh` (เรียก `check-arkts.sh --full --hms-stubs` คู่กับ `audit-hap.py`) บน self-hosted Linux runner ที่ติดป้าย `harmony,dsh-go-ohos-build` เพื่อผลิต HAP แบบไม่เซ็นชื่อสำหรับไซด์โหลดชื่อ `dsh-go-ohos-<sha>-unsigned-hap` ส่วนการเซ็นชื่อและติดตั้งลงเครื่องจริงยังทำบนเครื่องผู้ดูแล (ดูใน [docs/design/harmonyos/th/first-device.md](../../docs/design/harmonyos/th/first-device.md))
- Linux runner ต้องติดตั้ง JDK, CMake, Ninja, OpenHarmony API 26 SDK พร้อมตั้งค่า `OHOS_SDK`, `DSH_OHOS_NATIVE_LIBS` และ `DSH_NODE_HEADERS` **สคริปต์ปล่อยเวอร์ชันทางการบังคับ**ให้มี `libdsh_image_codec.so` อยู่ใน `DSH_OHOS_NATIVE_LIBS` (ดูสูตรบิลด์ใน [runtime/ohos/image/BUILD.zh.md](../../runtime/ohos/image/BUILD.zh.md)) ถ้าขาดจะล้มเหลวทันที

## แพตช์ตายตัวสำหรับไลบรารีต้นน้ำ (`fork-fixes/` และ `embedding-fixes/`)

- **`fork-fixes/` (`prepare-forks.py`)**: เรียกใช้ออฟไลน์จาก `check-arkts.sh` และ `build-hap.sh` ตรวจลายนิ้วมือของต้นน้ำรุ่นที่ล็อกไว้ก่อนแล้วค่อยแพตช์ `webview_flutter_ohos` (`v4.13.1-ohos-1.0.2`):
  1. เปลี่ยนค่าเริ่มต้นของ `onSslErrorEventReceive` เป็น `handleCancel()` (ไม่ปล่อยผ่านใบรับรองผิดพลาดแบบไร้เงื่อนไขอีกต่อไป)
  2. เปลี่ยนค่าเริ่มต้นและกรณีไม่รู้จักของ `mixedMode` ใน WebView ใหม่เป็น `None` (`2`)
  3. เปิดให้เข้าถึง `darkMode` (ติดตามผ่าน `@State` โดยไม่ตั้ง `forceDarkAccess`) และคอลแบ็ก `onRenderExited` เพื่อให้ `IslandsPlugin.ets` ใช้งาน
- **`embedding-fixes/` (`prepare-pasteboard.py`)**: ใช้ดิฟฟ์ออฟไลน์ 3 รายการกับ Flutter embedding HAR ต้นน้ำรุ่นที่ล็อกไว้ตาม `pasteboard-settlement.json` (พร้อมไฟล์ล็อกแฮช [LICENSE.flutter_har_zip.md](embedding-fixes/LICENSE.flutter_har_zip.md)): การปิดจบ Promise ของตัวช่วยวางข้อความ IME, เอฟเฟกต์สั่นสำเร็จรูป และการปิดจบการคิวรีคลิปบอร์ดผ่านช่องทางแพลตฟอร์ม

## คำประกาศ HMS ขั้นต่ำแบบไม่เป็นทางการ (`hms-stubs/`)

- ใช้เฉพาะตอนรัน `check-arkts.sh --hms-stubs` เพื่อคอมไพล์ฝั่งคนเรียกแบบสแตติกบน OpenHarmony SDK สาธารณะ (ครอบคลุม Share, Speech/TTS, PDF, Scan Kit และ `productViewManager` ของ AppGallery Kit)
- สคริปต์เตรียมการจะแตกคำประกาศลงในสำเนาทำงานส่วนตัวเท่านั้น ไม่แตะต้อง SDK ต้นฉบับเด็ดขาด และปฏิเสธไม่เขียนทับคำประกาศชื่อเดียวกันที่มีอยู่ใน SDK เดิม การคอมไพล์ได้ 0 errors จะลงบันทึกเป็น `UNCOMPILED_HMS` เสมอ ไม่ใช่ผลคอมไพล์จาก HMS SDK ทางการหรือพฤติกรรมบนเครื่องจริง รันเทสต์เฉพาะจุดได้ที่ `python3 tooling/ohos/tests/prepare-hms-sdk.test.py`
