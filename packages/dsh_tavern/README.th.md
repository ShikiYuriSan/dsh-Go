# dsh_tavern

เอนจินสวมบทบาทและโรงเตี๊ยมที่เข้ากันได้กับ SillyTavern 1.19 เขียนด้วย Dart ล้วน (`package:dsh_tavern/dsh_tavern.dart`) ดูการออกแบบผลิตภัณฑ์ที่ [docs/design/roleplay.md](../../docs/design/roleplay.md) สัญญาการเชื่อมต่อโฮสต์ SPreset / Helper ที่ [docs/SPRESET-HOST.md](docs/SPRESET-HOST.md) และประกาศสัญญาอนุญาตบุคคลที่สามที่ [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

## หน้าที่และแผนผังโมดูล

| พาธ | หน้าที่ |
|---|---|
| `lib/dsh_tavern.dart` | จุด export สาธารณะรวมศูนย์ |
| `lib/src/engine*.dart` | การประสานงานแกนเอนจิน: แชตเดี่ยว/แชตกลุ่ม (`engine_group`), ผู้กำกับเบื้องหลัง (`engine_director`), บทเนื้อเรื่องและตอนจบ (`engine_story`), ความลับแบบไดนามิก (`engine_secrets`), บริดจ์อีเวนต์การ์ด (`engine_card_events`), MVU (`engine_mvu`), บริดจ์สคริปต์ SPreset/Helper (`engine_spreset` / `engine_helper_*` / `engine_scripts*` / `engine_slash_*`), การประพันธ์และการจำลองดำเนินเรื่อง (`engine_authoring*` / `engine_gameplay*`) |
| `lib/src/prompt/` | ตัวพาร์สพรีเซ็ตและการอ่านแบบยืดหยุ่น, การประกอบ PromptManager, การประมวลผลหลังรับคำตอบสำหรับ DeepSeek |
| `lib/src/worldinfo/`, `lorebook_library.dart` | การกระตุ้น World Info ในการ์ดและแบบแยกอิสระ, การพรีวิวและแก้ไขรายการ |
| `lib/src/macros/`, `regex/`, `slash/` | การขยายมาโคร, regex สำหรับแสดงผล/ส่งออกพร้อม Worker แยกส่วน, การรันคำสั่ง STscript แบบจำกัดขอบเขต |
| `lib/src/state/`, `spreset/`, `mvu/` | สถานะโหนดและกฎแบบประกาศ (JsonLogic), โปรโตคอล SPreset, ระบบตัวแปรเนทีฟ MagVarUpdate |
| `lib/src/store/`, `io/`, `backup.dart` | การจัดเก็บต้นไม้แชต/กิ่งถาวรด้วย SQLite, การเข้ารหัส/ถอดรหัสการ์ดตัวละคร (PNG/JSON)/พรีเซ็ต/JSONL/ไฟล์ส่งออก DeepSeek, การสำรองและกู้คืนทั้งฐานข้อมูล |
| `lib/src/llm/` | ไคลเอนต์ยิงคำขอโมเดลและถอดรหัสสตรีม SSE |
| `assets/spreset_page_runtime.js` | สคริปต์รันไทม์หน้า SPreset สำหรับส่งให้โฮสต์ WebView ของแอป mount ใช้งาน |
| `tool/st_differential/` | แท่นเทียบคำขอดิบทีละไบต์กับ SillyTavern 1.19.0 พร้อมหมุดต้นทางต้นน้ำ (ดู [tool/st_differential/README.md](tool/st_differential/README.md)) |

## ค่าคงตัวหลักและขอบเขตความเข้ากันได้

- **ฐานอ้างอิงต้นน้ำ**: ยึดพฤติกรรมตาม SillyTavern 1.19.0 (`7e8663cd`), Helper 4.12.2 (`29331c36`) และ SPreset (`53bd585d`) โค้ดทั้งหมดพัฒนาขึ้นใหม่ด้วย Dart/JS อย่างอิสระ ไม่ได้แพ็กหรือรันซอร์สโค้ดต้นน้ำ
- **การจัดเก็บถาวรและความทนทานระหว่างสตรีม**: ต้นไม้กิ่งสนทนาและสถานะโหนดยึด SQLite เป็นแหล่งความจริงเพียงแหล่งเดียว เนื้อหาที่กำลังสตรีมจะเขียนเช็กพอยต์ลงดิสก์โดยหน่วงจังหวะทุก 500 ms และบังคับลงดิสก์เมื่อจบรอบ การลบโหนด/ตัวตนและการเลิกทำลบจะรักษาความสอดคล้องของโครงสร้างต้นไม้ไว้เสมอ
- **การแยกสคริปต์กับโฮสต์**: เชื่อมต่อ `TavernScriptHost` / `TavernSPresetScriptHost` ผ่าน `engine.scripts.attachHost(host)` โดย `dsh_tavern` ยังคงเป็น Dart ล้วนที่ไม่พึ่ง Flutter ส่วน WebView realm และการกำหนดเส้นทาง UI เป็นความรับผิดชอบของ `app/`
- **การคุ้มครองสัญญาอนุญาตบุคคลที่สาม**: `lib/src/slash/{FUSE,UNICODE-NAME}-LICENSE.txt`, `lib/src/state/JSONLOGIC-LICENSE.txt` และ `THIRD_PARTY_NOTICES.md` เป็นไฟล์ปฏิบัติตามข้อกำหนดที่จำเป็นสำหรับโค้ดที่พอร์ตมา ห้ามลบออก

## คำสั่งตรวจสอบ

```sh
(cd packages/dsh_tavern && dart pub get && dart analyze && dart test)
```
