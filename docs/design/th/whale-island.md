# กล่องจำลอง 3 มิติเกาะวาฬ (Whale Island)

> 2026-12-07 สถาปัตยกรรมกล่องจำลอง 3 มิติเกาะวาฬแบบสร้างด้วยโค้ดที่ไม่ซ้ำกันรายบุคคล สำหรับพิธีสะสมของ GitHub Stargazer ในหน้า "ตั้งค่า › เกี่ยวกับ": ครอบคลุมโปรโตคอล DNA เชิงขั้นตอน 9 มิติแบบมีข้อจำกัด บริการออกเลขลำดับและตรวจซ้ำ DNA ระดับโลกบน Cloudflare Durable Object แกนเรนเดอร์ Three.js + CC0 KayKit แบบออฟไลน์ล้วน รวมถึงแคช WebP นิ่งฝั่ง Flutter และวงจรชีวิต WebView แบบโหลดเมื่อใช้งาน

## 0. สรุปสถาปัตยกรรม

- **หน้าเกี่ยวกับไม่กิน VRAM ค้างไว้ เปิดเข้ากล่องจำลอง 360° เฉพาะตอนกด**: ตอนหน้าเกี่ยวกับนิ่งอยู่จะเรนเดอร์แค่ภาพพรีวิว WebP นิ่งที่แคชไว้ในเครื่อง หรือการ์ดสะสมจิ๋วด้วย Flutter ล้วน (ไม่มี WebView / WebGL รันค้าง) พอแตะเปิด `WhaleIslandStageSheet` ถึงจะสตาร์ทเซิร์ฟเวอร์ loopback บน `127.0.0.1` พอร์ตสุ่มพร้อมโทเคนใช้ครั้งเดียวเพื่อเสิร์ฟไฟล์เดี่ยวออฟไลน์ล้วน `app/assets/whale_island/index.html` และพอปิดออกก็เรียก `window.__WHALE_API__.dispose()` แล้วปิดพอร์ตทันที
- **DNA เชิงขั้นตอน 9 มิติแบบมีข้อจำกัด — ไม่ซ้ำกันและไม่มีการซ้อนทับทะลุโมเดลเด็ดขาด**: `WhaleIslandDNA v1` (`schemaVersion: 1`) ประกอบด้วย `6 themes × 4 layouts × 3 windows × 8 whalePalettes × 5 whaleAccessories × 6 accentPalettes × 4 plants × 4 heroProps × 3 moods = 829,440` รูปแบบสมบูรณ์ (ถ้าไม่รวมช่วงเวลาเริ่มต้น `defaultMood` รูปแบบโครงสร้างพื้นที่และสิ่งของ 8 มิติมีทั้งหมด `276,480` แบบ) เลย์เอาต์เฟอร์นิเจอร์ทั้ง 4 ชุดใช้พิกัดสล็อตที่ตรวจเช็กไว้ล่วงหน้า ป้องกันการวางสุ่มจนทะลุผนังหรือลอยกลางอากาศ
- **ออกเลขลำดับและตรวจซ้ำระดับโลกอย่างเป็นทางการด้วย Cloudflare SQLite Durable Object**: ต่อยอดบน `services/share-worker` ที่มีอยู่ (`https://go.chimneys.ai`) โดยเพิ่ม `WhaleIslandRegistry` (ไมเกรชัน SQLite DO `v3`) เซิร์ฟเวอร์จะออกเลขลำดับ `serialNo` เพิ่มขึ้นทีละหนึ่งระดับโลก (`1, 2, 3, ...`) เฉพาะบัญชีที่ตรวจผ่าน GitHub `GET /user/starred/ccch1mneyyy/dsh-go` ได้สถานะ `204` เท่านั้น และล็อก `dnaHash` ที่ไม่ซ้ำใครหลังหลบการชนใน `attempt = 0..63` การเคลมซ้ำด้วย `github_id` เดิมให้ผลเหมือนเดิมเสมอ (อัปเดตเฉพาะ `github_login` กรณีเปลี่ยนชื่อ ไม่มีวันเปลี่ยนเลขหรือเปลี่ยนห้อง)
- **ให้ลองชมก่อนและชวนกด Star ทีเดียวโดยไม่ขอสิทธิ์เขียน**: ยึดหลักความเป็นส่วนตัวไม่ขอ write scope เด็ดขาด (ใช้ GitHub OAuth App แบบไร้สิทธิ์เขียนของเวิร์กชอป ไม่ขอสิทธิ์อย่าง `public_repo`) ผู้ใช้ที่ยังไม่ได้กด Star ก็ดูการ์ดพรีวิวในหน้าเกี่ยวกับและกดเข้าไปหมุนดูกล่องจำลอง 360° ได้เต็มที่ (ป้ายโลหะด้านหน้าฐานจะเป็นสีเทาไทเทเนียมด้านแบบเรียบ `NO. ????? · กด Star เพื่อรับหมายเลขเฉพาะตัว`) พอกดปุ่มพาไปกด Star บน GitHub แล้วสลับกลับมาหน้าแอป ระบบจะตรวจ `204` และรับเลขให้อัตโนมัติ (ถ้ายังไม่ล็อกอินก็เปิด Device Flow ไร้สิทธิ์เขียนในขั้นเดียว) พร้อมเล่นเอฟเฟกต์จุดประกายทองบนตราดาวที่ผนังและป้ายฐานทันที
- **แอสเซ็ตออฟไลน์ล้วนและทำงานเหมือนกันทั้ง Android และ HarmonyOS**: Three.js และโมเดลเฟอร์นิเจอร์ CC0 1.0 KayKit ที่คัดสรรจะคอมไพล์ออฟไลน์รวมเป็นไฟล์ HTML เดียวตอนบิลด์ (ขนาดเป้าหมายราว `1.2–1.8 MB` ไม่มีการยิง CDN ภายนอก) ทั้ง Android และ HarmonyOS ใช้ UI Flutter, `WhaleIslandServer` และโปรโตคอล `webview_flutter` ชุดเดียวกัน ไม่มี hack เฉพาะแพลตฟอร์ม
- **เข้ากันได้เต็มร้อยกับอีสเตอร์เอ้กและระบบเหรียญตราเดิม**: ขยาย `StargazerRecord` แบบรองรับข้อมูลเก่า คงอีสเตอร์เอ้กกล่องสมบัติทะเลลึกจากการแตะแถวผู้สร้าง 10 ครั้งติดในหน้า "ตั้งค่า › เกี่ยวกับ" และ `EasterEggBadgeId.wireId` ไว้ครบ (ดู [companion-social.md](companion-social.md) และ `app/lib/state/star_prompt.dart`)

---

## 1. ภาพรวมสถาปัตยกรรมทั้งระบบ

```text
┌─────────────────── แพ็กออฟไลน์ตอนบิลด์ (tooling/whale-island/) ──────────────────────┐
│  pack_kaykit.mjs (CC0 1.0 KayKit .gltf) + build.mjs (Three.js + src/*)                │
│         │                                                                             │
│         ├─► app/assets/whale_island/index.html          (~1.2–1.8 MB ออฟไลน์ไฟล์เดียว) │
│         └─► app/assets/licenses/kaykit-furniture-bits.txt (สัญญา CC0 1.0 ต้นฉบับ)     │
└───────────────────────────────────────┬───────────────────────────────────────────────┘
                                        │ แพ็กไปกับแอสเซ็ต APK / HAP
┌──────────────────── แอป Flutter (Android / HarmonyOS ใช้ Dart ชุดเดียว) ──────────────┐
│                                                                                       │
│  AboutPage                                                                            │
│   └─ StargazerPlaqueCard ── อ่านก่อน ──► WhaleIslandPreviewCache (WebP นิ่ง ไร้ WebGL)│
│        │ แตะ "เข้าสู่เกาะวาฬ 360°"                                                    │
│        ▼                                                                              │
│  WhaleIslandStageSheet                                                                │
│   ├─ WhaleIslandServer (127.0.0.1:<random-port>/<random-token>/index.html)            │
│   ├─ WebViewController                                                                │
│   │    ── runJavaScript: window.__WHALE_API__.applyConfig / setMood /                 │
│   │                      captureWebP / playStarUnlockFx / dispose                     │
│   │    ◄── JS Channel WhaleIslandBridge: ready / preview / event                      │
│   │        (whale_pet / letter_open / star_unlocked ──► สั่นตอบสนอง + บันทึก WebP)     │
│   └─ EasterEggController / StargazerVerifyController                                  │
│        └─ WhaleIslandClient ── HTTPS Bearer <zero-scope GitHub token> ──┐             │
└─────────────────────────────────────────────────────────────────────────┼─────────────┘
                                                                          ▼
┌───────────────────── Cloudflare services/share-worker (go.chimneys.ai) ───────────────┐
│  POST /api/island/claim   ──► GitHub API (/user + /user/starred/... == 204)           │
│                                └─► WhaleIslandRegistry (SQLite DO, ทรานแซกชันอะตอมมิก)│
│                                     • islands (serial_no AUTOINCREMENT, github_id     │
│                                       UNIQUE, dna_hash UNIQUE, dna_json, claimed_at)  │
│                                     • meta (dna_salt: 32-byte random hex)             │
│  GET  /api/island/stats   ──► สาธารณะอ่านอย่างเดียว { schemaVersion: 1, totalClaimed } │
└───────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. โปรโตคอล DNA เชิงขั้นตอน 9 มิติ (`WhaleIslandDNA v1`)

### 2.1 ตาราง enum ที่ต้องตรงกันทุกไบต์ทั้งสามฝั่ง

ชื่อ ลำดับการเขียน และชื่อคีย์ JSON ของ enum ทั้ง 9 ชุดต่อไปนี้ต้อง**ตรงกันทุกไบต์**ในโค้ดทั้งสามฝั่ง:
- เอนจินเรนเดอร์ 3 มิติ: `tooling/whale-island/src/dna.js`
- ฝั่งเซิร์ฟเวอร์ Cloudflare: `services/share-worker/src/whale-island-dna.ts`
- ไคลเอนต์ Flutter: `app/lib/whale_island/whale_island_dna.dart`

ปริภูมิรูปแบบทั้งหมด: `6 × 4 × 3 × 8 × 5 × 6 × 4 × 4 × 3 = 829,440` (8 มิติแรกกำหนดสถาปัตยกรรมห้อง การจัดวาง รูปลักษณ์น้องวาฬ ชุดสี และของสะสม รวม `276,480` รูปแบบนิ่ง ส่วนมิติที่ 9 `defaultMood` กำหนดช่วงแสงเริ่มต้นตอนเปิดประตูเข้ามาครั้งแรก `× 3`)

| # | คีย์ JSON | จำนวนค่า | รายการ enum ครบชุด (ต้องคงลำดับเป๊ะ) | หน้าที่ด้านภาพ/พื้นที่และข้อจำกัดกันทะลุ |
|---|---|---|---|---|
| 1 | `theme` | 6 | `cream_studio`, `midnight_galaxy`, `forest_letter`, `sunset_amber`, `deepsea_cabin`, `sakura_loft` | สไตล์สถาปัตยกรรมรวม: วัสดุผนัง ลายพื้นไม้ อุณหภูมิสีไม้ วิวไกลนอกหน้าต่าง และเฉดโลหะป้ายฐาน (ทองเหลืองขัดโบราณ / ไทเทเนียมออบซิเดียน / โรสโกลด์ / แพลตินัมแชมเปญ) |
| 2 | `layout` | 4 | `classic_studio`, `window_desk`, `cozy_loft`, `collector_gallery` | การจัดวางเฟอร์นิเจอร์จริง: ตารางพิกัดสล็อตที่ปรับมือแยก 4 ชุด เฟอร์นิเจอร์ KayKit และของแต่งทุกชิ้นผ่านการตรวจระยะห่าง bounding box ไม่ซ้อนกัน ไม่ทะลุผนัง และไม่ลอย |
| 3 | `windowStyle` | 3 | `arched_french`, `porthole_brass`, `bay_lattice` | ทรงหน้าต่างที่เจาะผนังจริง: หน้าต่างโค้งฝรั่งเศส หน้าต่างกลมทองเหลือง หน้าต่างยื่นระแนง พร้อมกรอบ ขอบหน้าต่าง และฉากวิวลึกด้านนอก |
| 4 | `whalePalette` | 8 | `deepy_royal`, `sakura_mochi`, `matcha_mint`, `taro_lavender`, `honey_butter`, `glacier_cyan`, `midnight_ink`, `peach_sunset` | เฉดสีน้องวาฬตุ๊กตาโมจิเนื้อแมตต์: คงท้องขาว แก้มแดง ตาหลับลายปัก และฟองนอนสีรุ้งที่พองยุบตามลมหายใจไว้เหมือนกันทุกสี (เทียบตรงกับ `app/assets/pets/deepy-whale/sleeping.png`) |
| 5 | `whaleAccessory` | 5 | `starry_cap`, `gold_crown`, `beret_artist`, `sprout_leaf`, `sleep_mask` | เครื่องประดับบนหัวน้องวาฬ: ยึดกับจุดอ้างอิงกระดูกหัวของวาฬ ขยับตามจังหวะหายใจและกระเด้ง ด้านหน้าไม่ทะลุเนื้อ |
| 6 | `accentPalette` | 6 | `terracotta_oat`, `emerald_brass`, `nordic_cobalt`, `dusty_rose`, `mustard_walnut`, `sage_linen` | จานสีผ้าและสีแต้ม: ย้อมเทกซ์เจอร์โซฟา เก้าอี้นวม พรม และหมอนอิงของ CC0 KayKit แบบไดนามิก พร้อมคุมสีผ้าห่ม โคมไฟ ซองแผ่นเสียง และถ้วยกาแฟให้เข้าชุด |
| 7 | `plantStyle` | 4 | `monstera`, `fiddle_cactus`, `olive_tree`, `bonsai_pine` | ไม้กระถางปั้นละเอียด (มอนสเตอร่า / กระบองเพชรใบซอ / ต้นมะกอก / บอนไซสน) วางลงสล็อตต้นไม้ของแต่ละเลย์เอาต์ ไม่ใช้ทรงกลมง่ายๆ มาแทน |
| 8 | `heroProp` | 4 | `vinyl_turntable`, `brass_telescope`, `ship_bottle`, `retro_arcade` | ของสะสมเด่นประจำมุมห้อง (เครื่องเล่นแผ่นเสียง / กล้องโทรทรรศน์ทองเหลือง / เรือในขวด / ตู้เกมเรโทร) วางในสล็อตโชว์ที่กันไว้เฉพาะของแต่ละเลย์เอาต์ |
| 9 | `defaultMood` | 3 | `night`, `sunset`, `morning` | ช่วงแสงเริ่มต้นตอนเข้าชมครั้งแรก (ดึก / ยามเย็น / ยามเช้า) ผู้ใช้สลับทั้งสามช่วงเวลาได้ทุกเมื่อภายในมุมมอง 360° |

### 2.2 สัญญาเพย์โหลด DNA มาตรฐานและการตอบกลับการเคลม

ฟิลด์เวอร์ชันโปรโตคอลตรึงค่าเป็น `schemaVersion: 1` ทั้ง API เคลมและการบันทึกฝั่งไคลเอนต์ใช้ชื่อฟิลด์ระดับบนสุดชุดเดียวกันนี้ (ห้ามเปลี่ยนชื่อหรือเพิ่มลดคีย์บังคับเอง):

```json
{
  "schemaVersion": 1,
  "serialNo": 42,
  "githubId": 123456,
  "handle": "octocat",
  "dnaHash": "9f86d081884c7d659a2feaa0c55ad015",
  "dna": {
    "schemaVersion": 1,
    "theme": "cream_studio",
    "layout": "classic_studio",
    "windowStyle": "arched_french",
    "whalePalette": "deepy_royal",
    "whaleAccessory": "starry_cap",
    "accentPalette": "terracotta_oat",
    "plantStyle": "monstera",
    "heroProp": "vinyl_turntable",
    "defaultMood": "night"
  },
  "claimedAt": "2026-12-07T10:00:00.000Z",
  "totalClaimed": 42
}
```

### 2.3 ขอบเขตระหว่าง DNA พรีวิวในเครื่องกับ DNA ต้นแหล่งจากเซิร์ฟเวอร์

- **ยังไม่เคลม / พรีวิวออฟไลน์**: `app/lib/whale_island/whale_island_dna.dart` ทำการคำนวณแบบกำหนดผลได้ด้วย Dart ล้วน (แมปเมล็ด FNV / SHA-256 เข้ากับ enum ทั้ง 9 ชุดด้านบน) ให้แสดงพรีวิวห้องที่คงที่สม่ำเสมอได้แม้ยังไม่กด Star หรือออฟไลน์อยู่ แต่ละคนเห็นเฉพาะห้องของตัวเอง ในมุมมอง 360° ไม่มีทางเข้าสำหรับแวะส่องห้องคนอื่น
- **เคลมแล้วล็อกค่าต้นแหล่ง**: พอผู้ใช้ผ่านการตรวจ GitHub `204` และรับเลขผ่าน `POST /api/island/claim` ให้ยึด `serialNo`, `dna` และ `dnaHash` จากเซิร์ฟเวอร์เป็นต้นแหล่งเดียวแล้วเขียนลง `StargazerRecord` ในเครื่อง หลังจากนั้นต่อให้ลงแอปใหม่หรือเปลี่ยนเครื่อง แค่เคลมซ้ำด้วย `githubId` เดิมก็จะได้เลขลำดับเดิมและห้องเดิมกลับมา

---

## 3. โปรโตคอลออกเลขลำดับและตรวจซ้ำ DNA บน Cloudflare `WhaleIslandRegistry`

### 3.1 บริการที่รองรับและการไมเกรต Wrangler

ต่อเข้ากับ `services/share-worker` ที่มีอยู่เลย (โดเมน `go.chimneys.ai`) ไม่สร้างโดเมนหรือเซิร์ฟเวอร์แบ็กเอนด์แยก:

- เพิ่ม Durable Object binding ใน `services/share-worker/wrangler.jsonc`:
  - `binding`: `WHALE_ISLAND_REGISTRY`
  - `class_name`: `WhaleIslandRegistry`
- เพิ่มไมเกรชันคลาส SQLite `v3` ต่อท้ายอาเรย์ `migrations` (คง `v1` `BetaGuard` และ `v2` `StatsSalt` ไว้ครบ ไม่กระทบสถานะโปรดักชัน):
  ```jsonc
  { "tag": "v3", "new_sqlite_classes": ["WhaleIslandRegistry"] }
  ```
- เพิ่ม optional binding `WHALE_ISLAND_REGISTRY?: DurableObjectNamespace` ใน `services/share-worker/src/env.ts` และ export `WhaleIslandRegistry` พร้อมกระจายเส้นทาง `/api/island/*` ใน `src/index.ts`

### 3.2 โครงสร้าง SQLite (ทรานแซกชันเข้มข้นบน DO กลางตัวเดียว)

รวมการออกเลขและการตรวจซ้ำ DNA ทั้งหมดไว้ที่ DO อินสแตนซ์กลางตัวเดียว (เช่น `idFromName('global')`) อาศัยทรานแซกชันแบบเรียงลำดับในเธรดเดียวของ Cloudflare SQLite DO เพื่อรับประกันโดยธรรมชาติว่า `serial_no` เพิ่มทีละหนึ่งไม่ขาดช่วงและไม่มี race condition ส่วน `dna_hash` ก็ไม่ชนกันทั่วโลก:

```sql
CREATE TABLE IF NOT EXISTS meta (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS islands (
  serial_no    INTEGER PRIMARY KEY AUTOINCREMENT,
  github_id    INTEGER UNIQUE NOT NULL,
  github_login TEXT NOT NULL,
  dna_hash     TEXT UNIQUE NOT NULL,
  dna_json     TEXT NOT NULL,
  claimed_at   TEXT NOT NULL
);
```

- **การตั้งค่า salt ฝั่งเซิร์ฟเวอร์**: ตอนเข้าถึงครั้งแรกถ้าตาราง `meta` ยังไม่มี `dna_salt` จะสร้างเลขฐานสิบหกสุ่มขนาด 32 ไบต์ด้วย `crypto.getRandomValues(new Uint8Array(32))` แล้วบันทึกลง `meta` ทันที ค่า salt นี้ไม่มีวันส่งออกให้ไคลเอนต์ เพื่อกันคนเดาหรือไล่คำนวณรูปแบบห้องของคนอื่นแบบออฟไลน์
- **การแตก DNA แบบกำหนดผลได้ (`deriveWhaleIslandDna`)**:
  - `services/share-worker/src/whale-island-dna.ts` ส่งออกฟังก์ชันบริสุทธิ์ `deriveWhaleIslandDna(githubId: number, saltHex: string, attempt = 0)` ใช้ Web Crypto `HMAC-SHA256` แปลง `(githubId, saltHex, attempt)` เป็นดัชนี 9 มิติ และใช้ `computeWhaleIslandDnaHash` (`SHA-256`) คำนวณ `dnaHash` ที่คงที่จากฟิลด์ DNA มาตรฐาน
  - ตอนผู้ใช้ใหม่มาเคลมจะไล่คำนวณตั้งแต่ `attempt = 0..63` แล้วเช็กว่า `islands.dna_hash` ถูกจองไปหรือยัง พอเจอชุดแรกที่ไม่ชนก็ `INSERT` แบบอะตอมมิกในทรานแซกชันเดียวกันเพื่อรับ `serial_no` (ถ้าชนหมดทั้ง 64 รอบให้ rollback เพื่อไม่ให้เลขกระโดด แล้วตอบ `503 dna_exhausted`)

### 3.3 สัญญา HTTP API

#### `POST /api/island/claim` (เคลม / เรียกดูเกาะวาฬเฉพาะตัว)

1. **ดึงข้อมูลยืนยันตัวตน**: อ่านเฮดเดอร์ `Authorization: Bearer <token>` ถ้าไม่มี เป็นสตริงว่าง หรือรูปแบบผิด ให้ตอบ `401 { "error": "unauthorized" }` ทันที
   - **กฎเหล็กด้านความปลอดภัย**: ห้ามบันทึก แสดงกลับ หรือเก็บ GitHub Token ของผู้ใช้ลงใน `console.log` / `console.error`, บอดี้ข้อผิดพลาด หรือ SQLite เด็ดขาด
2. **ตรวจสดกับต้นทาง GitHub** (รองรับการฉีด fetcher แทนการต่อเน็ตในเทสต์):
   - `GET https://api.github.com/user` → ดึงตัวเลข `id` ที่ไม่เปลี่ยนแปลง (`githubId`) และ `login` ปัจจุบัน (`handle`)
   - `GET https://api.github.com/user/starred/ccch1mneyyy/dsh-go` → ยืนยันสถานะการกด Star จริง:

| ค่าที่ GitHub ต้นทางคืนมา | รหัส HTTP ของ Worker | JSON ตอบกลับ | ความหมาย |
|---|---|---|---|
| ไม่มี/รูปแบบ `Bearer` ผิด หรือ GitHub คืน `401` | `401` | `{ "error": "unauthorized" }` | Token ใช้ไม่ได้หรือหมดอายุ ไคลเอนต์แจ้งให้ล็อกอินใหม่ |
| `/user/starred/...` คืน `404` | `403` | `{ "error": "not_starred" }` | บัญชียังไม่ได้กด Star ให้ `ccch1mneyyy/dsh-go` |
| รหัสอื่นที่ไม่ใช่ `204`, เน็ตขัดข้อง หรือการตอบกลับผิดรูป | `502` | `{ "error": "github_upstream_error" }` | GitHub ต้นทางใช้งานไม่ได้ชั่วคราว ให้ลองใหม่ภายหลัง |
| ไม่มี DO binding หรือหลบชนครบ 64 รอบแล้วยังไม่ว่าง | `503` | `{ "error": "registry_unavailable" \| "dna_exhausted" }` | เซิร์ฟเวอร์ไม่ได้ตั้งค่ารีจิสทรีหรือพยายามครบโควตาแล้ว (ไม่ทำเลขกระโดด) |
| `/user/starred/...` คืน `204` | `200` | JSON ครบชุดตาม §2.2 | ผ่านการยืนยัน คืนเลขลำดับต้นแหล่งและ DNA |

3. **การเขียนแบบอะตอมมิกและกันซ้ำใน DO**:
   - ถ้า `github_id` มีอยู่ใน `islands` แล้ว: เมื่อ `github_login` เปลี่ยนไปจะรันเฉพาะ `UPDATE islands SET github_login = ? WHERE github_id = ?` แล้วคืน `serialNo`, `dna`, `dnaHash`, `claimedAt` เดิมพร้อม `totalClaimed` ปัจจุบัน
   - ถ้ายังไม่มี `github_id`: ทำการหลบชน `attempt = 0..63` แล้ว `INSERT` จากนั้นคืน `200` JSON

#### `GET /api/island/stats` (สถิติสาธารณะอ่านอย่างเดียว)

- ไม่ต้องยืนยันตัวตน ไม่มี PII คืนค่าดังนี้:
  ```json
  { "schemaVersion": 1, "totalClaimed": 42 }
  ```

---

## 4. เอนจินกล่องจำลอง 3 มิติ ป้ายโลหะสองสถานะ และการเรนเดอร์ปรับตัวบนมือถือ

### 4.1 การบิลด์ไฟล์เดี่ยวออฟไลน์และรายละเอียดงานประดิษฐ์

`tooling/whale-island/` ใช้ `pack_kaykit.mjs` + `build.mjs` คอมไพล์ Three.js, คอมโพเนนต์ postprocessing จาก `three/addons` และเฟอร์นิเจอร์ `.gltf` ของ CC0 1.0 KayKit ที่คัดสรรไว้แบบออฟไลน์ลงไฟล์เดียว `app/assets/whale_island/index.html` (คุมขนาดราว `1.2–1.8 MB` ไม่มีการเรียกเน็ตภายนอกตอนรัน)

ตัวห้องคงรายละเอียดงานประดิษฐ์และคุณค่าทางอารมณ์ต่อไปนี้ไว้ครบ:
- **สถาปัตยกรรมและแสงเงา**: ฐานไม้พิพิธภัณฑ์ลบมุมสองชั้น, ผนังภายนอกแบบผ่าโชว์ 360° (โคมไฟติดผนังแสงอุ่น ป้ายเลขห้องไดนามิก กระถางดอกไม้), ทรงหน้าต่างเจาะผนังจริง 3 แบบ, พารามิเตอร์แสงและ postprocessing ครบ 3 ช่วงเวลา (เช้า / เย็น / ดึก โดยคุม `UnrealBloomPass` อย่างพอดีไม่ให้ตอนเช้าฟุ้งขาว)
- **สิ่งของความทรงจำเฉพาะบุคคล**:
  - ปฏิทินพลิกไม้แสดง `daysTogether` จริง (≥ 1 วัน) และวันที่ปัจจุบันแบบไดนามิก
  - ผนังเชือกป่านแขวนโพลารอยด์สลัก `@handle` และเลขลำดับ `NO. xxxxx` ของผู้ใช้
  - จดหมายต้อนรับประทับครั่งแดงบนโต๊ะกลางกดเปิดอ่านได้ เนื้อความในจดหมายผสาน `@handle`, เกาะวาฬหมายเลข `N` หนึ่งเดียวในโลก, จำนวนวันที่อยู่ด้วยกัน, ชื่อธีมห้อง และชื่อสีขน/เครื่องประดับของน้องวาฬแบบไดนามิก
  - เทอร์มินัล DSH-Go สองจอแบบลดแสงสะท้อน (จอรองเป็นหน้าจอแชต Deepy) และคำพูดอบอุ่นเวลาแตะน้องวาฬจะเปลี่ยนตามช่วงเวลาท้องถิ่น (ดึก / เช้า / บ่าย / เย็น)
  - กล่องโชว์ตราดาว GitHub Star เคลือบทอง 3 มิติพร้อมสปอตไลต์เฉพาะ, ลาเต้หัวใจมีควันกรุ่นกับคุกกี้, ขวดโหลหิ่งห้อย และพลูด่างห้อยระย้า
- **การลูบน้องวาฬแบบคอมโบ**: แตะหนึ่งครั้งน้องวาฬจะกระเด้งนุ่มๆ แก้มแดงขึ้น มีหัวใจสีชมพูทองลอยพร้อมประโยคอบอุ่น ถ้าลูบติดกัน 3 ครั้งจะปล่อยฝนหัวใจละอองดาว ฟองนอนแตกกระจายเป็นประกายดาวพร้อมบทพูดพิเศษ และส่ง `{ type: 'event', name: 'whale_pet', combo }` กลับไปยังโฮสต์ผ่าน `WhaleIslandBridge`

### 4.2 ป้ายโลหะสองสถานะระดับของสะสม

| สถานะ | วัสดุและงานฝีมือของป้ายโลหะหน้าฐาน | ข้อความสลักและเอฟเฟกต์ |
|---|---|---|
| **ยังไม่กด Star แบบเรียบ (`starLit: false`)** | แผ่นเทาไทเทเนียมด้านเรียบ คงกรอบลบมุมเอียงและหมุดจิ๋ว 4 ตัว ตัวห้องยังหมุนดูได้ครบทุกรายละเอียด | `NO. ????? · กด Star เพื่อรับหมายเลขเฉพาะตัว` |
| **กด Star แล้วแบบเคลือบทอง (`starLit: true`)** | เปลี่ยนผิวโลหะมีค่าตาม `theme` (ทองเหลืองขัดโบราณ / โรสโกลด์ / ไทเทเนียมออบซิเดียน / แพลตินัมแชมเปญ) พร้อมกรอบลบมุมเอียง หมุดจิ๋ว 4 ตัว ตราดาวห้าแฉก 3 มิติ และแสงขัดลายเฉียง | `NO. 00042 · เกาะวาฬหมายเลข 42` + `@handle · ★ VERIFIED STARGAZER · N DAYS` เมื่อเรียก `playStarUnlockFx()` จะเล่นแอนิเมชันจุดไฟตราดาวบนผนัง แสงนุ่มกวาดผ่านป้าย ละอองดาวทองอุ่นลอยขึ้น และน้องวาฬกระโดดดีใจ |

### 4.3 การปรับประสิทธิภาพบนมือถือและการคืนหน่วยความจำ

ปรับอัตโนมัติระหว่าง WebView มือถือกับเบราว์เซอร์เดสก์ท็อปผ่าน `quality: 'auto' | 'high' | 'balanced'`:
- **อัตราส่วนพิกเซลและเงา**: บนมือถือจำกัดเพดาน `pixelRatio = Math.min(window.devicePixelRatio || 1, 1.5)` และ shadow map ขนาด `1024` (เดสก์ท็อป `2048`)
- **ไปป์ไลน์การเรนเดอร์**: ใช้ความโปร่งใสกายภาพแบบรอบเดียว (ห้ามใช้ `transmission` ที่กินแรงสูง) บนมือถือสลับใช้เรนเดอร์รอบเดียวแบบเบาหรือ 2x MSAA ตามความเหมาะสม ส่วนเดสก์ท็อปใช้ WebGL2 `EffectComposer` แบบ 4x MSAA
- **ลดเฟรมเรตแบบไดนามิก**: ตอนภาพนิ่งไม่มีการลากจะลดลงเหลือ `30fps` เพื่อลดความร้อน พอลากนิ้วหรือเล่นเอฟเฟกต์ปลดล็อกจะดีดกลับเป็น `60fps` ทันที
- **คืน VRAM หมดจด**: ตอนเรียก `applyConfig()` เปลี่ยนห้องใหม่และตอนเรียก `dispose()` เมื่อปิดหน้า ระบบจะไล่ปลด `BufferGeometry`, `Material`, `Texture`, `RenderTarget` และ WebGL context ทั้งหมดแบบเวียนเกิด ป้องกัน VRAM บวมจากการเปิดปิดซ้ำๆ

### 4.4 โปรโตคอลบริดจ์กลาง JS ↔ Flutter

- **โฮสต์เรียกฝั่งเรนเดอร์ (`window.__WHALE_API__`)**:
  - `ready`: `boolean`
  - `applyConfig({ serialNo, handle, daysTogether, starLit, dna, mood, quality? })`
  - `setMood(mood)` / `setCamera(preset)` / `setHudVisible(bool)` / `randomizePreview()` / `playStarUnlockFx()` / `captureWebP(w, h, cam?)` / `renderAt(t, dt)` / `dispose()`
  - HUD ที่ติดมากับหน้าเว็บ (แถบเลขลำดับด้านบน + แถบปุ่มด้านล่าง) ซ่อนไว้เป็นค่าเริ่มต้น จะเปิดโดย `boot.js` เฉพาะตอนเปิด `index.html` เดี่ยวๆ ในเบราว์เซอร์ ส่วนแอปโหลดด้วย `?embed=1` แล้ววาดแถบหัวเรื่องกับตัวเลือกแบ่งช่วงด้านล่างเอง เพื่อไม่ให้ HUD ของหน้าเว็บโผล่แวบไปทับแถบสถานะมือถือ
  - พารามิเตอร์ที่สามของ `captureWebP` กำหนดมุมกล้อง (แอปส่ง `overview`): ภาพพรีวิวที่แคชไว้จึงถ่ายเห็นด้านในห้องเสมอ ไม่ไปค้างอยู่ที่ผนังด้านนอกที่ผู้ใช้บังเอิญหมุนไป
  - เมื่อส่งพารามิเตอร์ที่สามเป็น `'cutout'` จะถ่ายภาพห้องพื้นใสสำหรับการ์ดเกาะวาฬ: เรนเดอร์เฟรมแยกตามขนาดพิกเซลเป้าหมาย (ไม่ครอปจากแคนวาสหน้าจอ) จัดกรอบมุมกว้างให้เห็นทั้งห้องพร้อมฐาน ถอดแสงฟุ้งนอกห้องกับแสงรอบฐานออกแต่คงเงาสัมผัสไว้ แล้วไล่ขอบฟุ้งทั้งสี่ด้าน 6% เพื่อไม่ให้เงาทิ้งขอบแข็งบนกระดาษ การเปลี่ยนขนาด เรนเดอร์ และคืนค่าทั้งหมดทำจบในงานเดียว หน้าจอจึงไม่เห็นเฟรมระหว่างทาง
- **ฝั่งเรนเดอร์แจ้งโฮสต์ (`window.WhaleIslandBridge?.postMessage(json)`)**:
  - `{ type: 'ready' }`: เวที WebGL พร้อมแล้ว รับ `applyConfig` ครั้งแรกได้
  - `{ type: 'preview', dataUrl | base64, mimeType, width, height }`: ภาพพรีวิวนิ่งที่ได้จาก `captureWebP`
  - `{ type: 'event', name: 'whale_pet' | 'letter_open' | 'star_unlocked', combo? }`: อีเวนต์โต้ตอบให้ฝั่ง Flutter สั่นตอบสนองและซิงก์สถานะ

---

## 5. แคช WebP นิ่งฝั่ง Flutter วงจรชีวิต WebView แบบโหลดเมื่อใช้ และความสม่ำเสมอสองแพลตฟอร์ม

### 5.1 แคช WebP นิ่ง (หน้าเกี่ยวกับไม่มี WebGL รันค้าง)

- `app/lib/whale_island/whale_island_preview_cache.dart` เก็บภาพพรีวิว WebP/PNG นิ่งลงไดเรกทอรีแคชของแอปโดยผูกคีย์ผสม `(dnaHash, serialNo, starLit)`
- กติกาการแสดงผลของ `StargazerPlaqueCard` ด้านบนหน้า `AboutPage`:
  1. ถ้าพบภาพแคชในเครื่องที่ตรงสถานะปัจจุบัน → ตัวแถวทางเข้าจะไม่วางรูป แต่ใช้หน้าตาเหมือนแถวตั้งค่าทั่วไปคือ "ไอคอนวงกลมสี + หัวเรื่อง + สถานะ 1 บรรทัด + ลูกศร" (ถ้าได้เลขแล้วบรรทัดสถานะจะขึ้นว่า `เกาะวาฬหมายเลข 42 · เข้าสู่กล่องจำลอง 360°`) ส่วนภาพ WebP 3 มิติที่แคชไว้เอาไปแสดงบนการ์ดพรีวิวในหน้าต่างชวนกด Star เท่านั้น
  2. ถ้าผู้ใช้ยังไม่เคยเปิดชม 3 มิติ (ไม่พบแคช) → เรนเดอร์การ์ดสะสมจิ๋วด้วย Flutter ล้วนพร้อมข้อความอ่อนโยนและปุ่มเข้าสู่เกาะวาฬ 360°
  3. ตราบใดที่อยู่เฉยๆ ในหน้าเกี่ยวกับ **ห้ามสร้าง WebView เด็ดขาด และกิน GPU/WebGL ค้างเป็นศูนย์**

### 5.2 วงจรชีวิต WebView และเซิร์ฟเวอร์ loopback แบบโหลดเมื่อใช้

`app/lib/whale_island/whale_island_server.dart` ใช้แนวทางความปลอดภัยที่พิสูจน์แล้วจาก `app/lib/companion/companion_server.dart`: ผูกพอร์ตสุ่มบน `127.0.0.1` + สร้าง path token สุ่ม 24 ไบต์ด้วย `Random.secure()` ทุกครั้งที่สตาร์ท รับเฉพาะ `GET`/`HEAD` แนบ `X-Content-Type-Options: nosniff` กับ `Cache-Control: no-store` ส่วน WebView ปฏิเสธการนำทางออกนอกที่อยู่ loopback นี้และปฏิเสธคำขอสิทธิ์อุปกรณ์ทุกชนิด

วงจรชีวิตครบวงจร:

| ขั้นตอน | ตัวกระตุ้น | การทำงาน | ทางออกเมื่อล้มเหลว/ผิดปกติ |
|---|---|---|---|
| **1. เปิดชม** | ผู้ใช้แตะ `StargazerPlaqueCard` | สตาร์ท `WhaleIslandServer` → mount `WebViewController` ใน `WhaleIslandStageSheet` โหลด `http://127.0.0.1:<port>/<token>/index.html` | ถ้าเปิด loopback หรือโหลดแอสเซ็ตไม่ได้ ให้แสดงหน้าข้อผิดพลาดที่กดปิดได้ชัดเจน ไม่ค้างจอขาว |
| **2. แฮนด์เชกส่งค่า** | ได้รับ `WhaleIslandBridge` `type: 'ready'` | เรียก `window.__WHALE_API__.applyConfig(...)` ส่ง `serialNo`, `handle`, `daysTogether`, `starLit`, `dna`, `mood` | ถ้ายังไม่เคลมให้ส่ง `dna` พรีวิวในเครื่องแบบกำหนดผลได้พร้อม `starLit: false` |
| **3. จับเฟรมแรกเข้าแคช** | เฟรมแรกพร้อม | เรียก `captureWebP(640, 460, 'overview')` แบบอะซิงโครนัสบันทึกลง `WhaleIslandPreviewCache` | ถ้าจับเฟรมพลาดแค่จดล็อกแล้วถอยไปใช้การ์ด Flutter ล้วน ไม่ขัดจังหวะการเล่น 3 มิติ |
| **4. เชื่อมระบบสั่น** | ได้รับ `WhaleIslandBridge` `type: 'event'` | `whale_pet` → `lightImpact`, `letter_open` → `selectionClick`, `star_unlocked` → จังหวะสั่นฉลองรับหมายเลขนุ่มๆ | ยึดตามสวิตช์ระบบสั่นและแอนิเมชันของระบบ |
| **5. ปิดและทำลาย** | ปิด Sheet / `dispose()` | รัน `window.__WHALE_API__.dispose()` ล้าง VRAM ก่อน → ถอด WebView → `await server.close()` คืนพอร์ต | ปิดแบบ idempotent เรียกซ้ำได้ปลอดภัยไม่มีรั่วไหล |

### 5.3 วงจรชวนกด Star ทีเดียวแล้วตรวจรับเลขอัตโนมัติ

1. **หลักการไม่ขอสิทธิ์เขียน**: ใช้ GitHub Device Flow แบบไร้ scope ของเวิร์กชอปต่อเลย (`WORKSHOP_GITHUB_CLIENT_ID`) ห้ามขอสิทธิ์เขียนคลังโค้ดอย่าง `public_repo` เด็ดขาด
2. **ปุ่มนำทางหลัก**: ทั้งใน `StargazerPlaqueCard` หน้าเกี่ยวกับและในหน้าต่างเกาะวาฬ 360° สำหรับผู้ใช้ที่ยังไม่กด Star จะแสดงปุ่มหลักแบบสุขุมชวนกด Star เพื่อรับเกาะวาฬเฉพาะตัว โดยเปิด `https://github.com/ccch1mneyyy/dsh-go` ตรงๆ ผ่าน `starLinkOpenerProvider`
3. **กลับมาเบื้องหน้าแล้วปิดวงจรอัตโนมัติ**:
   - **ล็อกอินบัญชี GitHub เวิร์กชอปไว้แล้ว**: ฟัง `AppLifecycleState.resumed` เพื่อตรวจ `204` เงียบๆ และเรียก `WhaleIslandClient.claim()` รับเลขลำดับกับ DNA เฉพาะตัวทันที ถ้าตอนนั้นเปิดกล่องจำลอง 360° ค้างอยู่จะสั่ง `applyConfig(...)` + `playStarUnlockFx()` จุดตราดาวและป้ายฐานให้เห็นสดๆ
   - **ยังไม่ล็อกอิน GitHub**: พาทำ Device Flow ไร้สิทธิ์เขียนในขั้นตอนเดียว (แตะทีเดียวคัดลอกรหัสสั้นแล้วเปิดหน้ายืนยันของ GitHub) พอให้สิทธิ์เสร็จก็วิ่งตรวจ `204` และ `claim()` ออกเลขต่อให้เลย
4. **การจัดการข้อผิดพลาดที่กู้คืนได้**:
   - `WhaleIslandClient` (`app/lib/whale_island/whale_island_client.dart`) แปลงข้อผิดพลาดจาก API เป็น enum ชัดเจนคือ `unauthorized`, `notStarred`, `networkError` ไม่กลืนข้อผิดพลาดเงียบๆ และไม่วนลูปลองใหม่ไม่รู้จบ
   - ถ้าตรวจ GitHub `204` ผ่านแล้วแต่ `go.chimneys.ai` ติดต่อไม่ได้ชั่วคราว ฝั่งเครื่องจะเก็บสถานะยืนยัน Star ไว้ชัดเจน (ไม่ทำหลักฐานการกด Star หาย) พร้อมแสดงปุ่มให้ผู้ใช้กด "ซิงก์หมายเลขเกาะวาฬ" เองได้ภายหลัง

### 5.4 ความสม่ำเสมอระหว่าง Android และ HarmonyOS (OHOS)

- **ฟรอนต์เอนด์มาก่อน โค้ดชุดเดียว**: ยึดกติกา HarmonyOS ใน `AGENTS.md` อย่างเคร่งครัด ทั้ง `StargazerPlaqueCard`, `WhaleIslandStageSheet`, `WhaleIslandPreviewCache`, `WhaleIslandServer` (`dart:io` `HttpServer`) และ `webview_flutter` ล้วนเขียนด้วย Dart/Flutter ข้ามแพลตฟอร์ม **ไม่ใช้** แชนเนลเนทีฟเฉพาะ Android และ**ไม่เอา**ทางเข้าเกาะวาฬไปซ่อนไว้ใต้ `androidSystemFeaturesProvider`
- **แอสเซ็ตติดแพ็กเหมือนกัน**: `app/pubspec.yaml` ประกาศ `assets/whale_island/` และ `assets/licenses/kaykit-furniture-bits.txt` ที่เดียว ทั้ง Android APK และ HarmonyOS HAP จึงพก `index.html` ออฟไลน์และไฟล์สัญญาอนุญาตชุดเดียวกันใน `flutter_assets` โดยไม่แตะหรือเปลี่ยนไบต์รันไทม์ของ Android
- **ขอบเขตการทดสอบบนเครื่องจริง**: สกรีนช็อต 2x ด้วย Headless Chrome บนเดสก์ท็อปและยูนิตเทสต์ Flutter ใช้ตรวจการทะลุของเรขาคณิต สัญญา DNA และสเตตแมชชีนได้ แต่เฟรมเรต WebGL2 จริง การคุมความร้อน เวลาหน่วงของ `captureWebP` และความเข้ากันได้ของ WebView ระบบ HarmonyOS ต้องทดสอบบนเครื่องจริงทั้ง Android และ HarmonyOS ก่อนจึงสรุปผลได้

---

### 5.5 การ์ดเกาะวาฬ (ภาพสำหรับแชร์)

`app/lib/ui/whale_island/whale_island_poster.dart`: การ์ดกระดาษสัดส่วน 3:4 แคนวาสคงที่ 360×480 ส่งออกที่ 3 เท่าเป็น PNG ขนาด 1080×1440

- **เลย์เอาต์**: กรอบเส้นคู่ + ดาวสี่มุม หัวกระดาษระบุหมายเลขเกาะวาฬ หางวาฬ และชื่อห้องภาษาอังกฤษ (สลับภาษาจีน/อังกฤษเมื่อใช้อินเทอร์เฟซอังกฤษ) ชื่อห้องฟอนต์มีเชิงเป็นหัวเรื่อง บนเส้นขอบฟ้าวาดช่วงเวลาที่ถ่าย (อาทิตย์ครึ่งดวงยามเย็น ดวงอาทิตย์เต็มดวงยามเช้า จันทร์เสี้ยวยามดึก) วางห้องพื้นใสลงบนกระดาษ มุมขวาล่างเป็นดวงตราแสตมป์ใส่ QR Code ของคลังโค้ด (`https://github.com/ccch1mneyyy/dsh-go` ระดับ M โมดูลราว 1.5pt ส่งออกแล้วราว 4.5px) มุมซ้ายล่างเป็นประโยคสั้นประจำห้อง และท้ายกระดาษลง `@handle | วันที่ | อยู่ด้วยกัน N วัน`
- **ชุดสี**: กระดาษ 6 สีตรงตาม 6 ธีมห้อง ค่าเริ่มต้นใช้สีห้องตัวเองแต่เปลี่ยนในป๊อปอัปได้ บนกระดาษสีเข้มตัวแสตมป์ยังคงเป็นกระดาษสีอ่อน เพื่อให้ QR Code พิมพ์สีเข้มบนพื้นอ่อนเสมอ
- **ฟอนต์**: หัวเรื่อง ประโยคสั้น และบรรทัดลงชื่อใช้ซับเซ็ต Noto Serif SC ส่วนชื่อและประโยคภาษาอังกฤษใช้ซับเซ็ตตัวเอียง Cormorant Garamond (รวมราว 145 KB สร้างด้วย `app/tool/make_whale_island_fonts.py` ถ้าแก้ข้อความบนการ์ดต้องรันใหม่) ตัวอักษรนอกซับเซ็ตให้ฟอนต์มีเชิงของระบบช่วยเติม
- **ภาพสำรอง**: ถ้าจับภาพพื้นใสแบบเรียลไทม์ไม่สำเร็จ ให้ใช้ `app/assets/whale_island/cutouts/<theme>.webp` (ธีมละ 1 รูป ขนาด 720×590)

---

## 6. รายการไฟล์ที่เชื่อมโยงและคำสั่งตรวจสอบ

### 6.1 รายการไฟล์แยกตามโมดูล

| ส่วนงาน | เส้นทาง | หน้าที่ |
|---|---|---|
| **เอนจินกล่องจำลอง 3 มิติ (`room-engine`)** | `tooling/whale-island/` (`package.json`, `pack_kaykit.mjs`, `build.mjs`, `verify_render.mjs`, `src/{dna,materials,architecture,whale_and_props,layouts,main,boot}.js`) | ซอร์สโค้ดฉาก 3 มิติเชิงขั้นตอน 9 มิติ สคริปต์แพ็กโมเดล CC0 KayKit การบิลด์ไฟล์เดี่ยวออฟไลน์ และสคริปต์ถ่ายภาพตรวจแบบชุดด้วย Headless Chrome 2x |
| | `app/assets/whale_island/index.html` | ไฟล์เดี่ยวออฟไลน์ระดับโปรดักชันของกล่องจำลอง 3 มิติ (ฝัง Three.js + Postprocessing + เฟอร์นิเจอร์ KayKit) |
| | `app/assets/licenses/kaykit-furniture-bits.txt` | ข้อความ `LICENSE.txt` ต้นฉบับเต็มของ `KayKit: Furniture Bits (1.0)` |
| **แบ็กเอนด์ออกเลขลำดับ (`worker-registry`)** | `services/share-worker/src/whale-island-dna.ts` | enum 9 มิติที่ตรงกันและฟังก์ชันแตก DNA แบบกำหนดผลได้ `deriveWhaleIslandDna(githubId, saltHex, attempt)` / คำนวณ `dnaHash` |
| | `services/share-worker/src/whale-island.ts` | `WhaleIslandRegistry` SQLite DO, `POST /api/island/claim` และ `GET /api/island/stats` |
| | `services/share-worker/src/{index,env}.ts`, `services/share-worker/wrangler.jsonc` (ใช้ `GITHUB_REPO` เดิมจาก `routes.ts`) | ผูก `WHALE_ISLAND_REGISTRY`, ไมเกรชัน SQLite `v3` และการเชื่อมเส้นทาง |
| | `services/share-worker/test/whale-island.test.ts` | ยูนิตเทสต์การออกเลขลำดับ การเปลี่ยนชื่อแบบ idempotent การหลบชน DNA รหัส 401/403/502 และ stats |
| **การเชื่อมฝั่ง Flutter และ UI (`app-ui`)** | `app/lib/whale_island/whale_island_dna.dart` | โมเดล `WhaleIslandDna` Dart ล้วน, enum 9 ชุดที่ตรงกัน, พรีวิวในเครื่องแบบกำหนดผลได้ และป้ายคุณลักษณะสองภาษา |
| | `app/lib/whale_island/whale_island_client.dart` | ไคลเอนต์ HTTP แบบมีชนิดข้อมูลสำหรับ `POST /api/island/claim` และการแมปรหัสข้อผิดพลาด |
| | `app/lib/whale_island/whale_island_server.dart` | เซิร์ฟเวอร์ไฟล์สแตติก loopback บน `127.0.0.1` พอร์ตสุ่ม + โทเคนใช้ครั้งเดียว |
| | `app/lib/whale_island/whale_island_preview_cache.dart` | แคชภาพ WebP/PNG นิ่งในเครื่องผูกคีย์ตาม `(dnaHash, serialNo, starLit)` |
| | `app/lib/whale_island/whale_island_stage_sheet.dart` | หน้าต่างกล่องจำลอง 360° แบบโต้ตอบ บริดจ์ JS การสั่นตอบสนอง และการล้าง VRAM |
| | `app/lib/state/easter_egg_state.dart` | ขยาย `StargazerRecord` แบบรองรับข้อมูลเก่า (`serialNo`, `githubId`, `islandDna`, `dnaHash`) และเชื่อมการตรวจ `204` เข้ากับการเคลมเลข |
| | `app/lib/ui/settings/stargazer_plaque.dart`, `app/lib/ui/settings/about_page.dart` | การ์ดกล่องจำลองเกาะวาฬในหน้าเกี่ยวกับ วงจรชวนกด Star ทีเดียว และคงอีสเตอร์เอ้กแตะ 10 ครั้ง |
| | `app/pubspec.yaml`, `app/lib/l10n/parts/hub_{zh,en}.arb` | ลงทะเบียนแอสเซ็ตและข้อความสองภาษา (ต้องรัน `l10n_merge.py` เพื่อสร้างไฟล์ผลลัพธ์) |
| | `app/test/whale_island/` | เทสต์สัญญา DNA รหัสข้อผิดพลาดไคลเอนต์ เซิร์ฟเวอร์ loopback แคช และ Widget |
| **เอกสารและข้อกำหนดบุคคลที่สาม (`docs-notices`)** | `THIRD_PARTY_NOTICES.md` | ลงทะเบียนการให้เครดิตและขอบเขตสัญญาอนุญาตของ `KayKit: Furniture Bits (1.0)` (CC0 1.0) และ `Three.js` (MIT) |
| | `docs/design/whale-island.md` | เอกสารออกแบบสถาปัตยกรรมและโปรโตคอลฉบับนี้ |

> **หมายเหตุติดตามหลังรวมโค้ดและหน้าสัญญาอนุญาต**: หลังรวมทุกส่วนงานแล้ว ถ้าจะนำ `KayKit: Furniture Bits (1.0)` และ `Three.js` ไปแสดงในหน้า "ตั้งค่า › สัญญาอนุญาตโอเพนซอร์ส" ในแอปด้วย ต้องอัปเดต `app/lib/ui/common/third_party_licenses.dart` และ `app/test/settings/third_party_licenses_test.dart` พร้อมตรวจการโหลดแอสเซ็ต `app/assets/licenses/kaykit-furniture-bits.txt` ควบคู่กัน

### 6.2 คำสั่งตรวจสอบ

```bash
# 1. ทดสอบการออกเลขลำดับและตรวจซ้ำ DNA ฝั่ง Cloudflare Worker
(cd services/share-worker && npm test)

# 2. ตรวจความสอดคล้องของไฟล์สร้างข้อความสองภาษาบนหน้าจอ
python3 app/tool/l10n_merge.py --check

# 3. วิเคราะห์โค้ด Flutter และรันเทสต์เกาะวาฬ / อีสเตอร์เอ้ก / สัญญาอนุญาต
(cd app && flutter analyze && flutter test test/whale_island/ test/settings/easter_egg_state_test.dart test/settings/third_party_licenses_test.dart)

# 4. บิลด์เอนจิน 3 มิติแบบออฟไลน์และถ่ายภาพตรวจด้วย Headless Chrome 2x (ใต้ tooling/whale-island/)
node tooling/whale-island/build.mjs
node tooling/whale-island/verify_render.mjs
```
