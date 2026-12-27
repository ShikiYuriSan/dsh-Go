# บิลด์ดีบัก บิลด์เจาะจงอุปกรณ์ และบิลด์ลงสโตร์

โหมดการเซ็นชื่อแจกจ่าย (`--distribution`) กับโหมดคอมไพล์ Flutter (`--debug`/`--release`) แยกเป็นคนละมิติกัน ถ้าสั่ง `--distribution debug` ค่าเริ่มต้นก็ยังคอมไพล์ Flutter แบบ release อยู่ จะสลับไปใช้เอนจินดีบักเฉพาะเมื่อส่ง `--debug` มาด้วย ส่วนโหมด `device` ไม่รับบิลด์ Flutter แบบ debug

## คำสั่งบิลด์

```sh
# Profile ดีบัก (ใส่สิทธิ์ ACL ชั่วคราวได้)
tooling/ohos/build-hap.sh --distribution debug
# แจกจ่ายเจาะจงอุปกรณ์ผ่าน AGC (ใบรับรอง release + Profile เจาะจงอุปกรณ์)
tooling/ohos/build-hap.sh --release --distribution device
# โหมดลงสโตร์ (ตัดสิทธิ์แบบจำกัดกับ taskKeeping ออกอัตโนมัติ แล้วเซ็นชื่อด้วย Profile ลงสโตร์)
tooling/ohos/build-hap.sh --release --distribution store
```

- ถ้าไม่ส่ง `--distribution` สคริปต์จะได้ HAP แบบไม่เซ็นชื่อ (ใช้ชุดสิทธิ์แบบ `store`) แต่ถ้าระบุโหมดชัดเจน จะสร้างไฟล์ `app/build/hap/dsh-go-<distribution>-signed.hap` เฉพาะเมื่อทั้ง `sign-app` และ `verify-app` ผ่านทั้งคู่
- ฝั่ง Linux แพ็กด้วย `check-arkts.sh --full` ซึ่งรองรับพารามิเตอร์ `--distribution` แบบเดียวกัน:

```sh
tooling/ohos/check-arkts.sh --sdk <SDK> --full --aot <dir> --native <dir> --runtime <zip> --node-headers <dir> --distribution device
```

> ไฟล์ HAP ที่ประกาศสิทธิ์แบบจำกัดต้องคู่กับ Profile ที่มี ACL ตรงกันถึงจะติดตั้งลงเครื่องได้ ถ้ายังไม่ได้รับอนุมัติ ACL ให้ใช้ `--distribution store` (หรือไม่ส่งพารามิเตอร์) แทน การวางจากคลิปบอร์ดและการทำงานเบื้องหลังระยะยาวจะถอยไปใช้พฤติกรรมแบบไม่มีสิทธิ์

## ไฟล์และข้อมูลเซ็นชื่อ (ห้ามนำเข้าคลังหรือพิมพ์ออกจอ)

วัสดุเซ็นชื่อทั้งหมดต้องเก็บนอกรีโพซิทอรี บน GitHub Actions ให้เขียนจาก Secrets ลงโฟลเดอร์ชั่วคราวของ runner แล้วส่งเป็นพาธเข้าไป ห้ามพิมพ์ค่าหรือเปิด `set -x` ในสคริปต์

| ตัวแปรสภาพแวดล้อม | คำอธิบาย |
|---|---|
| `DSH_OHOS_SIGN_KEYSTORE` | พาธไปยังไฟล์คีย์สโตร์ `.p12`/`.jks` |
| `DSH_OHOS_SIGN_CERTIFICATE` | พาธไปยังใบรับรองเซ็นแอป |
| `DSH_OHOS_SIGN_PROFILE` | พาธไปยังไฟล์ Profile `.p7b` ที่เซ็นแล้ว |
| `DSH_OHOS_SIGN_KEY_ALIAS` | ชื่อ alias ของคีย์ |
| `DSH_OHOS_SIGN_KEY_PASSWORD` | รหัสผ่านดิบของคีย์ (ไม่ใช่สตริงที่เข้ารหัสจาก DevEco) |
| `DSH_OHOS_SIGN_STORE_PASSWORD` | รหัสผ่านดิบของคีย์สโตร์ |
| `DSH_OHOS_SIGN_TOOL` | พาธไปยัง `hap-sign-tool.jar` ของ HarmonyOS SDK |
| `JAVA_HOME` | JDK ที่ตรงรุ่นกับเครื่องมือเซ็นชื่อ (ฐานที่ทดสอบคือ JDK 17) |

ส่วน `FLUTTER_OHOS`, `DSH_OHOS_NATIVE_LIBS`, `DSH_NODE_HEADERS` และ `DSH_OHOS_RUNTIME` ยังใช้เหมือนเดิม ใน `build-profile` ของโปรเจกต์ปล่อย `signingConfigs` ว่างไว้ ตัวช่วยเซ็นชื่อจะสร้างโฟลเดอร์ชั่วคราวสิทธิ์ `0700` นอกรีโพ เขียนไฟล์พารามิเตอร์สิทธิ์ `0600` แล้วเรียก `sign-app -mode localSign` / `verify-app` (SHA256withECDSA, API 26) พอเสร็จก็ลบไฟล์ชั่วคราวทิ้งเองโดยไม่พิมพ์คีย์หรือ UDID ออกมา

## ตารางเทียบการตัดสิทธิ์

สคริปต์บิลด์จะแก้ไฟล์ประกาศสิทธิ์ของโมดูล OHOS ชั่วคราวเฉพาะระหว่างแพ็กรอบนั้น ไม่ว่าจะผ่านหรือพังก็จะคืนไฟล์เดิมกลับให้ครบ และไม่แตะต้องโปรเจกต์ฝั่ง Android

| ความสามารถ | `debug` / `device` (ไม่ลงสโตร์) | `store` (ลงสโตร์) |
|---|---|---|
| รอบ AI เบื้องหลังระยะยาว | เพิ่ม `KEEP_BACKGROUND_RUNNING`, `KEEP_BACKGROUND_RUNNING_SYSTEM` และ `taskKeeping` ใน `EntryAbility` | ถอดสิทธิ์แบบจำกัดและ `taskKeeping` ออก ถอยกลับไปใช้งานเบื้องหลังระยะสั้น |
| การอ่านคลิปบอร์ด | เพิ่ม `READ_PASTEBOARD` (ประกาศแบบ `inuse`) | ถอดสิทธิ์ออก ใช้เส้นทางไร้สิทธิ์หรือคอนโทรลปลอดภัยแทน |
| แชร์ / เสียง / PDF / Live View | คงการทำงานที่มีอยู่เดิม | ตรวจเช็กการถอยกลับกรณีไม่พร้อมใช้ทีละรายการตามเกณฑ์สโตร์และสิทธิ์ HMS |
| ข้อจำกัดตายตัวของระบบ (exec/JIT/อ่านหน้าจอข้ามแอป/หน้าต่างลอยทั้งระบบ) | ติดข้อจำกัดระบบเหมือนกัน | ติดข้อจำกัดระบบเหมือนกัน |
