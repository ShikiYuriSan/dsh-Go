# AGENTS.md

[中文](AGENTS.md)

dsh-Go: Flutter UI + ไคลเอนต์ Dart + เอนจิน DSH แบบแพตช์; Android(PRoot/Kotlin) · iOS(NodeMobile/Swift) · HarmonyOS(Node/ArkTS)
**จุดเริ่มต้น**: สถาปัตยกรรม [`docs/architecture.md`](docs/architecture.md) · ชุดตรวจ [`CONTRIBUTING.md`](CONTRIBUTING.md) ([ไทย](CONTRIBUTING.th.md)) · แพลตฟอร์ม [`app/ios/README.md`](app/ios/README.md) / [`app/ohos/README.md`](app/ohos/README.md)

## ขั้นตอนเริ่มงานของ Agent

1. **ดูแผนที่ก่อนอ่านโค้ด**: เปิดตารางสายงานแนวตั้งใน `docs/architecture.md` §3 เพื่อตรงไปยังจุดเริ่มต้นฝั่ง UI/State/Client/Bridge/Native แล้วอ่านเฉพาะซอร์สโค้ดกับเทสต์เป้าหมาย **ยึดซอร์สโค้ดและเทสต์เป็นแหล่งความจริงหลัก** ไม่ต้องไปขุดร่างเอกสารเก่า
2. **กำหนด Non-goals**: แก้ให้น้อยที่สุด ไม่รีแฟกเตอร์โค้ดที่ไม่เกี่ยว ไม่แก้ไฟล์ที่สร้างจากตัวสร้างด้วยมือ และไม่ใส่โค้ดดักป้องกันที่ไม่มีเงื่อนไขเกิดจริง
3. **ตรวจสอบครบแนว**: รันชุดตรวจตลอดสายงานที่แก้ ถ้าเปลี่ยนโครงสร้างโฟลเดอร์ ช่องทาง โปรโตคอล หรือสายการสร้างไฟล์ ให้ปรับ `docs/architecture.md` ตาม แล้วรัน `python3 tooling/check_docs_hygiene.py`

## คำสั่งตรวจที่ใช้บ่อย (CI ดู `CI OK` ใน `.github/workflows/ci.yml` แต่ใช้แทนเครื่องจริงไม่ได้)

| ส่วนที่แก้ | คำสั่ง |
|---|---|
| Flutter | `(cd app && flutter analyze && flutter test)` |
| แพ็กเกจ Dart | `(cd packages/<dsh_client\|dsh_remote\|dsh_tavern> && dart analyze && dart test)` |
| บริดจ์ / แพตช์ | `node --test runtime/tests/*.test.mjs` · `python3 -I runtime/tests/test_patch_dsh.py` |
| Plugin SDK | `(cd sdk/plugin-kit && npm test)` |
| ตัวสร้าง / เกต | `python3 app/tool/l10n_merge.py --check && python3 app/tool/guide_sync.py --check && python3 app/tool/make_replay_viewer.py --check && node sdk/plugin-kit/scripts/sync-skill.mjs --check && python3 tooling/check_docs_hygiene.py` |
| ช่องทาง iOS | `python3 -B tooling/ios/test-channel-contract.py` |
| HarmonyOS | `tooling/ohos/check-arkts.sh --sdk <SDK> --hms-stubs` · `bash tooling/ohos/run-gates.sh --config <in.json> --out <dir>` |

## เส้นแดงห้ามละเมิด

- **ห้ามรับ PR ภายนอก (สำคัญสุด)**: ไม่รับและไม่เมิร์จ PR จากภายนอก ให้ปิดแล้วแนะนำไปเปิด Issue แทน (`.github/workflows/pr-gate.yml`) และอย่าสร้าง PR เองถ้าไม่ได้รับคำสั่ง
- **ซอร์สโค้ดและไฟล์ที่สร้างขึ้น**: ห้ามแก้ด้วยมือใน `app/build/`, `.dart_tool/`, `app/lib/l10n/gen/`, `app/assets/skills/*`, `sdk/plugin-kit/types/`, `replay_viewer.g.dart` ถ้าแก้ `app/lib/l10n/parts/*_zh.arb` กับ `*_en.arb`, `docs/guide/` (รวม `harmony/`), `sdk/plugin-kit/skill/` ให้รันตัวสร้างใหม่ทุกครั้ง ถ้าแก้ `runtime/patches/` ให้ซิงก์ `pins.json` (รวม `targetSets`) และซิงก์ภาษาจีน-อังกฤษของ `README` / `CONTRIBUTING` / `SECURITY` ให้ตรงกัน
- **โปรโตคอลและการกระทำที่มีความเสี่ยง**: แก้ไคลเอนต์ บริดจ์ หรือปลั๊กอินต้องเช็กความเข้ากันได้ของอีกฝั่งด้วย การลบเซสชัน สิทธิ์ หรือข้อมูลรับรองให้ยึดฝั่งโฮสต์เป็นหลัก ถ้าล้มเหลวต้องคืนรหัสข้อผิดพลาดที่คงที่ ห้ามกลืน error
- **สามแพลตฟอร์มและเครื่องจริง**: ควบคุมมือถือ Android / PRoot / เปิดตรง / อัปเดต ต้องตรวจบนเครื่องจริง ถ้าไม่มีเอนจินให้เขียนว่า “ไม่ได้รัน” ช่องทางฝั่ง iOS ให้เทียบกับ `tooling/ios/CHANNEL_COVERAGE.md` ฝั่ง HarmonyOS ให้ใช้ UI ร่วมกันก่อน เงื่อนไขเฉพาะแพลตฟอร์มเช็กที่ `operatingSystemProvider == 'ohos'` (ไม่ใช่ `androidSystemFeaturesProvider`) ห้ามเปลี่ยนไบต์ฝั่ง Android เขียน ArkTS แบบเข้มงวด ส่วน HMS / เบื้องหลัง / เสียง / การ์ด ต้องทดสอบบนเครื่องจริง
- **ข้อมูลรับรองและความเป็นส่วนตัว**: ห้ามล็อก แสดงผล หรือเก็บลงรีโพซึ่งคีย์ลับ / token / cookie / `DSH_OHOS_SIGN` และต้องตรวจแพ็กเกจวินิจฉัยด้วยตาตัวเองก่อนส่งออก
- **ความปลอดภัยของ Git**: fast-forward จาก `origin/main` แล้วแตกบรานช์แยกทำงาน อย่าแตะการแก้ไขของคนอื่น stage เฉพาะพาธที่ระบุชัดเจน (ห้ามใช้ `git add .` / `-A`) อย่า commit / push / tag / ออกรีลีส หรือ force push `main` ถ้าไม่ได้รับคำสั่ง หลังเมิร์จแล้วให้เคลียร์ worktree/บรานช์ และ fast-forward ต้นไม้หลักให้เรียบร้อย

## รสนิยมวิศวกรรมและการกันโค้ดเสื่อมสภาพ

- **ห้ามดักป้องกันเกินเหตุและสร้างความเป๊ะจอมปลอม**: เส้นทางภายในที่ระบบไทป์หรือชั้นบนรับประกันอยู่แล้วให้เชื่อใจได้เลย ไม่ต้องซ้อนดัก null หลายชั้น ทำ fallback ปลอม สั่ง retry หรือเพิ่ม state machine เกินจำเป็น **อย่าคิดเงื่อนไขตรวจสอบเข้มงวดเกินความต้องการ ตัดช่วงแบบแข็งทื่อ หรือใส่เกราะกันพลาด “เผื่อไว้ก่อน”** ให้จัดการเฉพาะขอบเขตภายนอกจริง ๆ (อินพุตผู้ใช้ / เครือข่าย / ช่องทาง native / I/O / ขอบเขตความปลอดภัย) อย่างกระชับและชัดเจน แฟล็กสถานะต้องระบุจุดตั้งค่าและจุดล้างค่าให้ชัด
- **กันไฟล์บวม เขียนโค้ดให้สั้นและตรงประเด็น**: โลจิกใหม่อย่ายัดลงไฟล์ยักษ์ที่มีอยู่แล้ว ให้แยกตามหน้าที่อย่างเป็นธรรมชาติ (แต่ก็ห้ามสร้างชั้น abstraction เปลือยที่ไร้ประโยชน์) เดินเส้นตรงที่สั้นที่สุดให้ทำงานได้จริงก่อน ไม่ต้องเพิ่มสวิตช์นอกโจทย์ ไม่สร้างตารางติดตาม รายการเช็ก หรือรายงานเกินจำเป็น ไม่เปิดโฟลเดอร์คู่ขนาน อ่านเอาต์พุตจริงเพื่อหาต้นตอปัญหา (ถ้าขัดกันให้ยึดเส้นแดง)
- **กติกาการรับเอกสาร**: เลิกสร้างเอกสารสัญญารายแพตช์ใน `docs/maintenance/` แล้ว (ให้เขียนไว้ในคอมเมนต์หัวเทสต์ + Commit/PR แทน) ห้ามส่งบันทึกระหว่างทาง ไดอารี หรือโน้ตรอบงาน (ร่างชั่วคราวเก็บไว้ใน `.harness-tmp/` หรือลบทิ้งก่อนเมิร์จ) เอกสารระยะยาวใน `docs/design/` ต้องลงทะเบียนใน `docs/architecture.md` (ฝั่ง HarmonyOS ลงใน `docs/design/harmonyos/README.md`)
- **คอมเมนต์**: เขียนเฉพาะ Why / เงื่อนไขไม่แปรผัน / จุดพลาดง่าย ห้ามเล่าซ้ำ What ห้ามใส่เลขรอบงาน (`Pro` / `W17` / `STAGE*` / `Phase` / `CR-*`) และห้ามทิ้งลิงก์ตาย

## สกิล

[pr](.agents/skills/pr/SKILL.md) · [review](.agents/skills/review/SKILL.md) · [flutter-motion](.agents/skills/flutter-motion/SKILL.md) · [bug](.agents/skills/bug/SKILL.md) · [audit](.agents/skills/audit/SKILL.md) · [vuln-check](.agents/skills/vuln-check/SKILL.md) (`CLAUDE.md` เป็น symlink ชี้มาที่ไฟล์นี้)
