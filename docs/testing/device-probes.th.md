# โพรบดีบักบน Android Emulator และเครื่องจริง

รวมทางเข้าตรวจรับงานแบบ debug ที่ใช้ซ้ำได้ (ใช้เฉพาะอีมูเลเตอร์ทดสอบและเครื่องพัฒนาเท่านั้น ไม่เปิดใช้งานในแพ็กเกจ Release จริง)

## 1. โพรบการสั่งงานหน้าต่างลอยสัตว์เลี้ยงหน้าจอ (`app/lib/dev/pet_actions_probe_main.dart`)

ทางเข้า debug แบบแยกเดี่ยว (`main.dart` ไม่ได้อ้างอิง และถ้าไม่ใช่โหมด debug จะปฏิเสธทันที) ใช้ตัวจำลอง HTTP/WS ฝั่ง `127.0.0.1` ภายในโพรเซสแทนโฮสต์และโมเดลแปลงเสียงเป็นข้อความ ครอบคลุมเส้นทางหน้าต่างลอยเนทีฟครบชุด ได้แก่「ถามสักคำ / อนุญาตครั้งนี้ / ปฏิเสธ / คำถามสั้น / กรอกเสียงกลับเข้าช่อง」

### เส้นทางจริงเทียบกับส่วนที่แทนที่แบบควบคุม

| สถานการณ์ | เส้นทางที่ทำงานจริง | ส่วนที่แทนที่แบบควบคุม |
|---|---|---|
| ถามสักคำ (เซสชันเดิม/ใหม่) | `PET_PROBE ask` → แถบพิมพ์เนทีฟ → `dsh/pet_overlay` → `PetOverlayActions` → `ChatController` → `DshClient` HTTP RPC / mux | โฮสต์ loopback ในโพรเซส `FakeDsh` ไม่มีเครือข่ายหรือบัญชีภายนอก |
| การอนุมัติ / คำถามสั้น | ฝั่งควบคุมเขียน waterfall เข้า WS จริง → `ChatAlertsController` สร้าง token → บับเบิลหน้าต่างลอยเนทีฟ → กดแตะ → `$events/result` | `FakeAlertSource` ส่งข้อความเครื่องมือและรายการเซสชันคงที่ |
| กรอกเสียงกลับเข้าช่อง | กดค้างเพื่อพูดฝั่งเนทีฟ / หน้าต่างสำรองตอนอยู่เบื้องหน้า `PetVoiceDialog` → ยิงคำขอ HTTP `speech/transcribe` จริง → กรอกลงช่องพิมพ์โดยไม่ส่งอัตโนมัติ | โมเดลในเครื่องคืนค่า `probe voice words` คงที่ (กรณีสำรองตอนอยู่เบื้องหน้าใช้ WAV PCM16 สังเคราะห์ยาว 1 วินาที) |

### คำสั่งรัน

```bash
# 1. รัน Dart smoke ในเครื่อง (ไม่ผ่าน Android MethodChannel)
(cd app && TZ=Asia/Shanghai flutter test --no-pub tool/pet_actions_probe_smoke_test.dart)
python3 -m py_compile app/tool/pet_actions_probe.py

# 2. ตรวจความพร้อมอินพุตฮาร์ดแวร์แบบอ่านอย่างเดียว (ยืนยันช่วงแกน event2, deviceId เป็นบวก, การหมุนจอ 0)
python3 app/tool/pet_actions_probe.py --serial emulator-5556 --check-hardware

# 3. บิลด์และติดตั้งลงอีมูเลเตอร์ Android 35 x86_64 (แนวตั้ง 720x1280)
tooling/build-apk.sh --debug -f x64 -t lib/dev/pet_actions_probe_main.dart
adb -s emulator-5556 install -r app/build/app/outputs/flutter-apk/app-x64-debug.apk
adb -s emulator-5556 shell appops set io.github.ccch1mneyyy.dsh_app SYSTEM_ALERT_WINDOW allow
adb -s emulator-5556 shell pm grant io.github.ccch1mneyyy.dsh_app android.permission.RECORD_AUDIO
adb -s emulator-5556 shell am force-stop io.github.ccch1mneyyy.dsh_app
adb -s emulator-5556 shell monkey -p io.github.ccch1mneyyy.dsh_app -c android.intent.category.LAUNCHER 1
python3 app/tool/pet_actions_probe.py --serial emulator-5556 --output /tmp/pet-actions-probe-result.json
```

- **การกันแตะพลาดและการจำลองแตะระดับฮาร์ดแวร์**: ปุ่มอนุมัติ/คำถามฝั่งเนทีฟยังคงหน่วงกันแตะพลาด 600ms และ `PromptInputPolicy` ไว้ (ปฏิเสธ `adb input tap` ที่ `deviceId <= 0` รวมถึงการฉีดผ่าน Accessibility) สคริปต์จะจำลองจุดสัมผัสฮาร์ดแวร์ผ่าน `sendevent /dev/input/event2` ห้ามผ่อนปรน guard จริงเด็ดขาด
- **อินเทอร์เฟซวินิจฉัยด้วยมือ** (loopback บนอุปกรณ์พอร์ต `38080` สคริปต์ฟอร์เวิร์ดมาพอร์ต `38081` บนเครื่องพัฒนา): `GET /state`, `POST /approval`, `POST /question` ก่อนรันซ้ำทุกครั้งให้สั่ง `am force-stop` ก่อน พอตรวจรับเสร็จแล้วติดตั้งบิลด์ปกติทับก็กลับสู่สถานะเดิมได้ทันที

---

## 2. โพรบสลับไอคอนหน้าโฮม (`LauncherIconPlugin`)

### ค่าคงตัวของพฤติกรรม

- ตอนสลับจากไอคอนค่าเริ่มต้นสีฟ้าหมอก (`LauncherMist`) ไปไอคอนอื่นเป็นครั้งแรก ระบบจะชะลอการปิดทางเข้าเริ่มต้นเดิมไว้จนกว่าผู้ใช้จะกลับไปหน้าโฮม เพื่อกัน Android สั่งปิดทาสก์เบื้องหน้าที่เปิดจากคอมโพเนนต์นั้นทิ้งทันที (รวมถึงตัวเลือกไฟล์หรือหน้าล็อกอินเบราว์เซอร์ที่เปิดจากในแอป)
- การสลับไปมาระหว่างทางเข้าที่ไม่ใช่ค่าเริ่มต้นจะใช้ `DEFAULT` คืนสถานะปิดตาม manifest โดยไม่สร้าง Activity ใหม่ ส่วนตอนสลับกลับเป็นสีฟ้าหมอกจะเปิดใช้งาน `LauncherMistAlt`
- `LauncherIconPlugin` จะตรวจเงื่อนไขการเก็บกวาดซ้ำตอน Stop / Destroy, เมื่อ `set` เสร็จ, ตอนเปิดโพรเซส และตอน Resume ทาสก์ใหม่ ถ้าหน้าจอล็อก จอดับ หน้าบนสุดของทาสก์เป็น Activity ภายนอก หรือยืนยันหน้าบนสุดไม่ได้ ระบบจะรอต่อไป

### โพรบ Broadcast สำหรับ Debug (เฉพาะ `FLAG_DEBUGGABLE` + `android.permission.DUMP`)

```bash
export ANDROID_SERIAL=emulator-5556
pkg=io.github.ccch1mneyyy.dsh_app
probe() { adb shell am broadcast -a "$pkg.ICON_PROBE" -p "$pkg" "$@"; }

# สลับไอคอนปกติแล้วกลับหน้าโฮมเพื่อเก็บกวาด
probe --es cmd state --es seq before
probe --es cmd set --es id night --es seq night
adb shell input keyevent KEYCODE_HOME
probe --es cmd state --es seq home
adb logcat -d -s DshIconProbe:I '*:S'
adb shell cmd package query-activities --brief --components -a android.intent.action.MAIN -c android.intent.category.LAUNCHER -p "$pkg"
```

- **รีเซ็ตกลับเป็นทางเข้าเริ่มต้นแรกสุด** (โดยไม่ล้างข้อมูลแอป):

```bash
probe --es cmd set --es id mist
adb root && adb wait-for-device && adb shell am force-stop "$pkg"
for alias in LauncherMist LauncherMistAlt LauncherNight LauncherFrost LauncherInk; do
  adb shell pm default-state --user 0 "$pkg/.$alias"
done
adb shell am start -n "$pkg/.LauncherMist"
```

- **เส้นทางที่ต้องทดสอบให้ครบ**: ค่าเริ่มต้น→ไม่ใช่ค่าเริ่มต้น→Home; สลับรัวๆ ต่อเนื่อง→Home; สลับแล้วกลับเป็นสีฟ้าหมอกเพื่อยกเลิกการชะลอ; สลับระหว่างตัวที่ไม่ใช่ค่าเริ่มต้น→`MistAlt`; ปัดทิ้งจาก Recents (ใช้ `cmd finish` ทดสอบ fallback ตอน Destroy ได้); เปิดตัวเลือกภายนอก (`cmd picker`) แล้วสลับ→ย้อนกลับแล้วค่อย Home; สลับแล้วสั่ง force-stop เปิดใหม่เพื่อดูการกู้คืน; ดับจอ/ล็อกจอแล้วปลดล็อกค่อย Home; และจำลองสภาวะแย่งงานระหว่าง Home กับ serial worker ด้วย `cmd hold` (≤8 วินาที) → `cmd set` → `KEYCODE_HOME` → `cmd release`
- **ขอบเขตการตรวจสอบ**: `LauncherIconsTest` บน JVM ล้วนครอบคลุมเฉพาะตรรกะนโยบาย ใช้แทนการทดสอบวงจรชีวิต Android สถานะคอมโพเนนต์ และการรีเฟรชแคช launcher ของแต่ละ OEM บนเครื่องจริงไม่ได้
