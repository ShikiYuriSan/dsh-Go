# services/share-worker

บริการ Cloudflare Worker คู่หูของ DSH Go ทำหน้าที่ดูแลลิงก์แชร์บทสนทนาแบบเข้ารหัส โฮสต์หน้าเว็บหลักแบบสแตติก API ของเวิร์กชอป (Workshop) รวมถึงแค็ตตาล็อกเผยแพร่ตลาดสัตว์เลี้ยงและตารางอะแดปเตอร์

- สัญญาข้อมูลเวิร์กชอป v1: [docs/workshop-api.th.md](docs/workshop-api.th.md) (`app/lib/workshop/workshop_models.dart` อ้างอิงตรงตามสัญญานี้)
- การออกแบบระบบแชร์และการดีพลอย: [docs/design/sharing.md](../../docs/design/sharing.md), [docs/design/workshop.md](../../docs/design/workshop.md), [docs/ops/workshop-deploy.th.md](../../docs/ops/workshop-deploy.th.md)
- สัญญาอนุญาต Unicode 15.0 ในตัว: [third_party/Unicode-15.0-LICENSE.txt](third_party/Unicode-15.0-LICENSE.txt) (ห้ามลบ)

## เส้นทางตลาดสัตว์เลี้ยงและตารางอะแดปเตอร์ (Schema 1)

| พาธ | การตอบกลับ |
|---|---|
| `/market/pets.json` | แค็ตตาล็อกสัตว์เลี้ยง schema 1 ปัจจุบัน |
| `/market/adapters.json` | แค็ตตาล็อกตารางอะแดปเตอร์ schema 1 ปัจจุบัน |
| `/market/adapters/<moc>.json` | รายการแค็ตตาล็อกสำหรับลายนิ้วมือโมเดลเดี่ยว |
| `/market/pets/<id>/<version>/<sha>.zip` (รวม `<sha>.png`/`.gif` ในพาธเดียวกัน) | แพ็กเกจสัตว์เลี้ยงแบบมาตรฐานและภาพพรีวิว |
| `/market/adapters/<moc>/<sha>.json` | ตารางอะแดปเตอร์ market-v1 แบบแก้ไขไม่ได้ |

- **แหล่งเผยแพร่หลักเพียงแหล่งเดียว**: ฝั่งไคลเอนต์ยึดเส้นทางของ Worker เป็นแค็ตตาล็อกอ้างอิงหลัก เบื้องหลังผูกกับจุดเผยแพร่ CAS เดียวบน R2 คือ `market/_publication-v1/{pets,adapters}.json` (ห้าม fallback ไปอ่านไดเรกทอรี R2 เปล่า) URL ในดัชนีอนุญาตเฉพาะพาธสัมพัทธ์จากราก แหล่งต้นน้ำกำหนดด้วย `MARKET_SOURCE_URL` และปฏิเสธการรีไดเรกต์
- รองรับ `GET`/`HEAD`/`OPTIONS` (เมธอดอื่นคืน 405) ดัชนีรองรับ `ETag`/`If-None-Match` ส่วนอาร์ติแฟกต์รองรับ `Range` และการอ่านแบบมีเงื่อนไข การย้ายสถานะเก่าทำแบบแบ่งชุดต่อรอบพร้อมตรวจ JSON โดยไม่กระทบ KV และแค็ตตาล็อกสแตติกของตลาดปลั๊กอินที่มีอยู่เดิม

## การตรวจสอบและทดสอบเชื่อมต่อ HTTP เวิร์กชอปในเครื่อง

```sh
# ยูนิตเทสต์ของ Worker
(cd services/share-worker && npm test)

# ทดสอบเชื่อมต่อในเครื่องแบบครบวงจร (ตัวแทน GitHub API บน 127.0.0.1 แบบ self-signed TLS + Worker ในเครื่อง + ติดตั้ง/ถอนการติดตั้งด้วย Dart client จริง)
# ต้องมี Node 22.19–25 (รองรับ stripTypeScriptTypes transform), site/build/share ที่เตรียมไว้แล้ว และสภาพแวดล้อม Flutter
node services/share-worker/scripts/workshop-e2e.mjs

# รันเฉพาะส่วน Node/Worker (คืน PARTIAL, exit code 2)
node services/share-worker/scripts/workshop-e2e.mjs --skip-dart
```
