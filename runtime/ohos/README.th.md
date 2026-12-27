# runtime/ohos

คอมโพเนนต์รันไทม์สำหรับเอนจิน Node 24.22.1 (`--jitless`) ในโพรเซสเดียวกันบน HarmonyOS ภาพรวมสถาปัตยกรรมดูใน [docs/architecture.md](../../docs/architecture.md) และ [docs/design/harmonyos/th/README.md](../../docs/design/harmonyos/th/README.md) การบิลด์โปรเจกต์และ HAP ดูใน [app/ohos/README.th.md](../../app/ohos/README.th.md) ส่วนเกตตรวจสอบแบบจุดเข้าเดียวดูใน [tooling/ohos/GATES.th.md](../../tooling/ohos/GATES.th.md)

## จุดสตาร์ตหนึ่งเดียว

ฝั่งโฮสต์สตาร์ตจุดเข้าหลักของ DSH ที่ล็อกไว้ผ่าน `dsh_node_start` โดยส่งพรีโหลดแค่ตัวเดียวคือ `--import /absolute/path/runtime/ohos/preload.mjs` (ปฏิเสธ `NODE_OPTIONS` ที่ไม่ว่าง) ตัว `preload.mjs` จะตั้งค่าเริ่มต้นตามลำดับคงที่ดังนี้:

1. **ป้องกัน `Intl.Segmenter` บน small-icu**: โหลด `intl-segmenter.mjs` ถ้า `process.config.variables.icu_small` เป็นจริง หรือ `Intl.Segmenter` เนทีฟหายไป/โยน error ระบบจะติดตั้งตัวสำรองแบบ JS ล้วนให้ (ครอบคลุมทั้งโหมดปกติ เซฟโหมด และ Worker ที่สืบทอด `--import` ส่วน full-ICU คงใช้ของเนทีฟตามเดิม)
2. **ขอบเขตโพรเซส**: เมื่อ `process.platform === 'openharmony'` จะบล็อก `child_process` (โยน `ERR_OHOS_NO_SPAWN`) พร้อมดึงค่า `DSH_GO_OHOS_LINUX_DIRECTORY`, `DSH_GO_OHOS_NATIVE_LIBRARY_DIR` และการอนุญาตโฟลเดอร์ `files/process-authority.mjs`
3. **ชั้นพื้นฐานเครือข่าย**: await ตัว `net/dsh-preload.mjs` เพื่อสร้าง dispatcher ปลอดภัยที่อิง `node:http(s)` (ดูใน [net/README.md](net/README.md))
4. **รอยต่อการเผยแพร่แบบอะตอมิก**: โหลดสมุดบัญชีถาวรและบริการเผยแพร่แบบไม่เขียนทับใน `publication/`

ทุกกิ่งโค้ดในโปรดักชันเชื่อเฉพาะ `process.platform === 'openharmony'` จริง หรือ `Symbol.for('dsh.go.ohos.sim') === true` ที่พรีโหลดสำหรับเทสต์ตั้งไว้เท่านั้น ไม่อ่านสวิตช์ตัวแปรสภาพแวดล้อมรุ่นเก่า เมื่อ Worker สืบทอด `--import` ไปก็จะข้ามบริการเฉพาะของเอนจินหลัก

## ภาพรวมโฟลเดอร์

| โฟลเดอร์ / ไฟล์ | หน้าที่และเอกสารรายละเอียด |
|---|---|
| `preload.mjs` | จุดเข้าพรีโหลดหนึ่งเดียวตอนสตาร์ตโปรดักชัน |
| `node/` | ครอสบิลด์ `libnode.so` เฉพาะ HarmonyOS (ดูใน [node/BUILD.md](node/BUILD.md)) และแพตช์ส่งซ้ำ `FormData` เมื่อเจอรีไดเรกต์ 307/308 สำหรับ Undici 7.30.1 ในตัว (`patch-undici.mjs` ใช้ `Blob` คง boundary เดิมตอนบิลด์) |
| `net/` | การส่งข้อมูล HTTP/HTTPS และนโยบายพร็อกซีแบบไม่พึ่ง WASM (ดูใน [net/README.md](net/README.md)) |
| `process/` | Shell เสมือน (just-bash), rg (re2js), Git แบบจำกัดขอบเขต (isomorphic-git), Worker รันสคริปต์ Node, การจัดเส้นทางคำสั่ง และโฟลเดอร์ที่อนุญาต (ดูใน [process/README.md](process/README.md)) |
| `linux/` | guest Linux RISC-V แบบ TinyEMU ทางเลือกในแอป พร้อมสัญญาควบคุม `/dsh-go/v1/linux` (ดูใน [linux/README.md](linux/README.md) และ [linux/native/README.md](linux/native/README.md)) |
| `python/` | การต่อสายและบิลด์ซับอินเทอร์พรีเตอร์ CPython 3.14.7 เนทีฟ (ดูใน [python/README.md](python/README.md)) |
| `image/` | สูตรบิลด์ปลั๊กอิน Node เข้ารหัส/ถอดรหัสภาพสำหรับ SDK 26 (ดูใน [image/BUILD.zh.md](image/BUILD.zh.md) และ [image/SOURCES.md](image/SOURCES.md)) |
| `package/` | เตรียมอินพุตรันไทม์ (`prepare-inputs.py`) และประกอบแพ็กเกจรันไทม์ที่ผ่านการตรวจ (`compose-runtime.py`) |
| `licenses/` | ข้อความใบอนุญาตบุคคลที่สามของชุดปิด 91 แพ็กเกจที่ล็อกไว้และตัวตรวจ (ดูใน [licenses/README.md](licenses/README.md)) |
| `host/`, `publication/`, `capabilities/`, `lifecycle/`, `native/` | รอยต่อหลักฝั่งโฮสต์และสคริปต์ครอสบิลด์ตามรายละเอียดด้านล่าง |

## สรุปรอยต่อหลัก

### 1. การเผยแพร่แบบอะตอมิกเฉพาะรายและตัวตัดวงจรเมื่อแครช (`host/`, `publication/`)
- การเขียนไฟล์แนบและเซสชันทำตามการเผยแพร่แบบไม่เขียนทับในโปรโตคอล 1: ลองทำ hard link ก่อน ถ้าติดข้อจำกัดค่อยเขียนลงไฟล์ชั่วคราวเฉพาะในโฟลเดอร์เดียวกันด้วย `open('wx')` สั่ง `fsync` แล้วค่อย `rename`
- `publication/` ดูแลสมุดบัญชีถาวร: จดทะเบียนพาธชั่วคราวก่อนเรียก `open('wx')` ยืนยันตัวตนไฟล์กับมาร์กเกอร์สุ่มก่อนเขียนไบต์แรก แล้วค่อยถอนทะเบียนตอนปิดงาน ถ้าแครชผิดปกติจะจุดมาร์กเกอร์ตัดวงจร (`disabled-after-crash`) เพื่อกันการรันซ้ำมาปนเปื้อนไฟล์ที่มีอยู่แล้ว

### 2. การสอบถามความสามารถรันไทม์ (`capabilities/`)
- ปลั๊กอิน Cordis เปิดอินเทอร์เฟซแบบยืนยันตัวตน `GET /dsh-go/v1/runtime-capabilities` (ใช้ `connection.requestRejection(req)` เดิม ไม่อนุญาตให้อ่านแบบไม่ระบุตัวตน คืน `Cache-Control: no-store` และถ้าไม่ใช่ GET คืน 405)
- อ่านสถานะสดจากแต่ละบริการทุกครั้งที่เรียก (ไม่แคช ไม่ไปกระตุ้นการโพรบหรือติดตั้ง) คืนฟิลด์ `v: 1`, `bootId`, `platform`/`arch`/`nodeVersion`, `publication.atomic`, `shell`/`processSpawn`/`nodeScripts`/`python`, `wasm`, `plugins.marketInstall`, `storage.sessionLock`, `background` เป็นต้น

### 3. ขอบเขตเครื่องมือ การหยุดเชิงตรรกะ และการกู้คืน (`lifecycle/`)
- ประกอบเข้าไปในโปรไฟล์ Cordis ของ OHOS ถัดจาก subprocess และ sessions ทำงานคู่กับแพตช์เป้าหมาย `ohos` ใน `pins.json` เพื่อต่อเข้าเส้นทาง AgentLoop, deadline และ spill
- การเรียกเครื่องมือแต่ละครั้งลงดิสก์ตามสเตตแมชชีนโดยใช้ `(sessionId, callSeq)` เป็นคีย์หลัก: `prepared` → `dispatch` (append แล้ว `fsync`) → `returned` → `outcome` (เก็บโพรเจกชันข้อความที่สร้างครั้งเดียว) → `committed` → `reconciled` ตอน cold start หรือกู้คืนเบื้องหน้า-เบื้องหลังจะกระทบยอดตามลำดับ งานที่ยังไม่ปิดจบจะคงข้อเท็จจริงว่าไม่ทราบผล ไม่แอบรันซ้ำหรือปั้นผลเป็นสำเร็จ โฟลเดอร์ล็อกเริ่มต้นคือ `DSH_HOME/ohos-lifecycle`

### 4. ครอสบิลด์ส่วนขยายเนทีฟและการแยก N-API (`native/`)
- **กฎเหล็กการแยก N-API**: ปลั๊กอิน Node อยู่ในสภาพแวดล้อม Node V8 **ต้อง** force-include `runtime/ohos/node/napi-rename.h` และลิงก์กับ `dsh_napi_*` ที่ `libnode.so` ส่งออก (คงชื่อจุดเข้า `napi_register_module_v1` ไว้ตามเดิม) ห้ามนำเข้า `napi_*` เปลือยจาก `libace_napi.z.so` ของ ArkTS เด็ดขาด ผลผลิตทุกชิ้นต้องผ่านการตรวจด้วย `host/napi_isolation.py` และแจกจ่ายเฉพาะใน HAP ที่เซ็นชื่อแล้ว
- `native/build-hap-libs.py`: รวบรวมและเตรียมไลบรารีเนทีฟพื้นฐานทั้งหมดที่ HAP ต้องใช้
- `native/build-flock.py`: ครอสบิลด์ `system.node` จาก `src/flock.c` ของ `@deepseek-ai/node-addon-system@0.1.2` ที่ล็อกไว้ (ไม่พอร์ต Landlock)
- `native/loader/build-loader.py`: บิลด์แพ็กเกจแพลตฟอร์ม `require-builtin` จาก `deepseek-ai/dsh-node-addon-require-builtin@0.1.9` ที่ล็อกไว้ (`source-pins.json`, `NARB_PRODUCT=1`) โดยพึ่งสัญลักษณ์ V8/Realm 6 ตัวที่ `libnode.so` ส่งออก
