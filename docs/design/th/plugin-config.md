# หน้าตั้งค่าปลั๊กอินแบบเนทีฟ (`plugin-config`)

หน้าที่ของสเปกนี้คือกำหนดโปรโตคอลสองแหล่งข้อมูล, รายการอนุญาตด้านความปลอดภัย และขอบเขตการผูกข้อมูลรับรอง เพื่อให้แอปเรนเดอร์และแก้ไขคอนฟิกทั้งหมดของปลั๊กอินภายนอกได้แบบเนทีฟ (รวมถึงฟิลด์ที่ไม่ใช่ volatile) ใช้เทียบเคียงกับ [docs/plugins/native-for-free.md](../../plugins/native-for-free.md) และโมดูลที่ลงมือพัฒนา

## ไฟล์ทางเข้าหลัก

| โมดูล | พาธ |
|---|---|
| รูปแบบบนสายและรหัสข้อผิดพลาด | `packages/dsh_client/lib/src/plugin_config_api.dart` |
| สถานะ, รายการอนุญาต และตัวเชื่อมสองแหล่งข้อมูล | `app/lib/state/plugin_config/` (`plugin_config_api.dart`, `plugin_config_scope.dart`, `plugin_config_state.dart`, `plugin_config_entries.dart`) |
| UI ฟอร์มตั้งค่าแบบเนทีฟ | `app/lib/ui/plugins/config/plugin_config_page.dart` |

## 1. สองแหล่งข้อมูลและการตรวจสอบความสามารถ

เคอร์เนล DSH ผ่าน `settings/describe` และ `settings/mutate` มองเห็นและเขียนได้เฉพาะฟิลด์ `.volatile()` แอปเลยเลือกสลับระหว่างแหล่งข้อมูลสองชุดโดยอัตโนมัติ:

- **โหมด Bridge (`BridgePluginConfigApi`)**: ใช้เมื่อโฮสต์เปิดเส้นทาง `/dsh-go/v1/plugin-config` เบื้องหลังจะส่งผ่าน `ConfigEditor` ของเอนจินไปเขียนลง `cordis.patch.yml` แล้วให้ Loader ประสานงานปรับใช้ให้มีผล (รองรับทั้งฟิลด์ปกติและ volatile)
- **โหมดสำรองแบบ Volatile (`EngineSettingsPluginConfigApi`)**: ใช้เมื่อการตรวจสอบครั้งแรกได้ 404 ที่ไม่มี error code (Bridge เก่าหรือไม่มี Bridge) หรือเชื่อมต่อผ่าน Relay (ไม่มีช่องทาง HTTP) โดยวิ่งตรงไปที่ `settings/describe` + `settings/mutate` แทน แอปจะตรวจสอบซ้ำอีกครั้งเฉพาะหลังโฮสต์รีสตาร์ต (`HostReady`) ถ้าเจอข้อผิดพลาดที่ไม่ใช่ 404 (เช่น 503) จะแจ้งข้อผิดพลาดตรงๆ ไม่ลดระดับเงียบๆ

## 2. เส้นทาง Bridge HTTP และรหัสข้อผิดพลาด

พาธฐานคือ `/dsh-go/v1/plugin-config` (บังคับผ่านการยืนยันตัวตนของ Bridge และตัวกันเส้นทาง ไม่รวมอยู่ใน `openRoutes`):

| เส้นทาง | ความหมาย |
|---|---|
| `GET /dsh-go/v1/plugin-config` | ดึงรายการและตรวจสอบความสามารถ คืนค่า `entryId`, `package`, `label`, `state`, `configurable`, `reason`, `owner`, `bundle`, `kind`, `source`, `writable` |
| `GET /dsh-go/v1/plugin-config/<entryId>` | โหลด schema แบบขี้เกียจตามรายการ (กราฟ `uid/refs` โดยโหนดแบบ live จะมี `meta.volatile`) พร้อมสตริงทึบแสง `revision` |
| `POST /dsh-go/v1/plugin-config/<entryId>` | ส่ง `{revision, ops}` (set/unset) ฟิลด์แบบ live แก้แล้วส่งทันที ส่วนฟิลด์ปกติเก็บไว้ส่งรวดเดียวตอนกด「บันทึก」แล้วยึดรายการใหม่กับ `revision` ใหม่จากผลตอบกลับเป็นหลัก |
| `credentials/describe` · `set` · `unset` | เขียนคีย์ลับที่ผูกกับ `credentialRef` แยกเป็นธุรกรรมต่างหากและไม่เคยสะท้อนค่ากลับมา **ฟิลด์ `role('secret')` แบบเปลือยจะไม่อนุญาตให้บันทึกลง profile YAML** |

- **ข้อตกลงรหัสข้อผิดพลาด**: `400 invalid-operation`, `404 entry-unavailable`, `409 conflict` (อ่านใหม่เพื่อรีเฟรช revision), `409 overridden` (ไฟล์คอนฟิกตรึงค่าไว้), `409 apply-failed` (ย้อนกลับไปใช้คอนฟิกเดิมแล้ว), `422 invalid-config` (ชี้ตำแหน่งผิดตาม `path`), `500 recovery-failed` (ต้องอ่านใหม่และรองรับการกู้คืนค่าเดิม), `503 host-unavailable` ถ้าเกิด timeout หรือสายหลุด ต้องอ่านใหม่ก่อนค่อยตัดสินใจว่าจะลองส่งซ้ำไหม ห้ามส่งซ้ำอัตโนมัติ และฝั่ง UI ต้องใช้ข้อความของแอปเองทั้งหมด ไม่เอาข้อความ error ดิบจากโฮสต์มาแสดงตรงๆ

## 3. กฎคงที่ของรายการอนุญาตด้านความปลอดภัย (ปฏิเสธเป็นค่าเริ่มต้น, `plugin_config_scope.dart`)

Bridge ครอบคลุมโปรไฟล์ทั้งชุด (รวมถึงรายการแกนกลางอย่าง `webserver`/`sandbox-policy`/`dsh-app-phone`) **รายการอนุญาตฝั่งเซิร์ฟเวอร์กับฝั่งไคลเอนต์ต้องตัดกัน (intersection) แค่ฝั่งใดฝั่งหนึ่งปฏิเสธก็ถือว่าปฏิเสธทันที**:

1. รายการ E จะผ่านได้ก็ต่อเมื่ออยู่ใน bundle B ที่เปิดใช้งานอยู่และไม่มีข้อผิดพลาด (`B.enabled && B.error == null && ((B.official && B.optional) || (B.installed && B.source != null))`) พร้อมทั้ง `rowId == E.entryId` ต้องประกาศไว้เพียงจุดเดียวในทุก bundle ที่เปิดอยู่ (รวมชั้นแกนกลางด้วย), ชื่อแพ็กเกจตรงกัน, ฝั่งเซิร์ฟเวอร์มี `owner ∈ {optional, installed}` และ `kind == plugin`
2. **เชื่อเฉพาะรายการล่าสุดที่โฮสต์ยืนยันแล้ว**: ระหว่างรีเฟรช, สวิตช์แบบ optimistic ที่ยังไม่ยืนยัน, อ่านล้มเหลว หรือแคชที่ข้ามการเชื่อมต่อ/ข้ามตัวตน ทั้งหมดถือว่าไม่อยู่ในสถานะ `confirmed` และปฏิเสธการอ่านเขียนรวมถึงการจัดการข้อมูลรับรองทั้งหมด
3. **ข้อมูลรับรองอยู่ในขอบเขตเดียวกัน**: `credentials/*` อนุญาตให้จัดการเฉพาะ `credentialRef` ที่ประกาศไว้ในฟอร์มปลั๊กอินซึ่งอยู่ในขอบเขตและอ่านเข้ามาแล้ว
4. **บังคับใช้ครบทั้ง 4 ชั้น**: ชั้นรายการ/ค้นหา, ชั้นสถานะ, ชั้นเขียน (ตรวจก่อนยิงคำขอ ถ้าไม่ผ่านโยน `PluginConfigFailure`) และชั้นหน้าจอ ต่างตรวจสอบแยกจากกันทั้งหมด
5. **ข้อยกเว้นรายการแกนกลางเพียงรายการเดียว: แถวเซิร์ฟเวอร์ MCP** แถว `mcp-server-*` (โมดูล `@deepseek-ai/dsh-mcp-manager/server` ที่ชี้ไปยังแพ็กเกจตัวจัดการซึ่งติดมากับการติดตั้ง และเป็นรายการระดับบนสุด) จะแสดงด้วย `kind: mcp-server`, `owner: core` อ่านเขียนได้เฉพาะค่าขั้นสูง (`toolLoading`, timeout ทั้งสามชนิด, `reconnect` และ `oauth.requestTimeoutMs` / `oauth.authorizationTimeoutMs` ของเซิร์ฟเวอร์ที่ล็อกอินแล้ว) ฟิลด์อื่นและตัว `oauth` เองปฏิเสธด้วย 400 ส่วนค่าเกินขอบเขตปฏิเสธพร้อมระบุ path ด้วย 422 ค่าพื้นฐานยังคงวิ่งผ่าน `connectors/saveServer` เท่านั้น แอปจะส่งคำสั่งเฉพาะรายการที่แก้จริง โดย `reconnect` ก็ส่งแยกทีละฟิลด์ย่อย รายการที่ล้างค่าจะส่ง `unset` เพื่อคืนกลับไปใช้ค่าของชั้นล่าง (ตอนแทรกลงโปรไฟล์) ถ้าไม่มีก็ลบออกแล้วใช้ค่าเริ่มต้นของโฮสต์ซึ่งตรงกับข้อความสีจางในช่องกรอก รายการตั้งค่าปลั๊กอินของแอปจะไม่รวมแถวกลุ่มนี้ (เพราะ owner เป็น core) มีแค่หน้า「ขั้นสูง」ของเซิร์ฟเวอร์แบบกำหนดเองเท่านั้นที่เรียกใช้ (`app/lib/ui/plugins/mcp/mcp_server_advanced_page.dart`) ตรวจสอบได้ด้วย `node --test runtime/tests/plugin-config-mcp-server.test.mjs`

## คำสั่งตรวจสอบขั้นต่ำ

```bash
(cd packages/dsh_client && dart test test/plugin_config_api_test.dart)
(cd app && flutter test test/plugin_config/)
```
