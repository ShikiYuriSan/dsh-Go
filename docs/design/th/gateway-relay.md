# เกตเวย์ Blind Relay (`dsh-go-relay/1`)

พอมือถือกับคอมพิวเตอร์ไม่ได้อยู่บนวง LAN เดียวกัน บริการ Relay จะทำหน้าที่เชื่อมสายให้ทั้งสองฝั่งแล้วส่งต่อกระแสไบต์ที่เข้ารหัสไว้แบบไม่แตะเนื้อหา ตัว Relay ไม่ได้ยุ่งกับการจับคู่ ไม่ได้ถือคีย์ยืนยันตัวตนของอุปกรณ์ และมองไม่เห็นข้อความจริงเลยแม้แต่น้อย ทั้งการจับมือ `Noise_IK_25519_ChaChaPoly_SHA256` แบบ end-to-end โทเค็นเซสชัน และสตรีมงานทั้งหมด (ดู[รุ่นเดสก์ท็อป](desktop.md)) วิ่งทะลุไปในเฟรมไบนารีของ WebSocket ทั้งหมด

ตัวโค้ดอยู่ที่ `services/gateway-relay/`:

- **Node 22 / Docker (โฮสต์เอง)**: `services/gateway-relay/` เป็น Node 22 ESM ล้วน ไร้ไลบรารีภายนอก รันออฟไลน์ได้และสร้างอิมเมจ `node:22-alpine` ได้ทันที
- **Cloudflare Workers + Durable Objects (เซิร์ฟเวอร์เลสแพ็กเกจฟรี)**: `services/gateway-relay/cloudflare/` เป็น ESM ล้วนไร้ดีเพนเดนซี ใช้ Web Crypto + WebSocket Hibernation API และใช้โปรโตคอล `dsh-go-relay/1` ตรงกันทุกไบต์กับฝั่ง Node

## ตัวระบุและเส้นทาง

- **`keyHash`**: `base64urlNoPad(SHA256(hostPublicKey32Bytes))` ความยาวคงที่ 43 ตัวอักษรแบบ URL-safe (`^[A-Za-z0-9_-]{43}$`) ตัว Relay จัดดัชนีโฮสต์ออนไลน์ตาม `keyHash` โดยไม่บันทึกคีย์สาธารณะหรือตารางอุปกรณ์ลงดิสก์
- **`BASE_PATH`**: พรีฟิกซ์พาธย่อยแบบเลือกใส่ได้ (ค่าเริ่มต้น `/`) ถ้าวางหลัง reverse proxy ใต้พาธย่อยอย่าง `/relay` ทุก endpoint ก็จะรวมอยู่ใต้ `<base>` ทั้งหมด

| เมธอด | พาธ | หน้าที่ |
|---|---|---|
| `GET` | `<base>/healthz` | ตรวจสุขภาพระบบ คืน `200` + `{"ok":true,"protocol":"dsh-go-relay/1"}` (`cache-control: no-store`) |
| `WS` | `<base>/v1/host?id=<keyHash>` | สายควบคุมถาวรของโฮสต์: ลงทะเบียน ส่ง heartbeat และรับแจ้งสายเรียกเข้า |
| `WS` | `<base>/v1/dial?id=<keyHash>` | สายข้อมูลฝั่งโทรออก: เริ่มการเชื่อมต่อและรอโฮสต์มารับสาย |
| `WS` | `<base>/v1/attach?id=<keyHash>` | สายข้อมูลฝั่งโฮสต์: ถือตั๋วใช้ครั้งเดียวมาจับคู่กับฝั่งโทรออก |

## โปรโตคอลบนสาย

เฟรมควบคุมแบบข้อความเป็นอ็อบเจกต์ UTF-8 JSON ทั้งหมด พอเข้าสู่ช่วงส่งผ่านข้อมูลจะอนุญาตเฉพาะเฟรมไบนารี (`opcode 0x02`) เท่านั้น

### 1. การลงทะเบียนโฮสต์ (`/v1/host?id=<keyHash>`)

ใช้การท้าทายและตอบกลับชั่วคราวด้วย X25519 เพื่อพิสูจน์ว่าผู้เรียกถือคีย์ส่วนตัวที่ตรงกับ `publicKey` จริง ป้องกันคนอื่นมาสวมรอยเป็นโฮสต์ออนไลน์:

1. **โฮสต์ → Relay**:
   `{"type":"register","v":1,"publicKey":"<32B base64url>","auth?":"<โทเค็นเสริม>"}`
   - Relay ตรวจว่า `v === 1` และเมื่อถอดรหัส `publicKey` แล้วได้ 32 ไบต์พอดี (พร้อมตรงกับ `?id` ถ้ามีส่งมา) ถ้าเซิร์ฟเวอร์ตั้ง `RELAY_TOKEN` ไว้ก็จะตรวจ `auth` แบบ constant-time ถ้าไม่ตรงข้อไหนเลยจะตอบ `{"type":"error","code":"unauthorized","message":"..."}` แล้วปิดด้วยโค้ด `4001`
2. **Relay → โฮสต์**:
   Relay สุ่ม `nonce` ขนาด 32 ไบต์กับคู่คีย์ X25519 ใช้ครั้งเดียว ลองทำ X25519 กับคีย์สาธารณะของโฮสต์ก่อนพร้อมปฏิเสธผลที่เป็นศูนย์ล้วน (low-order point) แล้วค่อยส่ง:
   `{"type":"challenge","nonce":"<32B base64url>","serverPublicKey":"<32B base64url>"}`
3. **โฮสต์ → Relay**:
   โฮสต์คำนวณ `shared = X25519(hostPriv, serverPub)` (ปฏิเสธศูนย์ล้วน) และ
   `proof = base64urlNoPad(HMAC-SHA256(shared, "dsh-go-relay/1:register:" + nonce + ":" + publicKey))` แล้วส่งกลับ:
   `{"type":"prove","proof":"<32B base64url>"}`
4. **Relay → โฮสต์**:
   - ตรวจ `proof` แบบ constant-time ถ้าไม่ผ่านตอบ `{"type":"error","code":"auth-failed","message":"..."}` แล้วปิดด้วย `4001`
   - ถ้าผ่านจะลงทะเบียนเป็นสายควบคุมออนไลน์ของ `keyHash` นั้น ถ้ามีสายเก่าอยู่ก่อนจะสลับตารางก่อนแล้วค่อยปิดสายเก่าด้วย `4003` (`replaced`) จากนั้นตอบกลับ `{"type":"registered","v":1,"heartbeatMs":25000,"iceServers?":[...]}` (แนบ `iceServers` เฉพาะตอนที่เซิร์ฟเวอร์ตั้งค่า STUN/TURN ไว้)
5. **Heartbeat**:
   Relay ส่ง `{"type":"ping","t":<ms>}` ทุก `heartbeatMs` ให้โฮสต์ตอบ `{"type":"pong","t":<ms>}` (ถ้าโฮสต์ส่ง `ping` มาก่อน Relay ก็ตอบ `pong` เช่นกัน) ถ้าพลาดตอบติดกัน 2 รอบ Relay จะปิดสายด้วย `4008` และคืน timeout ให้ฝั่งโทรออกที่กำลังรอโฮสต์นี้ทันที

### 2. การโทรออกและเชื่อมต่อสตรีม (`/v1/dial` + `/v1/attach`)

1. **ฝั่งโทรออก → Relay** (`/v1/dial?id=<keyHash>`):
   `{"type":"dial","v":1,"target":"<keyHash>","auth?":"<โทเค็นเสริม>"}`
   - ตรวจ `RELAY_TOKEN` (ถ้าไม่ตรงคืน `unauthorized` / `4001`) และรูปแบบ `target` (ถ้ามี `?id` ต้องตรงกัน)
   - โฮสต์ไม่ออนไลน์: ตอบ `{"type":"error","code":"host-offline","message":"host is offline"}` แล้วปิดด้วย `4004`
   - เกินโควตาสตรีมที่รอจับคู่รวมกับที่ทำงานอยู่ (ค่าเริ่มต้น `64` ต่อโฮสต์ และ `1024` ทั้งระบบ): ตอบ `{"type":"error","code":"busy","message":"host is busy"}` แล้วปิดด้วย `4029`
   - ออนไลน์และยังไม่เต็มโควตา: สุ่ม `streamId` (16B base64url) กับ `ticket` ใช้ครั้งเดียว (32B base64url, TTL 20 วินาที) แล้วแจ้งไปทางสายควบคุมของโฮสต์ด้วย `{"type":"incoming","streamId":"...","ticket":"..."}`
   - ถ้าโฮสต์ไม่มาต่อภายใน 20 วินาที หรือสายควบคุมของโฮสต์หลุดไปก่อน Relay จะตอบฝั่งโทรออกว่า `{"type":"error","code":"timeout","message":"host did not answer"}` แล้วปิดด้วย `4008`
2. **โฮสต์ → Relay** (`/v1/attach?id=<keyHash>`):
   `{"type":"attach","v":1,"streamId":"...","ticket":"..."}`
   - ปลายทางนี้ไม่ตรวจ `RELAY_TOKEN` ซ้ำ แต่ยืนยันสิทธิ์ด้วย `ticket` ขนาด 256 บิตแบบใช้ครั้งเดียวแทน
   - ตรวจว่า `{keyHash, streamId, ticket}` ตรงกันและยังไม่หมดอายุ พอผ่านแล้ว**ลบทิ้งทันที** (เอามาใช้ซ้ำโดนปฏิเสธแน่นอน) ถ้าใช้ไม่ได้ตอบ `{"type":"error","code":"invalid-ticket","message":"..."}` แล้วปิดด้วย `4001`
   - ถ้าผ่านจะจับคู่ `{dialerWs, hostDataWs}` แล้วส่ง `{"type":"ready","streamId":"...","iceServers?":[...]}` ไปให้ทั้งสองฝั่งพร้อมกัน (ถ้าตั้งค่า STUN/TURN ไว้จะเซ็น `iceServers` ใหม่ตามเวลาปัจจุบันทุกครั้งที่จับคู่ ถ้าไม่ได้ตั้งจะละฟิลด์นี้ไว้เพื่อความเข้ากันได้ย้อนหลังเต็มรูปแบบ)

### 3. การแจกข้อมูลรับรอง ICE / STUN / TURN (ตัวเลือก)

Relay รองรับการแจก `iceServers` ที่จำเป็นสำหรับการเจาะรู WebRTC P2P ให้ทั้งสองฝั่งผ่านค่าคอนฟิกเสริม โดย**ไม่เปิดเผยคีย์ลับแบบสแตติกเด็ดขาด**:

- **ค่าคอนฟิก**:
  - `STUN_URLS`: รายการ STUN URL คั่นด้วยจุลภาค (รับเฉพาะโปรโตคอล `^stuns?:`)
  - `TURN_URLS`: รายการ TURN URL คั่นด้วยจุลภาค (รับเฉพาะโปรโตคอล `^turns?:`)
  - `TURN_SECRET`: คีย์สแตติกสำหรับ coturn REST auth (`use-auth-secret`) เก็บไว้แค่ในตัวแปรสภาพแวดล้อมฝั่งเซิร์ฟเวอร์หรือ Cloudflare Worker Secret **ห้ามส่งให้ไคลเอนต์และห้ามเขียนลงล็อกเด็ดขาด**
  - `TURN_TTL_SEC`: อายุข้อมูลรับรองชั่วคราว (จำนวนเต็มบวกเป็นวินาที ค่าเริ่มต้น `3600` จำกัดอยู่ในช่วง `60..86400`)
- **การสร้างข้อมูลรับรอง (รูปแบบมาตรฐาน coturn)**:
  - ถ้าตั้ง `STUN_URLS` จะเพิ่ม `{ "urls": [...] }`
  - ถ้าตั้งทั้ง `TURN_URLS` และ `TURN_SECRET` จะเซ็นสดต่อสตรีม:
    - `expiry = floor(nowMs / 1000) + ttlSec`
    - `username = "${expiry}:${safeSubject}"` (`safeSubject` เอาอักขระปลอดภัย 12 ตัวแรกของ `keyHash`)
    - `credential = base64(HMAC-SHA1(TURN_SECRET, username))` (RFC 4648 Base64 มาตรฐาน)
    - เพิ่ม `{ "urls": [...], "username": "...", "credential": "..." }`
  - ถ้าไม่ได้ตั้งค่าที่ใช้ได้ทั้งคู่จะคืนอาเรย์ว่าง และ**ละฟิลด์ `iceServers` ออกจากโปรโตคอลบนสายไปเลย**
- **ตำแหน่งที่ส่งออก**:
  - เฟรม `registered` (ตอนโฮสต์ลงทะเบียนเสร็จ) และเฟรม `ready` (ส่งให้ทั้ง Host attach WS และ Dialer WS พร้อมกันตอนจับคู่แต่ละอุโมงค์ โดยเซ็นใหม่ทุกสตรีม)

### 4. การส่งผ่านเฟรมไบนารีและ Backpressure

พอได้รับ `ready` แล้ว WebSocket สายข้อมูลทั้งสองเส้นจะเข้าสู่โหมดส่งผ่านแบบ blind ทันที:

- ส่งต่อเฉพาะเฟรมไบนารี (`opcode 0x02`) ตามสภาพเดิมโดยไม่แกะ payload ถ้าเจอเฟรมข้อความจะปิดฝั่งส่งด้วย `1003` และปิดอีกฝั่งด้วย `1000`
- ขนาดเฟรมสูงสุด **128 KiB** (`131072` ไบต์ พอดีสำหรับเฟรม Noise เต็มขนาดกับชิ้นส่วน flow control) ถ้าเกินจะปิดฝั่งส่งด้วย `1009` และอีกฝั่งด้วย `1000`
- เกณฑ์ Backpressure อยู่ที่ **2 MiB**: ถ้า write buffer ของซ็อกเก็ตอีกฝั่งมี `writableLength > 2 MiB` จะตัดฝั่งที่อ่านช้าด้วย `4009` และปิดอีกฝั่งด้วย `1000` เพื่อกันไม่ให้สายช้าลากหน่วยความจำของ Relay พัง
- ถ้าฝั่งใดฝั่งหนึ่งปิดไป Relay จะปิดอีกฝั่งด้วย `1000` ทันทีพร้อมคืนโควตาสตรีม

### 5. รหัสข้อผิดพลาดและรหัสปิดการเชื่อมต่อ

| รหัสปิด | รหัส `code` | ความหมาย |
|---|---|---|
| `1000` | — | จบตามปกติ / อีกฝั่งปิดการเชื่อมต่อแล้ว |
| `1001` | — | Relay หยุดทำงานแบบ graceful |
| `1003` | — | ได้รับเฟรมที่ไม่ใช่ไบนารีหลังเข้าสู่ช่วงส่งผ่านข้อมูล |
| `1009` | — | เฟรมเดียวมีขนาดเกิน 128 KiB |
| `4000` | `bad-request` | JSON ไม่ถูกต้อง ฟิลด์โปรโตคอลผิด หรือลำดับสถานะผิด |
| `4001` | `unauthorized` / `auth-failed` / `invalid-ticket` | ตรวจโทเค็น ลายเซ็นคำท้าทาย หรือตั๋วใช้ครั้งเดียวไม่ผ่าน |
| `4003` | — | โฮสต์เดียวกันเปิดสายควบคุมใหม่เข้ามาแทนที่สายเก่า (`replaced`) |
| `4004` | `host-offline` | โฮสต์ปลายทางไม่ออนไลน์ |
| `4008` | `timeout` | หมดเวลาจับมือ หมดเวลา heartbeat หรือโฮสต์ไม่มารับสายทันเวลา |
| `4009` | — | อีกฝั่งอ่านช้าเกินไปจนชนเกณฑ์ Backpressure 2 MiB |
| `4029` | `busy` | เกินขีดจำกัดสตรีมพร้อมกันต่อโฮสต์หรือทั้งระบบ |

## การติดตั้งใช้งาน

### Node 22 / Docker (โฮสต์เอง)

รันตรงจาก `services/gateway-relay/` หรือใช้คอนเทนเนอร์ได้เลย:

```bash
cd services/gateway-relay
RELAY_TOKEN=<คีย์สุ่ม> BASE_PATH=/relay PORT=8787 node bin/dsh-go-relay.js
# หรือ:
RELAY_TOKEN=<คีย์สุ่ม> docker compose up -d
```

ตัวแปรสภาพแวดล้อมที่ใช้ได้: `HOST` (ค่าเริ่มต้น `0.0.0.0`), `PORT` (ค่าเริ่มต้น `8787`), `BASE_PATH` (ค่าเริ่มต้น `/`), `RELAY_TOKEN` (ตัวเลือก), `HEARTBEAT_MS` (ค่าเริ่มต้น `25000`), `MAX_STREAMS_PER_HOST` (ค่าเริ่มต้น `64`), `MAX_TOTAL_STREAMS` (ค่าเริ่มต้น `1024`), `STUN_URLS` (ตัวเลือก), `TURN_URLS` (ตัวเลือก), `TURN_SECRET` (ตัวเลือก), `TURN_TTL_SEC` (ค่าเริ่มต้น `3600` จำกัดในช่วง `60..86400`)

ถ้าติดตั้งออกอินเทอร์เน็ตสาธารณะ ต้องวางไว้หลัง reverse proxy (Nginx / Caddy / Cloudflare Tunnel) เพื่อปิด TLS และเปิดออกภายนอกเป็น `wss://` เท่านั้น พร้อมเปิดส่งผ่าน WebSocket `Upgrade` ปิด `proxy_buffering` และตั้งค่า read/write idle timeout ให้ยาวกว่า `heartbeatMs` หลายเท่า

### Cloudflare Workers + Durable Objects (แพ็กเกจฟรี)

`services/gateway-relay/cloudflare/` มีโค้ดแบบไร้ดีเพนเดนซีที่พร้อม deploy ขึ้นแพ็กเกจฟรีของ Cloudflare Workers ได้ในคำสั่งเดียว (ดูรายละเอียดใน [`services/gateway-relay/cloudflare/README.md`](../../../services/gateway-relay/cloudflare/README.md)):

```bash
cd services/gateway-relay/cloudflare
npx wrangler deploy
npx wrangler secret put RELAY_TOKEN   # แนะนำ: จำกัด Relay เป็นส่วนตัว
npx wrangler secret put TURN_SECRET   # ตัวเลือก: ใช้คู่กับ TURN_URLS ใน wrangler.toml
```

สถาปัตยกรรมและการแมปเข้ากับรันไทม์:

1. **จุดรับและแยกเส้นทางของ Worker (`src/worker.js`)**:
   - รองรับ `BASE_PATH` แบบเลือกใส่ได้ ส่วน `GET`/`HEAD <base>/healthz` ตอบกลับจากขอบเครือข่ายทันทีด้วย `200 {"ok":true,"protocol":"dsh-go-relay/1"}` (`cache-control: no-store`)
   - `/v1/host`, `/v1/dial`, `/v1/attach` ตรวจการอัปเกรด WebSocket (ถ้าไม่ใช่การอัปเกรดคืน `426`) และ `?id=<keyHash>` (base64url 43 ตัว ถ้าผิดรูปคืน `400`) แล้วค่อยส่งต่อไปยัง Durable Object `RelayRoom` ของโฮสต์นั้นผ่าน `env.RELAY_ROOM.get(env.RELAY_ROOM.idFromName(id))`
2. **Durable Object แยกตามโฮสต์และ Hibernation API (`src/relay-do.js`)**:
   - `wrangler.toml` ใช้ `[[migrations]]` + `new_sqlite_classes = ["RelayRoom"]` เพื่อให้ตรงตามเงื่อนไข SQLite Durable Objects บนแพ็กเกจฟรีของ Cloudflare Workers
   - WebSocket ทุกเส้นรับเข้ามาผ่าน `ctx.acceptWebSocket(server, [role])` และเก็บสถานะการลงทะเบียน ตั๋ว heartbeat และเมตาดาตาการจับคู่อุโมงค์ไว้ใน `ws.serializeAttachment(...)` โฮสต์ที่ว่างจึงเข้าสู่โหมดหลับได้โดยไม่กินเวลาคิดค่าบริการ พอตื่นขึ้นมาก็ส่งผ่านเฟรมไบนารีต่อได้ไร้รอยต่อ
   - ใช้ `alarm()` ตัวเดียวคุมทั้ง timeout จับมือ 15 วินาที อายุตั๋วใช้ครั้งเดียว 20 วินาที และ heartbeat ของโฮสต์ทุก 25 วินาที (พลาดติดกัน 2 ครั้งตัดด้วย `4008` พร้อมยกเลิกสายที่รออยู่)
   - ตั๋วใช้ครั้งเดียวจะตรวจซ้ำอีกรอบหลัง `await constantTimeEqual` แล้วสลับสถานะแบบซิงโครนัสทันที ป้องกัน race condition จากการยิงซ้ำพร้อมกัน เส้นทางด่วนของการส่งผ่านข้อมูลไม่มี `await` เลย เพื่อรักษาลำดับเฟรมไบนารีและขีดจำกัดเฟรม 128 KiB (`1009` / `1000`) อย่างเคร่งครัด
3. **Web Crypto ล้วน (`src/crypto.js`)**:
   - ใช้ `crypto.subtle` ทั้งหมด (ห่อ X25519 PKCS8/SPKI DER + ปฏิเสธ shared secret ศูนย์ล้วน, `keyHash` ด้วย SHA-256, `computeProof` ด้วย HMAC-SHA256, เทียบแบบ constant-time ผ่านไดเจสต์ SHA-256 และ `buildIceServers` ของ coturn ด้วย HMAC-SHA1) ไม่มีดีเพนเดนซี `node:*` เลย รันได้เนทีฟทั้งบน Cloudflare Workers และยูนิตเทสต์บน Node 22

## ขอบเขตความปลอดภัย

- **Zero-knowledge**: Relay ไม่ได้ร่วมจับมือ Noise IK จึงอ่านหรือปลอมแปลงข้อมูลเข้ารหัส end-to-end ไม่ได้ และไม่รู้รหัสจับคู่อุปกรณ์หรือโทเค็น HTTP ของโฮสต์
- **เปิดเผยให้น้อยที่สุด**: `/healthz` ไม่คืนจำนวนโฮสต์ออนไลน์หรือ `keyHash` ทั้ง `RELAY_TOKEN` และ `TURN_SECRET` ไม่เขียนลงล็อก ส่วน `TURN_SECRET` ไม่ส่งให้ไคลเอนต์เด็ดขาด โดยจะเซ็นข้อมูลรับรอง TURN แบบ HMAC-SHA1 อายุสั้นให้เฉพาะเมื่อต้องการเท่านั้น
- **เข้ารหัสระดับการขนส่ง**: บนโปรดักชันต้องใช้ `wss://` เท่านั้น ไคลเอนต์จะยอมให้ใช้ `ws://` แบบไม่เข้ารหัสเฉพาะกับที่อยู่ loopback และเครือข่ายส่วนตัว
