# โค้ดแชร์และลิงก์บทสนทนาแบบฝากโฮสต์

หน้าที่: กำหนดรูปแบบ ขอบเขตการเข้ารหัส API ของ Worker การจำกัดอัตราและวันหมดอายุ รวมถึงโครงสร้างทรัพยากร Cloudflare ของโค้ดแชร์ปลั๊กอิน/การตั้งค่า (`dshgo://share/*`, ไฟล์ `.dshgo`) และลิงก์บทสนทนาแบบฝากโฮสต์ที่เข้ารหัสตั้งแต่ต้นทางจนถึงปลายทาง (`https://go.chimneys.ai/c/<id>#k=<key>`)

## เส้นทางไฟล์หลัก

| โมดูล | เส้นทาง |
|---|---|
| การเข้ารหัส/ถอดรหัสและนำเข้า/ส่งออกโค้ดแชร์ | `app/lib/share_code/` (`share_codec.dart`, `share_models.dart`, `share_link.dart`, `conversation_share.dart`, `replay_viewer.g.dart`), `app/lib/ui/share_code/`, `app/lib/ui/share/` |
| ไคลเอนต์บทสนทนาแบบฝากโฮสต์และการเข้ารหัสต้นทางถึงปลายทาง | `app/lib/share_hosted/` (`hosted_client.dart`, `hosted_config.dart`, `hosted_crypto.dart`) |
| Deep link และหน้า Landing | `app/lib/links/app_links.dart`, `app/tool/make_replay_viewer.py`, `site/share/{index.html,share.js,viewer.js}` |
| ฝั่งเซิร์ฟเวอร์ Cloudflare Worker | `services/share-worker/src/` (`index.ts`, `routes.ts`, `api.ts`, `download-page.ts`, `stats.ts`, `github.ts`), `services/share-worker/wrangler.jsonc` |

## 1. โค้ดแชร์และไฟล์ `.dshgo`

| พาหะ | รูปแบบ | การใช้งาน |
|---|---|---|
| Deep link ของแอป | `dshgo://share/<kind>?p=<code>` / `dshgo://share/profile?gist=<id>&c=<sum>` | เปิดแอปเพื่อนำเข้าโดยตรง (`kind`: `plugin` / `profile`) |
| หน้า Landing บนเว็บ | `https://go.chimneys.ai/share/#p=<code>` (รองรับ `go.dshtui.com/share/` เดิมและ GitHub Pages ด้วย) | ส่งต่อในแอปแชตให้เห็นพรีวิวแล้วปลุกแอปขึ้นมาเปิด |
| ไฟล์ในเครื่อง | `*.dshgo` (`application/vnd.dshgo+json`) | บันทึกเป็นไฟล์จากหน้าต่างแชร์แล้วส่งต่อทาง WeChat หรือเครื่องมืออื่น |

- **เงื่อนไขความปลอดภัย**: การส่งออกการตั้งค่าต้องผ่าน `settings_sanitizer.dart` เพื่อล้าง API Key / token / ข้อมูลรับรองทั้งหมดออก การส่งออกบทสนทนาเพื่อแชร์ต้องผ่านตัวคัดกรองข้อมูลลับ และก่อนนำเข้าทับการตั้งค่าในเครื่องต้องสร้างจุดกู้คืนด้วย `restore_point.dart` เสมอ

## 2. ลิงก์บทสนทนาแบบฝากโฮสต์ (เข้ารหัสตั้งแต่ต้นทางจนถึงปลายทาง)

- **กฎเหล็กของการเข้ารหัสต้นทางถึงปลายทาง**: แอปบีบอัดและเข้ารหัสข้อความดิบในเครื่องแล้วค่อยอัปโหลดเฉพาะไซเฟอร์เทกซ์ ส่วนคีย์ถอดรหัสใส่ไว้ใน URL fragment (`#k=<key>`) เท่านั้น ไม่มีวันถูกส่งไปหาเซิร์ฟเวอร์ ตัวอ่านบนเว็บจะดึงไซเฟอร์เทกซ์มาถอดรหัสเองในเบราว์เซอร์ พอกด "เปิดด้วย dsh-go" จะพาไปที่ `dshgo://go.chimneys.ai/c/<id>#k=<key>`
- **Worker HTTP API** (`https://go.chimneys.ai`):

| เส้นทาง | คำขอ / การยืนยันตัวตน | การตอบกลับและข้อจำกัด |
|---|---|---|
| `POST /api/v1/c?ttl=7d\|30d\|forever` | ไซเฟอร์เทกซ์ `application/octet-stream` (≤20 MB, ค่าเริ่มต้น `30d`) | `201 {id, deleteToken, ...}` |
| `GET /api/v1/c/<id>` | สาธารณะ | `200` ไซเฟอร์เทกซ์ดิบ หรือ `404` (ไม่มีอยู่ / ถูกลบ / หมดอายุ) |
| `DELETE /api/v1/c/<id>` | `Authorization: Bearer <deleteToken>` หรือ `X-Admin-Key` | `204` (`401`/`403`/`404`) |
| `GET /api/github/stars` | พร็อกซีสาธารณะ | `200 {stars}` (Worker เรียก GitHub API ให้ ผู้เข้าชมไม่ต้องต่อตรง) |

- **การแยกเส้นทาง TTL และวงจรชีวิต R2** (แบ่งพรีฟิกซ์บัคเก็ตตามอักขระตัวแรกของ ID): `7d/` (`0-9 A-J`, หมดอายุ 7 วัน), `30d/` (`K-Z a-d`, ค่าเริ่มต้น หมดอายุ 30 วัน), `keep/` (`e-z`, ถาวร)
- **การจำกัดอัตรา (ตาม IPv4 / IPv6 `/64`)**: อัปโหลดระยะสั้น `5 ครั้ง/นาที` (`UPLOAD_BURST 42001`) + `20 ครั้ง/ชั่วโมง` (KV `QUOTA` นับเฉพาะครั้งที่สำเร็จ) อ่าน/ลบ `120 ครั้ง/นาที` (`READ_LIMIT 42002`) สถิตินิรนามใช้ `42003` ส่วนการลบโดยแอดมินไม่จำกัด

## 3. โครงสร้างทรัพยากร Cloudflare

| ทรัพยากร | รหัสและหน้าที่ |
|---|---|
| Worker และโดเมน | `dshgo-share` → `go.chimneys.ai` (โดเมนบัคเก็ตดาวน์โหลดสาธารณะคือ `dl.chimneys.ai`) |
| R2 Bucket | `dshgo-share` (ส่วนตัว: ไซเฟอร์เทกซ์ที่ฝากไว้, สถานะเวิร์กชอป); `dshgo-dl` (อ่านสาธารณะ: ไฟล์ออกรุ่น, แพ็กสาธารณะของเวิร์กชอป, ดัชนี `market/`) |
| KV / Durable Object | `dshgo-share-quota` (โควตา); `BetaGuard` (ช่องทางทดสอบภายใน); `StatsSalt` (salt นิรนามที่หมุนเปลี่ยนรายวัน) |
| Analytics Engine | `dshgo_downloads`, `dshgo_checks`, `dshgo_usage` (ไม่เก็บ IP มิติการเก็บสถิติดูที่ [usage-metrics.md](usage-metrics.md) และ [../../release.md](../../release.md)) |
| Secrets (เก็บนอกคลังโค้ดเท่านั้น) | `ADMIN_KEY`, `BETA_SECRET`, `USAGE_SECRET` |

## คำสั่งตรวจสอบขั้นต่ำ

```bash
(cd app && flutter test test/share_code/ test/share_hosted/ test/share/)
(cd services/share-worker && npm test)
```
