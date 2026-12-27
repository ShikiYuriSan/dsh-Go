# โปรเจกต์ iOS

ใช้ Flutter 3.47.7, Xcode 26 (CI ใช้ 26.6) และรองรับขั้นต่ำ iOS 15 การจัดการแพ็กเกจใช้ Swift Package Manager (ไม่มี CocoaPods `Podfile`) ตารางตรวจความครอบคลุมช่องทางเนทีฟดูใน [tooling/ios/CHANNEL_COVERAGE.md](../../tooling/ios/CHANNEL_COVERAGE.md) ส่วนสัญญาการควบคุมมือถือดูใน [tooling/ios/phone-control/UI-CONTRACT.md](../../tooling/ios/phone-control/UI-CONTRACT.md)

## การคอมไพล์บน Mac

ถ้าต้องการใช้เอนจินในเครื่องให้เตรียมไว้ก่อนหนึ่งครั้ง (ต้องมี Python 3.11+ และอินเทอร์เน็ต ผลลัพธ์จะเขียนลง `app/ios/Engine/` ที่ตั้ง ignore ไว้ ถ้าข้ามขั้นนี้ก็ยังคอมไพล์ได้ แต่จะต่อได้แค่โฮสต์ระยะไกล):

```sh
tooling/ios/prepare-engine.sh
cd app && flutter pub get && open ios/Runner.xcworkspace
```

- **การเซ็นชื่อและ App Group**: ใน Xcode เลือก Team เดียวกันให้ทั้ง `Runner` และ `ShareExtension` (การเซ็นชื่ออัตโนมัติจะลงทะเบียน App Group ให้เอง) ถ้าใช้ Personal Team แบบฟรี (อายุ 7 วัน สูงสุด 3 เครื่อง ไม่มี Push) แล้วลงทะเบียน App Group ไม่ได้ ให้ถอด `ShareExtension` กับไฟล์ `.entitlements` ทั้งสองชุดออกชั่วคราวได้
- **การเปลี่ยน Bundle ID**: ต้องแก้ให้ตรงกันทั้ง 3 จุด คือ `PRODUCT_BUNDLE_IDENTIFIER` ของทั้งสอง target, App Group ในไฟล์ `.entitlements` ทั้งสองชุด และค่า `group` ใน `ShareExtension/ShareInbox.swift` (ID ของส่วนขยายต้องขึ้นต้นด้วย ID ของแอปหลัก)
- **คอมไพล์ลงเครื่องจริงและแบบไม่เซ็นชื่อ**:

```sh
flutter run --release -d <device>
flutter build ios --simulator --debug
flutter build ios --release --no-codesign
```

## Framework เอนจินและโครงสร้าง guest ของ iSH

- **Node Addon Framework**: `build-engine-native.sh` ส่งออก addon สองตัวเป็น `DshFlock.framework/DshFlock` และ `DshRequireBuiltin.framework/DshRequireBuiltin` แล้วฝังเข้า `Frameworks/` พร้อมกับ `DshNodeHost.framework` ตัว `embed-engine.sh` จะตรวจเลย์เอาต์ของไฟล์ ZIP ที่เตรียมไว้ ถ้าเจอเลย์เอาต์เก่าหรือไฟล์หายจะสั่งพลาดทันทีพร้อมให้รัน `prepare-engine.sh` ใหม่ ส่วน framework แบบไม่เซ็นชื่อจาก `CODE_SIGNING_ALLOWED=NO` ต้องเซ็นใหม่ทั้งชุดก่อนติดตั้ง
- **Linux ทางเลือกผ่าน iSH (`DshGuest.framework`)**: บิลด์จาก `OpenMinis/ish-arm64` รุ่นที่ล็อกไว้ด้วย `tooling/ios/build-ish.sh <iphoneos|iphonesimulator> <out>` (ครั้งแรกต้องรัน `brew install llvm lld meson ninja` แล้วเพิ่ม LLVM/lld เข้า `PATH` รายละเอียดดูใน [tooling/ios/ish/README.md](../../tooling/ios/ish/README.md)) ระบบแคชไว้ที่ `Engine/build/<sdk>/guest` โดยจับคู่จากค่า SHA-256 ของอินพุตกับทูลเชน และขั้นตอน Archive จะปฏิเสธโค้ดเนทีฟเปลือยที่อยู่นอก framework

### สัญญา Shell ของ Linux ทางเลือก

- ตอนที่ยังไม่ติดตั้ง Linux คำสั่งจะรันผ่าน `just-bash` คู่กับ Node Worker ของเอนจิน แต่พอติดตั้งและผูกกับ native owner ที่เชื่อถือได้แล้ว สคริปต์ทั่วไปทั้งชุดจะส่งให้ iSH รัน (`/bin/sh` Alpine ash โดย `git`/`rg`/`jq` ฯลฯ อิงตามที่มีจริงใน guest) ถ้าขาดแพ็กเกจหรือพังจะแจ้ง error ตรง ๆ ไม่แอบถอยไปใช้แบ็กเอนด์เสมือนเงียบ ๆ
- เมานต์โฟลเดอร์โฮสต์เข้าไปเฉพาะ `/workspace` กับ `/tmp` ส่วนตัว ต่อให้เปิด `danger-full-access` ก็เจาะออกนอกแซนด์บ็อกซ์ iOS ไม่ได้ คำสั่ง `node script.mjs` ที่ระบุชัดเจนแบบสแตติกยังวิ่งบน Node Worker ของเอนจิน ส่วนสคริปต์ที่ผสมคำสั่ง guest หรือรันแบบไดนามิกจะปฏิเสธทันที

ตรวจรีเกรสชันแบบออฟไลน์ (ไม่สตาร์ต iSH):

```sh
npm ci --ignore-scripts --prefix runtime/ohos/process
python3 runtime/ohos/process/build-just-bash.py
node --test tooling/ios/guest-tests/route.test.mjs runtime/tests/ios-guest-policy.test.mjs
python3 tooling/ios/tests/guest-admission.test.py -v
```

## สถาปัตยกรรมและข้อจำกัดของแพลตฟอร์มปัจจุบัน

- **เอนจินในเครื่อง**: ใช้ชั้นพื้นฐาน `runtime/ohos/` ร่วมกับ HarmonyOS (NodeMobile 24.22.1 `--jitless` ในโพรเซสเดียวกัน โหลดและสตาร์ตเมื่อใช้งานครั้งแรก แตกไฟล์ราว 160 MB) แต่ต่างจาก HarmonyOS ตรงที่ iOS รองรับการสั่งหยุดแล้วสตาร์ตใหม่ในโพรเซสเดิมได้ (`runtime/ios/host/node_runner.cc`) และใช้ ImageIO ของระบบ (`runtime/ios/image/ios-sharp.cjs` + `image_binding.cc`) ย่อ/ตรวจรูปภาพในเครื่อง (ภาพโปร่งใสบันทึกเป็น PNG)
- **ขอบเขต Heap และ FD**: จำกัดเพดาน heap ที่ `--max-old-space-size=256 --max-semi-space-size=4` พอใกล้ชนเพดาน runner จะหยุดเอนจินด้วยรหัสออก 70 เพื่อประคองแอปให้ไม่แครช และเนื่องจากแฮชติดตาม fd ของ NodeMobile ไม่ตรงกัน ทั้งเธรดหลักและ Worker จึงปิดการติดตาม fd (fd ดิบที่เปิดไว้จะคืนเมื่อแอปปิด)
- **เบื้องหลังและการแจ้งเตือน**: พอสลับไปเบื้องหลังระบบจะพักเอนจินอย่างรวดเร็ว พอกลับเบื้องหน้าแล้ว listener หลุดแอปจะสตาร์ตเอนจินใหม่ให้เอง บน iOS 26+ รองรับ `BGContinuedProcessingTask` เพื่อยืดเวลารอบที่กำลังทำงานอยู่ ยังไม่ได้เชื่อม APNs การแจ้งเตือนจึงส่งถึงเฉพาะตอนแอปทำงานอยู่เท่านั้น
- **สัตว์เลี้ยงแบบ PiP วิดเจ็ต และ Live Activities**: สัตว์เลี้ยงนอกแอปใช้ Picture-in-Picture ของระบบ ([tooling/ios/pet-overlay-tests/README.md](../../tooling/ios/pet-overlay-tests/README.md)) ส่วนขยาย `CompanionWidget` ทำทั้งวิดเจ็ตหน้าจอโฮมและ Live Activities บนหน้าจอล็อก/Dynamic Island (iOS 16.2+) โดยส่งสแนปช็อตแบบอ่านอย่างเดียวผ่านกลุ่ม Keychain ร่วมเฉพาะกิจ (แยกจากข้อมูลรับรองและการจับคู่)
- **ความสามารถด้านเครื่องมือ**:
  - `mcp__phone__*` (ชุดคำสั่งร่วม 13 รายการ ดูใน [tooling/ios/phone/README.md](../../tooling/ios/phone/README.md)): ค่าเริ่มต้นใช้ CoreDevice ในเครื่อง (คิวรี/เปิดแอป + อ่านหน้าจอด้วย OCR) มี XCTest เป็นตัวเสริมเลือกเปิดได้ ([tooling/ios/phone-self-runner/README.md](../../tooling/ios/phone-self-runner/README.md)) ขอสิทธิ์งานครั้งแรก 30 นาที + ยืนยันหน้าจอเนทีฟเบื้องหน้าทีละครั้ง และส่งคืนมือผู้ใช้เมื่อเจอช่องกรอกข้อมูลอ่อนไหว
  - `mcp__browser__*`: ใช้ `WKWebView` และ content world แยกอิสระ ขออนุมัติครั้งแรกตามรายเว็บไซต์ และปฏิเสธการกรอกช่องรหัสผ่านหรือช่องชำระเงิน
  - `mcp__system__*`: เตือนความจำ รายชื่อผู้ติดต่อ เลือกรูป ตำแหน่งที่ตั้ง และ OCR รูปภาพ ใช้ได้เฉพาะเบื้องหน้าและต้องยืนยันทีละครั้ง
  - Siri / คำสั่งลัด (iOS 16+): ปลุกแอปขึ้นมาแล้วโฟกัสช่องพิมพ์ให้ แต่ไม่ส่งข้อความอัตโนมัติ
- **ความต่างของแพลตฟอร์ม**: ไม่มีเสียงใน `dsh/native-media`, ไม่มี `dsh/dynamic_color`, `dsh/picture_shortcut`, หน้าต่างลอยแบบ Android หรือการอัปเดต APK ในแอป อุปกรณ์ที่หน่วยความจำ < 3.5 GiB จัดอยู่ระดับต่ำ (ที่เหลือระดับกลาง ไม่ใช้ `high`) ข้อมูลรับรองเก็บใน Keychain ประจำเครื่อง (ไม่ย้ายตามแบ็กอัป ถอนติดตั้งแล้วล้างหมด) ส่วน Share Extension ปลุกแอปหลักผ่าน responder chain (ถ้าพลาดจะเก็บลงกล่องรับเพื่อส่งตอนเปิดแอปครั้งถัดไป)

## รายการตรวจรับบนเครื่องจริง

| สถานการณ์ | จุดที่ต้องตรวจ |
|---|---|
| การแนะนำครั้งแรกและสิทธิ์ | ติดตั้งใหม่เอี่ยมต้องขอเฉพาะสิทธิ์แจ้งเตือนและเสียง พอกดปฏิเสธแจ้งเตือนแล้วหน้าตั้งค่าต้องพากระโดดไปตั้งค่าระบบได้ |
| โฮสต์ระยะไกลและเสียง | แชตสตรีมกับโฮสต์ระยะไกล ป๊อปอัปสิทธิ์เครือข่ายท้องถิ่น พิมพ์ด้วยเสียงระบบทั้งจีนและอังกฤษ รวมถึงการกู้คืนหลังสายเข้าขัดจังหวะ |
| ทางลัดและการแชร์ | กดค้างไอคอนแอป (รวมถึง cold start) แชร์ข้อความจาก Safari / แปลง HEIC เป็น JPEG / ตัดทอนเมื่อเกิน 9 รายการ ดีปลิงก์ `.dshgo` และ `dshgo://` บันทึกลงอัลบั้ม และพรีวิว PDF/ไฟล์ |
| ติดตั้งใหม่และข้อมูลรับรอง | ถอนการติดตั้งแล้วลงใหม่ต้องไม่มีสถานะล็อกอินเก่าตกค้าง |
| เอนจินในเครื่อง | ติดตั้งต่อจากจุดค้าง รอบอนุมัติการเขียน/ค้นหา/bash สตาร์ตใหม่ในโพรเซสเดิม กู้คืนหลังสลับเบื้องหลังและขึ้นแบนเนอร์ “ไม่ทราบผลลัพธ์” หลังโดนฆ่าโพรเซสกลางทาง จัดการภาพพิกเซลใหญ่/ภาพโปร่งใส รีเซ็ตแล้วสกิลยังอยู่ และถอนการติดตั้งคืนพื้นที่ครบ |
| เครื่องมือระบบและการควบคุม | Siri การอนุมัติรายเว็บและบล็อกรหัสผ่านในเบราว์เซอร์ในตัว การยืนยันทีละครั้งสำหรับเตือนความจำ/รายชื่อ/ตำแหน่ง/OCR การอ่านหน้าจอต่อเนื่องด้วย CoreDevice และการแตะเสริมด้วย XCTest แล้วกลับแอปหลัก |
| หน้าตาและการปรับเข้ากับเครื่อง | หน้าจอเปิดแอปโหมดมืดไม่กะพริบขาว สลับภาษาจีน-อังกฤษ สลับไอคอนหน้าจอโฮมทั้ง 4 แบบ และหน้าต่างย่อยของปลั๊กอินเปลี่ยนธีมตาม |
