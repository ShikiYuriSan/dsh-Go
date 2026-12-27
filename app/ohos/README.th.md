# โปรเจกต์ HarmonyOS

บิลด์ด้วย [oh-flutter](https://atomgit.com/oh-flutter/flutter_flutter) รุ่น 3.47.9-ohos รองรับขั้นต่ำ API 26 (`compatibleSdkVersion` ของเทมเพลต และเป็นข้อกำหนดของเอนจิน Flutter รุ่นนี้ด้วย) ฝั่ง Android ไม่ได้อ่านโฟลเดอร์นี้

```sh
FLUTTER_OHOS=/path/to/flutter-ohos/bin/flutter \
DSH_OHOS_NATIVE_LIBS=/path/to/hap-libs/arm64-v8a \
DSH_NODE_HEADERS=/path/to/node-v24.22.1/src \
  tooling/ohos/build-hap.sh
```

`DSH_OHOS_NATIVE_LIBS` คือผลลัพธ์จาก `runtime/ohos/native/build-hap-libs.py` (ดูรายละเอียดใน `runtime/ohos/node/BUILD.md`) ซึ่งจะวางเข้า `entry/libs/arm64-v8a` เฉพาะระหว่างบิลด์รอบนั้น ถ้าขาดไลบรารีแม้แต่ตัวเดียวจะล้มเหลวทันที

## สถานะปัจจุบัน

- แพ็กเกจทดสอบเริ่มไซด์โหลดลงเครื่อง HBN-AL00 (HarmonyOS 7.0.0.111) ใช้งานจริงมาตั้งแต่ 2026-11-06 ทั้งเอนจินในเครื่อง โฮสต์ระยะไกล เสียง และสายสนทนาใช้งานได้อยู่ แต่ยังไม่ได้ขึ้น AppGallery โปรโตคอลของแต่ละช่องทางกับขอบเขตที่ยังรอตรวจยืนยันบนเครื่องจริงรวมอยู่ใน `docs/design/harmonyos/` โดยมีหน้าภาพรวมคือ `README.md` ในโฟลเดอร์นั้น
- จุดต่างเทียบกับ Android จัดการแยกตามฟีเจอร์: อะไรที่ทำได้ก็ใช้หน้าตา UI ชุดเดียวกัน อะไรที่ทำไม่ได้ให้ `androidSystemFeaturesProvider` ซ่อนไว้ ส่วนความต่างที่ฝั่งผู้ใช้เห็นสรุปไว้ใน `docs/guide/harmony/` บน HarmonyOS ไม่มีการควบคุมมือถือ (เปลี่ยนเป็นการสั่งงานระบบ) ไม่มีสัตว์เลี้ยงและแถบลอยนอกแอป และไม่มี Accessibility
- สิทธิ์ที่ประกาศไว้ในรีโพมีแค่การต่อเน็ต อ่านสถานะเครือข่าย การสั่น ไมโครโฟน สิทธิ์เข้าถึงไฟล์แบบถาวร (`FILE_ACCESS_PERSIST`) และสิทธิ์เบื้องหลังปกติ (`KEEP_BACKGROUND_RUNNING`) สำหรับโหมดเสียงเงียบแบบเลือกเปิดของการเชื่อมต่อระยะไกล การเข้าถึงไฟล์ใช้ตัวเลือกของระบบจึงไม่ขอ `READ_MEDIA` ส่วนการอ่านคลิปบอร์ด (`READ_PASTEBOARD`) กับการคงงานในเครื่องไว้เบื้องหลัง (`KEEP_BACKGROUND_RUNNING_SYSTEM`) เป็นสิทธิ์แบบจำกัดซึ่ง `tooling/ohos/hap-distribution.py` จะเติมให้เฉพาะแพ็กเกจที่เซ็นชื่อแบบ debug/device เท่านั้น เวอร์ชันลงสโตร์จะไม่มี
- การเชื่อมต่อระยะไกลใช้ short-time background task ของระบบเป็นค่าเริ่มต้น ถ้าเปิดฟีเจอร์ทดลองเสียงเงียบ พอสลับไปเบื้องหลังแอปจะลองขอ audio long-time background task เพิ่มโดยเขียนเฉพาะ PCM ค่าศูนย์ทั้งหมด ซึ่งระบบอาจแจ้งเตือน ปฏิเสธ หรือสั่งหยุดเมื่อไรก็ได้ ไม่รับประกันว่าจะยืดเวลาเบื้องหลังได้จริง และจะไม่ลองขอซ้ำในรอบเบื้องหลังนั้น
- ไอคอนเป็นภาพแบบแบ่งเลเยอร์ขนาด 1024px จาก `app/assets/brand/tile.svg` ส่วนไอคอนสำรอง 3 แบบและไอคอนทางลัด 2 แบบสร้างด้วย `tooling/ohos/make-launcher-icons.py`
- กดค้างไอคอนบนหน้าจอโฮมจะมีทางลัดแชตใหม่กับพิมพ์ด้วยเสียง ส่วนแชตล่าสุดปักหมุดออกหน้าจอโฮมไม่ได้เพราะ `shortcutManager` สาธารณะไม่มี API สำหรับเผยแพร่ ทางลัดพิมพ์ด้วยเสียงจะเปิดไมค์เฉพาะตอนที่ระบบระบุว่าเรียกจากทางลัดหน้าจอโฮมจริง ถ้าแอปอื่นส่งพารามิเตอร์แบบเดียวกันเข้ามาจะเปิดแค่แชตใหม่
- ใน `การตั้งค่า › ธีม` เปลี่ยนไอคอนหน้าจอโฮมได้ (`bundleManager.setAlternateIcon`) และเอารูปของตัวเองมาสร้างเป็นชอร์ตคัตบนหน้าจอโฮมได้ด้วย (ผ่าน AppGallery Kit ดูใน `docs/design/harmonyos/platform-channels.md` พฤติกรรมบนเครื่องจริงยังรอตรวจยืนยัน)
- ห้องเพื่อนคู่ใจมีการ์ดขนาด 2×4 บนหน้าจอโฮม (`CompanionFormAbility`, `ets/widget/pages/CompanionCard.ets`) แตะแล้วกลับเข้าห้องได้ทันที แต่ตัวการ์ดจะอัปเดตเฉพาะตอนแอปทำงานอยู่
- ตอน cold start มีแอนิเมชันเปิดแอป (`dsh/launch`) และเปลี่ยนภาพเปิดแอปเองได้ใน `การตั้งค่า › ธีม` แต่ไอคอนบนหน้าจอ splash ของระบบไม่สามารถเปลี่ยนตามไอคอนสำรองได้ หน้าจอ splash ระบบจึงแสดงเป็นไอคอนเริ่มต้นเสมอ

## แพ็กเกจทดสอบ

บน Linux ทำได้ครบตั้งแต่ซอร์สโค้ดจนติดตั้งลงมือถือ ขาดแค่ส่วนไฟล์ผลผลิต Dart ที่ต้องอาศัย macOS runner:

1. พุชขึ้น `ohos/**` (หรือ `claude/harmonyos-ohos`) แล้ว `.github/workflows/ohos-compile.yml` จะคอมไพล์ได้ `ohos-aot-<sha>` (`arm64-v8a/`, `flutter_assets/`)
2. เตรียมไลบรารีเนทีฟในเครื่อง (`runtime/ohos/native/build-hap-libs.py` ดูวิธีใน `runtime/ohos/node/BUILD.md`) และรันไทม์ (`runtime/ohos/package/compose-runtime.py` ได้ไฟล์ `dsh-runtime-rawfile.zip`)
3. รัน `check-arkts.sh --full --hms-stubs --aot … --native … --runtime … --node-headers …` เพื่อแพ็ก HAP แบบไม่เซ็นชื่อ แล้วตรวจเช็กทีละรายการด้วย `audit-hap.py`
4. รัน `tooling/ohos/device.sh install <hap>` เพื่อเซ็นชื่อด้วยวัสดุเซ็นชื่อนอกรีโพ (ค่าเริ่มต้นอยู่ที่ `~/keys/dsh-ohos` เป็นใบรับรองดีบักกับ profile จาก AGC) แล้วติดตั้งลงมือถือที่เสียบอยู่ ใช้ `device.sh log` เก็บล็อกได้ ขั้นตอนลงเครื่องใหม่ครั้งแรกดูใน `docs/design/harmonyos/first-device.md`

แพ็กเพื่อนคู่ใจไม่ได้เก็บอยู่ในรีโพ ถ้าอยากให้แพ็กเกจทดสอบติดแพ็กนี้ไปด้วย ให้รัน `tooling/ohos/bundle-companion-pack.py --aot <ohos-aot-sha> --pack <zip> --out <dir>` ผนวกเข้าไปในไฟล์ผลผลิต Dart แล้วส่ง `--out` นั้นเข้า `--aot` ในขั้นที่ 3 (ดูใน `docs/design/companion.md`)

## ไลบรารีและแพ็กเกจที่พึ่งพา

ปลั๊กอินฝั่ง HarmonyOS ระบุไว้ใน `pubspec_overrides.ohos.yaml` แบบล็อก tag และจะมีผลเฉพาะตอนบิลด์ HAP เท่านั้น ส่วน `material_ui`, `cupertino_ui`, `xterm` และ `gpt_markdown` ไม่มี fork สำหรับ HarmonyOS พอเจอ `TargetPlatform.ohos` เพิ่มเข้ามา `switch (defaultTargetPlatform)` ก็เลยคอมไพล์ไม่ผ่าน ตอนบิลด์ตัว `tooling/ohos/vendor_platform_switches.py` จะคัดลอกไปไว้ใน `.vendor` แล้วจับให้ `ohos` เดินเส้นเดียวกับ android ในตัวเฟรมเวิร์กเอง ฟีเจอร์กดค้างสั่น แว่นขยายตอนลากเลือกข้อความ และการเฟดทูลบาร์ตอนเลื่อนหน้าจะอ่าน `defaultTargetPlatform` โดยตรงซึ่ง `ThemeData.platform` แก้ไม่ถึง `tooling/ohos/patch_framework.py` จึงไปแพตช์จุดเหล่านี้ใน SDK (ฝั่ง Dart คอมไพล์ผ่าน Actions จึงต้องบิลด์ฝั่งนั้นถึงจะมีผล) ด้าน `flutter_webrtc` ยังไม่มีตัวรองรับ HarmonyOS การเชื่อมต่อระยะไกลจะถอยไปใช้ Relay อัตโนมัติ ส่วน `share_plus` และ `connectivity_plus` ไม่มี fork สาธารณะที่ใช้ได้ จึงเขียนตัวรับช่องทางฝั่ง ArkTS ขึ้นมาเอง (`HmsSharePlugin.ets`, `ConnectivityPlugin.ets`)

## เครื่องโฮสต์สำหรับบิลด์

| ขั้นตอน | Linux | macOS arm64 |
|---|---|---|
| `flutter create` / `pub get` / `analyze` / `test` | ทำได้ (ต้องลบจุดอ้างอิง `Abi.ohos*` ใน `fluttertpc_dart_native` ใต้ pub cache ออกก่อน เพราะ Dart ทางการไม่มีสมาชิกพวกนี้ และ Dart รุ่นดัดแปลงไม่มีบิลด์ Linux) | ทำได้ |
| `flutter build hap` | ไม่ได้: `gen_snapshot` และ `frontend_server` ที่คู่กับ 3.47 ออกเฉพาะเวอร์ชัน macOS ตัวบน OBS สำหรับ Linux ยังเป็น Dart 3.12.2 ฟอร์แมต snapshot ไม่ตรงกัน | ทำได้ |
| `hdc install`, ดีบักเครื่องจริง | ทำได้ | ทำได้ |

`hvigor` กับ `ohpm` มาจาก HarmonyOS Command Line Tools (ต้องล็อกอินบัญชี Huawei เพื่อดาวน์โหลด) เวอร์ชันตรงกับ DevEco 26.0.0 ส่วน OpenHarmony SDK สาธารณะใช้ได้แค่คอมไพล์ไลบรารีเนทีฟ แพ็ก HAP ที่ลงมือถือ Huawei ไม่ได้

## การตรวจคอมไพล์ ArkTS

```sh
JAVA_HOME=/path/to/jdk tooling/ohos/check-arkts.sh --sdk /path/to/ohos-sdk/linux
```

คำสั่งนี้คอมไพล์จริง ไม่ใช่แค่เช็กแล้วลบไทป์: ไล่ตั้งแต่ hvigor 6.26.9 จากแหล่งสาธารณะ → restool → ets-loader ArkTS แบบเข้มงวด → es2abc → HAP แบบไม่เซ็นชื่อ ไม่ต้องล็อกอิน และพอดาวน์โหลดรอบแรกเสร็จแล้วรันออฟไลน์ได้ ตัวสคริปต์ทำงานบนสำเนาชั่วคราว เขียนผลการวินิจฉัยแยกตามไฟล์ไว้ใน `<work>/diagnostics.txt` ถ้ามี error หรือมีไฟล์หลุดไม่เข้า bytecode จะจบด้วยรหัส 1 ค่าเริ่มต้นคำเตือนยังไม่นับว่าพัง จะนับเฉพาะเมื่อใส่ `--werror` ส่วน `--with-forks` จะคอมไพล์ fork ทั้ง 7 ตัวใน `pubspec_overrides.ohos.yaml` ไปพร้อมกัน

เติม `--full` เพื่อขยับไปอีกขั้นจนได้ HAP ครบทุกชิ้นขาดแค่ลายเซ็น: ไฟล์ผลผลิต Dart จาก `ohos-aot-<sha>` บน Actions, ไลบรารีเนทีฟจาก `build-hap-libs.py`, รันไทม์จาก `compose-runtime.py` และ `libdsh_host.so` ที่ hvigor คอมไพล์สดจาก `entry/src/main/cpp/CMakeLists.txt` เสร็จแล้ว `tooling/ohos/audit-hap.py` จะไล่ตรวจทุกไลบรารีและทุกไฟล์รันไทม์ใน HAP เทียบกับอินพุตทีละรายการ

```sh
JAVA_HOME=/path/to/jdk tooling/ohos/check-arkts.sh --sdk /path/to/ohos-sdk/linux --full \
  --aot /path/to/ohos-aot-sha --native /path/to/hap-libs/arm64-v8a \
  --runtime /path/to/dsh-runtime-rawfile.zip --node-headers /path/to/node-v24.22.1/src
```

- ไฟล์ HAP ชุดนี้มี `compileSdkType` เป็น OpenHarmony เซ็นชื่อแล้วลงมือถือ Huawei ใช้งานได้เลย (แพ็กเกจทดสอบข้างบนก็ออกมาจากทางนี้) แต่ถ้าจะขึ้น AppGallery ต้องแพ็กใหม่ด้วย Command Line Tools สาย HarmonyOS
- ห้ามลบ `ignoreResourcePattern` ใน `entry/build-profile.json5` เพราะ restool ตัดไฟล์ที่ขึ้นต้นด้วยจุดทิ้งทั้งหมดเป็นค่าเริ่มต้น ซึ่งในรายการรันไทม์มีอยู่ 180 ไฟล์ ขาดแค่ไฟล์เดียวการติดตั้งก็พังแล้ว
- ใช้สาย OpenHarmony เพราะ SDK สาธารณะมีเฉพาะสายนี้ API ที่มีเฉพาะใน HMS อาศัยคำประกาศไม่เป็นทางการจาก `--hms-stubs` ช่วยให้คอมไพล์ฝั่งคนเรียกผ่าน ส่วนบนเครื่องจริงจะเรียกใช้ HMS ตัวจริงของระบบ ผลการทำงานแต่ละฟีเจอร์จึงต้องยึดผลบนเครื่องจริงเป็นหลัก และสคริปต์นี้ยังไม่เคยคอมไพล์กับ HMS SDK ตัวจริง
- HAP ที่ไม่ได้ใส่ `--full` เปิดใช้งานไม่ได้เพราะไม่มีทั้งไลบรารีเนทีฟและไฟล์ผลผลิต Dart
- สิ่งที่เครื่องมือไม่ได้ตรวจให้: ชื่อสิทธิ์ คีย์และภาพของไอคอนแบ่งเลเยอร์ ทรัพยากรใต้ `entry` ที่ตั้งชื่อซ้ำกับ `AppScope` จะโดนบังทับถึงแก้พังก็ไม่ฟ้อง และ type error บางส่วนในไลบรารีที่พึ่งพาจะลดระดับลงเหลือแค่คำเตือน
