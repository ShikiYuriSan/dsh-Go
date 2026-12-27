# สถาปัตยกรรมและสัญญารันไทม์ในเครื่องบน HarmonyOS

เอกสารนี้รวบรวมสัญญาโฮสต์ของเอนจิน Node ในโพรเซสเดียวกันบน HarmonyOS การแยกสัญลักษณ์ N-API การติดตั้งจากไฟล์รวมเดียว โครงสร้างโฟลเดอร์คงที่ สกิลที่ระบบดูแล โปรโตคอลความสามารถ การกู้คืนไลฟ์ไซเคิล และขอบเขตการจัดการแพ็กเกจปลั๊กอิน

## 1. โฮสต์ Node ในโพรเซสและสัญญาการสตาร์ต

โค้ดอยู่ที่ `app/ohos/entry/src/main/cpp/` และ `runtime/ohos/host/` ฝั่ง ArkTS นำเข้าเฉพาะไทป์จาก `types/libdsh_host/index.d.ts` โดย `NativeHost` จะโหลด `.so` แบบไดนามิกเฉพาะตอนเรียก `start` หรือเปิดไฟล์อย่างปลอดภัย `openUserFile` ครั้งแรก (ถ้าใช้แค่โฮสต์ระยะไกล ถาม `guestRoot`/`getStatus` หรือเรียก `stop` ตอนยังไม่สตาร์ต ห้ามไปกระตุ้นการโหลด)

### 1.1 จุดเรียกใช้งานและกฎหนึ่งโพรเซสต่อหนึ่ง Node

| อินเทอร์เฟซ | พฤติกรรมและความเป็นเจ้าของ |
|---|---|
| `start(options)` | ตรวจอินพุตคงที่ 7 รายการแบบซิงโครนัส (`runtimeRoot`/`guestRoot`/`dshHome`/`workspaceRoots[0]`/`cacheDir`/`nativeLibraryDir`/`env`) แล้วแตกเธรดเอนจินแยก การรีเทิร์นแปลแค่รับคำขอไว้แล้ว ความพร้อมให้รอสถานะหรืออีเวนต์ |
| `stop()` | เรียก `dsh_node_stop()` ที่ปลอดภัยข้ามเธรด (ด้านล่างคือ `node::Stop`) การรีเทิร์นยังไม่เท่ากับหยุดเสร็จ ให้ยึดสถานะสิ้นสุด `exited` เป็นหลัก |
| `getState()` | คืน `phase`/`consumed`/`baseUrl`/`token`/`exitCode`/`errorCode`/`errorMessage` และเก็บเธรดเอนจินคืนเมื่อถึงสถานะสิ้นสุด |
| `drainEvents()` | ดึง `log`/`ready`/`exit`/`error` ออกจากคิวจำกัดขนาด โดยไม่ถือ `napi_env`/`napi_value` หรือคอลแบ็ก Ark ข้ามเธรด |
| `openUserFile(root, relative)` | ไล่เปิดไฟล์ธรรมดาใต้ workspace/cache ที่เชื่อถือได้ทีละชั้นด้วย `openat/O_NOFOLLOW` แล้วคืน FD (ผู้เรียกต้องปิดใน `finally`) ห้ามฝั่ง Dart เลือกรากเองหรืออนุญาตเข้า `DSH_HOME` |

- **การออกและการคงอยู่ในหน่วยความจำ**: `libnode.so` ส่งออกเฉพาะ `dsh_node_start` / `dsh_node_stop` (ไม่ส่งออก `node::Start`) โดยใช้ C++ embedding API สาธารณะของ Node (`InitializeOncePerProcess` / `MultiIsolatePlatform` / `CommonEnvironmentSetup` / `SpinEventLoop`) เพื่อให้การจบปกติ `process.exit` และ exception ที่ไม่ได้ดักคืนรหัสจบการทำงานกลับไปโดยไม่ปิดโพรเซสของแอป (ส่วน native `abort` หรือหน่วยความจำพังก็ยังจบโพรเซสตามปกติ) พอตรวจพารามิเตอร์ผ่านจะล็อกสิทธิ์เป็นหนึ่งโพรเซสหนึ่งครั้งทันที (สั่ง `start` ซ้ำจะได้ `ERR_OHOS_HOST_ALREADY_STARTED`) ถ้าจะรีสตาร์ตให้ใช้การรีสตาร์ต Ability สาธารณะ `reopenApp` ทั้งฝั่งโฮสต์และ runner ลิงก์ด้วย `-z nodelete` เพื่อกันไม่ให้ปลดโหลดไลบรารีที่ยังรันอยู่
- **พารามิเตอร์สตาร์ตคงที่และพรีโหลดตัวเดียว**: บังคับ `--jitless` ค่า `NODE_OPTIONS` ต้องไม่ได้ตั้งหรือเป็นค่าว่างสนิท ปฏิเสธไม่ให้ผู้เรียกมาทับ `HOME`/`TMPDIR`/`DSH_HOME`/`DSH_AGENTS_HOME`/`NODE_*`/`UV_*`/`DSH_GO_*`/`NARB_*` รวมถึงตัวแปรของ dynamic loader ตัว `--import` หนึ่งเดียวในโปรดักชันคือ `runtime/ohos/preload.mjs` ซึ่งจะ await แบบไดนามิกเรียงตามลำดับ `net/dsh-preload.mjs` → `publication/preload.mjs` (ฝั่ง Worker รันเฉพาะขั้นเครือข่าย ไม่แย่งสมุดบัญชีของเอนจินหลัก):

```text
dsh-node --jitless --import <RUNTIME>/runtime/ohos/preload.mjs \
  <RUNTIME>/node_modules/@deepseek-ai/dsh/lib/bin.js web \
  --patch <DSH_HOME>/ohos-host.patch.json --host 127.0.0.1 --port 0 --no-open
```

## 2. การแยกสัญลักษณ์เนทีฟและการจับคู่ไลบรารีใน HAP

ฝั่งโมดูล Ark ใช้ `napi_*` ของระบบ ส่วนเอนจิน Node กับ addon ที่คอมไพล์เองใช้ชื่อที่เปลี่ยนใหม่เป็น `dsh_napi_*` / `dsh_node_api_*` ทั้งสองฝั่งไม่ส่งออบเจกต์ N-API/C++ หรือคอลแบ็กข้ามหากัน ส่วนจุดเข้าที่ตัว addon ส่งออกเองอย่าง `napi_register_module_v1` / `node_api_module_get_api_version_v1` คงชื่อเดิมไว้ และเปิด `NARB_DISABLE_NATIVE_CACHE=1` ไว้ตลอดเพื่อไม่ให้ไฟล์ ELF ลงไปอยู่ในโฟลเดอร์ข้อมูลที่เขียนได้

| ไฟล์ใน HAP `entry/libs/arm64-v8a/` | แหล่งที่มา | วิธีใช้งาน |
|---|---|---|
| `libnode.so` | `runtime/ohos/node/BUILD.md` (รวม runner ไว้ข้างใน) | ไลบรารี ELF ที่ `libdsh_host.so` พึ่งพา |
| `libdsh_host.so` | `app/ohos/entry/src/main/cpp/` | โมดูลโฮสต์ N-API ฝั่ง ArkTS |
| `libdsh_flock.so` | `runtime/ohos/native/build-flock.py` | flock เฉพาะ OH โหลดตรงด้วย `process.dlopen` |
| `libdsh_require_builtin.so` | `runtime/ohos/native/loader/build-loader.py` | require-builtin เฉพาะ OH โหลดตรงด้วย `process.dlopen` |
| `libsqlite3.so` | `runtime/ohos/native/build-sqlite.py` | ไลบรารีเนทีฟ OHOS สำหรับ Dart `sqlite3` (โรงเตี๊ยม) ซึ่ง `tooling/ohos/native_assets.py` นำไปแทนที่ไลบรารี glibc จากฮุก AOT และให้ `audit-hap.py` ตรวจเทียบทีละไบต์ |

## 3. โครงสร้างโฟลเดอร์คงที่และไฟล์รวมเดียว `runtime.zip`

ทุกพาธต้องมาจาก `ApplicationContext` ตัวเดียวกัน (ห้ามผสมจาก `path_provider` หรือ `AbilityContext` คนละตัว) ชื่อ `rootfs` แค่คงชื่อโฟลเดอร์เดิมฝั่งไคลเอนต์ไว้ ไม่ได้หมายถึง PRoot หรือ chroot

| การใช้งาน | พาธ |
|---|---|
| ไฟล์รวมรันไทม์ (ใน HAP) | `resources/rawfile/dsh-runtime/runtime.zip` (ชั้นนอกต้องเป็น Stored ไม่แตกออก) |
| โครงสร้างรันไทม์ที่แตกแล้ว | `<filesDir>/dsh-runtime/tree` |
| ล็อกเอนจินถาวรที่ลบข้อมูลอ่อนไหวแล้ว | `<filesDir>/dsh-runtime/engine.log` และ `.1` |
| `guestRoot` (ค่าที่ `dsh/runtime` คืนกลับ) | `<filesDir>/runtime/rootfs` |
| `HOME` / `DSH_HOME` / `DSH_AGENTS_HOME` | `<guestRoot>/root` / `root/.dsh` / `root/.agents` |
| พื้นที่ทำงานหนึ่งเดียว / โฟลเดอร์ส่งมอบงานผู้ใช้ | `<guestRoot>/root/workspace` / `root/workspace/DSH-Go` |
| โฟลเดอร์สกิลที่ระบบดูแล | `<guestRoot>/root/.dsh/skills/<name>` |
| ไฟล์ Markdown วินิจฉัย | `<DSH_HOME>/dsh-app/diagnostics.md` |

- **สัญญาไฟล์รวมเดียว ZIP32**: สมาชิกด้านในเรียงตามลำดับตัวอักษร ตัวแรกต้องเป็น `manifest.json` แบบ Stored ส่วนที่เหลือเป็น `files/<path>` แบบ Deflate ห้ามมีรายการโฟลเดอร์ การเข้ารหัส คอมเมนต์ extra data descriptor ZIP64 หรือหลายโวลุ่ม ตัวติดตั้งตรวจขนาด/SHA256/CRC และข้อห้าม ELF ทีละไฟล์ (ไฟล์ `.node.js` ที่ถูกต้องไม่โดนปฏิเสธผิดพลาด) ไฟล์ที่ไม่เปลี่ยนจะข้ามการแตก และห้ามอัปเดตโครงสร้างรันไทม์ระหว่างที่ Node กำลังทำงานหรือผ่านการใช้งานไปแล้ว ก่อนสตาร์ตจะบังคับตรวจจุดเข้าสำคัญทั้ง 6 จุด (DSH bin, `preload`, `process`, `sandbox`, `lifecycle`, `capabilities`)

## 4. การติดตั้งสกิลที่ระบบดูแล (`dsh/runtime.installManagedSkill`)

ใช้โปรโตคอลและระดับทรานแซกชันรายไฟล์เดียวกับ Android เขียนลง `<guestRoot>/root/.dsh/skills/<name>` เท่านั้น รายชื่อที่อนุญาตตามไวท์ลิสต์มี `dsh-go-ui`, `dsh-go-plugin`, `dsh-go-guide`, `dsh-go-support`, `dsh-go-visual`

- **พารามิเตอร์และงบประมาณ**: ตรวจ `requestId` (≤200 UTF-16 ห้ามซ้ำขณะยังไม่จบ), `expectedRoot` (ตรวจ canonical path ในขั้น I/O), `expectedToken` (เทียบในหน่วยความจำ), `expectedGeneration` (จำนวนเต็มบวกปลอดภัย ต้องตรงกับสิทธิ์ปัจจุบัน), `files` (1–64 รายการ ต้องมี `SKILL.md` พาธ ≤512 และห้ามพาธสัมบูรณ์/`.`/`..`) จำกัดไฟล์ละ ≤512 KiB รวมทั้งหมด ≤1 MiB (ตรวจเบื้องต้นด้วย UTF-16 + ตรวจเข้มงวดด้วย UTF-8)
- **ค่าคืนกลับ**: `{result, current, reason}` โดย `result` เป็นได้คือ `installed` / `updated` / `unchanged` / `userOwned` / `noHome` / `null` ถ้าเป็น owner เก่า token เก่า หรือเจเนอเรชันของ Node เก่า จะปฏิเสธการเขียนทั้งหมด

## 5. โปรโตคอลรายการความสามารถ (`GET /dsh-go/v1/runtime-capabilities`)

ต้องแยกสถานะ 3 ชั้นออกจากกันชัดเจน: **การมีอยู่ของโฮสต์เนทีฟ** (`LocalRuntimeState.available`) ≠ **สถานะเชื่อมต่อเอนจิน** (ยืนยันตัวตน HTTP + `$events` พร้อม) ≠ **ความสามารถของเอนจิน** (เอนด์พอยต์อ่านอย่างเดียวตัวนี้ ต้องผ่านตัวตรวจสิทธิ์และ Host/Origin guard เดิม ส่ง `Cache-Control: no-store` และถ้าไม่ใช่ GET คืน 405)

- ถ้าคิวรีความสามารถพลาดหรือได้ 404 ห้ามไปเปลี่ยน `available` เป็น false แคชความสามารถต้องผูกแน่นกับการเชื่อมต่อปัจจุบันและ `bootId` ห้ามเอาข้อเท็จจริงที่แอปรันบน HarmonyOS ไปทึกทักว่าโฮสต์ระยะไกลมีข้อจำกัดไปด้วย
- นอกจาก `v` แล้ว ฝั่งไคลเอนต์ต้องรับมือเมื่อฟิลด์อื่นหายไปได้ ค่าที่ยังไม่ได้ตรวจยืนยันให้กรอก `unknown` หรือ `null` ตรง ๆ ค่า `supported` แปลแค่เอนจินปัจจุบันประกอบชิ้นส่วนนั้นมาและคอนฟิกอนุญาตให้ใช้ รายการคำสั่งและคำอธิบายเครื่องมือใช้ `runtime/ohos/process/commands.mjs` ร่วมกัน (รวม `just-bash` ส่วนตัว การค้นหาด้วย JS ล้วน `isomorphic-git` และ Worker เฉพาะกิจ `node <script>` โดยระบุชัดว่าไม่รองรับ Python/Wasm)

## 6. ไลฟ์ไซเคิล การคุมเบื้องหน้า-เบื้องหลัง และหลักการกู้คืน

- **ขอบเขตเครื่องมือและค่าไม่แปรผันในการกู้คืน**: ก่อนรันเครื่องมือที่มีผลข้างเคียงต้องบันทึกพรีฟิกซ์การเรียกและบันทึกการส่งงาน (`dispatch`) ลงดิสก์ก่อน พอได้ผลลัพธ์กลับมาก็ลงดิสก์ก่อนแล้วค่อยส่งให้โมเดลตามลำดับ รอบที่ `dispatch` ไปแล้วแต่ไม่มีผลลัพธ์ที่เชื่อถือได้จะมีสถานะเป็น `result-unknown` (ไม่ใช่ความล้มเหลวที่รันซ้ำได้อย่างปลอดภัย) ค่าเริ่มต้นคือไม่รันซ้ำ จะลองใหม่ได้เฉพาะเมื่อพิสูจน์ได้ว่ายังไม่ส่งงาน หรือเครื่องมือนั้นมีสัญญาอ่านอย่างเดียวแบบ idempotent การยกเลิกต้องรอให้ handle และการเก็บกวาดจบก่อนถึงจะตั้งสถานะเป็น `terminated`
- **การคุมเบื้องหน้า-เบื้องหลังฝั่ง Ark (`POST /dsh-go/v1/lifecycle`)**: `onForeground`/`onBackground`/`onDestroy` ของ `UIAbility` จะขับเลข `revision` ที่เพิ่มค่าทางเดียว ส่งผ่าน `BrowserAuth` เดิม (`/?token=...` ปิด redirect เพื่อรับคุกกี้ `dsh-auth-*`) ไปที่ `http://127.0.0.1:<port>` คงที่ (ปิดพร็อกซี/แคช, connect 1s / read 3s / response ≤64 KiB) ฝั่งแบ็กเอนด์ปฏิเสธเลข `revision` ที่ย้อนหลัง
- **แยกสองสาเหตุของการหยุดชั่วคราว**: การหยุดด้วยมือ (`manualPaused` เก็บถาวรข้ามการรีสตาร์ต) กับการสังเกตสถานะเบื้องหลังจากโฮสต์ (หลังรีสตาร์ตต้องรอ Ability ปัจจุบันรายงานเข้ามาใหม่) แยกเก็บกันคนละที่ จะเปิดประตูอนุญาตเรียกเครื่องมือได้เฉพาะเมื่อโฮสต์ล่าสุดอยู่เบื้องหน้าและไม่ได้ติดหยุดด้วยมือ ระบบอาจแช่แข็งโพรเซสได้ทุกเมื่อ ค่าจาก `computePermission` สะท้อนแค่คุณสมบัติเบื้องต้น นโยบายจึงคง `may-freeze` ไว้เสมอ

## 7. การปฏิเสธจัดการแพ็กเกจปลั๊กอินอย่างชัดเจน

บนเครื่อง HarmonyOS รัน pnpm หรือโพรเซสลูกภายนอกไม่ได้ เฉพาะเมื่อ `process.platform === "openharmony"` (`runtime/patches/zzzzzzzzzzzzz-ohos-plugin-install-refusal.diff` สำหรับ OHOS เท่านั้น) ระบบจะปฏิเสธการติดตั้ง อัปเดต และถอนการติดตั้งก่อนเกิดผลข้างเคียงใด ๆ ด้วยพรีฟิกซ์คงที่ `OHOS_PLUGIN_INSTALL_UNAVAILABLE` (แต่ยังเปิด-ปิดปลั๊กอินที่ติดมากับแพ็กเกจได้):

- `installBundle` / `removeBundle` คืน `ChangeResult` ที่จบสถานะแล้ว (`application: "failed", changed: false`) เพื่อให้เข้ากับ `settleInstall` ของไคลเอนต์ทางการ ส่วน `inspect` คืน `refused("unknown", reason)` ตัว `registries` ตั้ง `resolved` เป็น `null` และชั้นล่างอย่าง `runProfilePnpm` / `runPluginCommand` โยน `ERR_OHOS_PLUGIN_INSTALL_UNAVAILABLE`
