---
# dsh-go:managed — the dsh-go app keeps this skill up to date; delete this line to keep your own edits.
name: dsh-go-plugin
description: "เขียนปลั๊กอินขนาดเล็กบนเครื่องสำหรับแอปมือถือ dsh-go ให้แสดงผลบนหน้าจอเนทีฟของมือถือโดยตรง ทั้งแคปซูลเหนือช่องพิมพ์ คำสั่งในเมนูเมื่อกดค้างที่ข้อความ แถบสถานะ พาเนลเนทีฟ การ์ดผลลัพธ์จากเครื่องมือ รวมถึงการอ่านออกเสียง หยุดเมื่อพูดแทรก และแสดงซับไตเติล เขียนเสร็จแล้วใช้ตัวตรวจสอบในชุดคิทตรวจก่อนติดตั้งลงโฮสต์ปัจจุบัน โหลดสกิลนี้ก่อนเมื่อผู้ใช้ต้องการเพิ่มฟีเจอร์ที่ต้องใช้ลอจิกหรือข้อมูลให้แอป dsh-go เช่น \"เพิ่มปุ่มเหนือช่องพิมพ์เพื่อแปลคลิปบอร์ดเป็นภาษาอังกฤษ\" \"เพิ่มคำสั่ง 'บันทึกลงโน้ต' ในเมนูกดค้างข้อความ\" \"แสดงยอดใช้งานวันนี้เหนือช่องพิมพ์\" \"ทำพาเนลดูรายการสิ่งที่ต้องทำ\" \"วาดผลลัพธ์เครื่องมือนี้เป็นการ์ด\" \"เพิ่มปุ่มอ่านออกเสียงคำตอบ\" ใช้เฉพาะ UI เนทีฟของแอปมือถือ dsh-go เท่านั้น ถ้าผู้ใช้ต้องการแก้ Harness Web UI / ฝั่งเดสก์ท็อป หรือระบุชัดเจนว่าเป็นปลั๊กอินเว็บ ให้ใช้สกิลทางการ cordis-plugin-development แทน อย่าใช้โฟลเดอร์และวิธีติดตั้งของสกิลนี้"
whenToUse: "เมื่อผู้ใช้ต้องการเพิ่มฟีเจอร์ของตัวเองลงในแอปมือถือ dsh-go (แอปมือถือ / UI เนทีฟ) ที่ต้องใช้ลอจิกหรือข้อมูล สำหรับปุ่มคงที่ การจัดเลย์เอาต์ ธีม หรือการซ่อนองค์ประกอบให้ใช้สกิล dsh-go-ui (ui.json) แทน ส่วน Harness Web UI / เดสก์ท็อปให้ใช้สกิลทางการ cordis-plugin-development ซึ่งใช้คนละโฟลเดอร์และวิธีติดตั้ง"
---

# เขียนปลั๊กอินขนาดเล็กบนเครื่องให้ dsh-go

ปลั๊กอินคือโฟลเดอร์แพ็กเกจ npm ที่วางอยู่บนเครื่องโฮสต์ โดยรายการ `dshGo` ใน `package.json` จะประกาศว่าต้องแสดงอะไรในแอป ส่วน `lib/index.js` จะรันอยู่ในเอนจินเพื่อจัดการการแตะและส่งข้อมูล ตัวแอปจะวาดเฉพาะสิ่งที่ประกาศไว้และมุมมอง JSON เท่านั้น ไม่ได้รันโค้ดปลั๊กอินโดยตรง

## การแบ่งหน้าที่กับสกิลทางการ (ระบุเป้าหมายหน้าจอก่อน)

สกิลนี้ดูแลเฉพาะ **UI เนทีฟของแอปมือถือ dsh-go** เท่านั้น ในโหมดสร้างสรรค์อาจมีสกิลทางการ `cordis-plugin-development` โหลดอยู่ด้วย ซึ่งตัวนั้นดูแลปลั๊กอินของ **Harness Web UI / ฝั่งเดสก์ท็อป** เทมเพลตของสกิลนี้ก็เป็นแพ็กเกจผสม npm ที่มี `dsh.bundle.patch` เช่นกัน แต่สำหรับ UI เนทีฟจะใช้รายการ `dshGo` และ `ctx.dshGo` โดยไม่ต้องพึ่ง `dsh.client` ของฝั่งเว็บ **ระบุเป้าหมายหน้าจอก่อน แล้วค่อยทำตามโฟลเดอร์และขั้นตอนติดตั้งของสกิลที่ตรงกัน**:

| สิ่งที่ผู้ใช้ต้องการ | ใช้ตัวไหน | โฟลเดอร์ / การติดตั้ง |
|---|---|---|
| เพิ่มแคปซูล รายการเมนู แถบสถานะ พาเนลเนทีฟ การ์ดผลลัพธ์เครื่องมือ การอ่านออกเสียง / ซับไตเติลในแอปมือถือ | สกิลนี้ | `$DSH_HOME/dsh-go/plugins/<name>/`, `dsh plugin --profile web add <โฟลเดอร์>` |
| ปรับหน้าตาของแอป dsh-go เอง (ปุ่มแถบด้านบน ธีม ซ่อนองค์ประกอบ) | `dsh-go-ui` (`ui.json`) | `$DSH_HOME/dsh-go/ui.json` |
| ปลั๊กอิน ตัวตกแต่ง สล็อต หน้าเว็บของ Harness Web UI / ฝั่งเดสก์ท็อป รวมถึงส่วนขยายเอนจินอย่าง MCP | สกิลทางการ `cordis-plugin-development` | สร้างแพ็กเกจในพื้นที่ทำงาน + `plugin_manager` → `install_bundle` |
| พรีเซ็ต Agent หรือชุดประกอบ Cordis | สกิลกลุ่มประกอบของทางการ | ทำตามขั้นตอนทางการ |

- กรณีผู้ใช้ไม่ได้ระบุเป้าหมายหน้าจอ: ในแอปนี้เป้าหมายเริ่มต้นคือ UI เนทีฟของแอปมือถือ dsh-go (`AGENTS.md` ก็ระบุไว้เช่นนั้น) แต่ถ้าผู้ใช้เจาะจงว่าเป็นเวอร์ชันเว็บ / เดสก์ท็อป ก็ให้ทำตามสกิลทางการ
- สกิลนี้จะวางปลั๊กอินเนทีฟไว้ใต้ `$DSH_HOME/dsh-go/plugins/` โดยเก็บ `dsh.bundle.patch` จากเทมเพลตและ `cordis.patch.yml` ภายในแพ็กเกจไว้ แล้วติดตั้งด้วย `dsh plugin --profile web add` ห้ามเขียน `package.json` / `cordis.patch.yml` ของโปรไฟล์เอง ส่วนปลั๊กอินเว็บให้สร้างแพ็กเกจในพื้นที่ทำงานตามสกิลทางการแล้วใช้ `install_bundle` ห้ามนำโฟลเดอร์และวิธีติดตั้งของทั้งสองแบบมาปนกัน
- ถ้างานเดียวกันอย่าง "เพิ่มปุ่มสักปุ่ม" ทำได้ทั้งสองฝั่ง: ใน dsh-go ให้ทำเวอร์ชันเนทีฟก่อน ถ้าผู้ใช้ต้องการเวอร์ชันเว็บด้วยค่อยให้สกิลทางการทำแยกอีกชุด

## ตัดสินใจก่อนว่าจะใช้วิธีไหน

| สิ่งที่ผู้ใช้ต้องการ | แนวทาง |
|---|---|
| ปุ่มข้อความคงที่ ปุ่มแถบด้านบน ซ่อนองค์ประกอบ ธีม | ไม่ต้องเขียนปลั๊กอิน ใช้สกิล `dsh-go-ui` แก้ `ui.json` |
| ปุ่มที่ต้องอ่านคลิปบอร์ด / ช่องพิมพ์ / ข้อความตอบกลับ หรือต้องคำนวณอะไรบางอย่าง | สกิลนี้: `composer.actions` / `message.actions` + `on(id)` |
| ตัวเลขบรรทัดเดียวที่เห็นค้างไว้ตลอด | สกิลนี้: `composer.strip` + `strip(id)` |
| ข้อมูลเต็มหนึ่งหน้า | สกิลนี้: `panels` + `panel(id)` |
| เครื่องมือที่ไม่ค่อยใช้บ่อยแต่ต้องหยิบใช้ง่าย | สกิลนี้: `composer.tools` (พาเนลปุ่มบวก ต้องใช้แอปเวอร์ชันค่อนข้างใหม่) |
| จัดการกับทั้งบทสนทนา เช่น ส่งออก เก็บเข้าคลัง | สกิลนี้: `session.actions` (แถบด้านข้างขวา "ข้อมูล" ต้องใช้แอปเวอร์ชันค่อนข้างใหม่) |
| ตัวเลขที่มองเห็นได้ทันทีในทุกรอบการตอบ | สกิลนี้: `turn.note` + `turnNote(id)` (ฟุตเตอร์รอบการตอบ ต้องใช้แอปเวอร์ชันค่อนข้างใหม่) |
| วาดผลลัพธ์ของเครื่องมือหนึ่งเป็นการ์ด | สกิลนี้: ให้ `output.presentationMeta` ของเครื่องมือคืนค่า `{ "dsh-go/view": <มุมมอง> }` ไม่ต้องเขียนรายการใน `package.json` |
| อ่านคำตอบออกเสียง หยุดเมื่อพูดแทรก ซับไตเติลตามเสียงอ่าน | สกิลนี้: `capabilities` + `media` / `micro` / `overlays` (ดูหัวข้อ "เสียงและซับไตเติล" ด้านล่าง) |

แคปซูล เมนู แถบสถานะ และพาเนล ต้องใช้ร่วมกับโฮสต์ที่ติดตั้งบริดจ์ dsh-go เวอร์ชันเข้ากันได้ และแอปต้องเข้าถึง route HTTP ของบริดจ์ได้ ส่วนสตรีมเรียลไทม์ต้องเข้าถึง route WebSocket ได้ด้วย เอนจินบนเครื่องมือถือมีบริดจ์ติดมากับรันไทม์อยู่แล้ว (ถ้ามี `/etc/dsh-app/runtime.json` ก็ถือว่าใช่) ส่วน SSH ต้องมีบริดจ์ที่เข้ากันได้อยู่บนเครื่องปลายทาง โฮสต์ที่ไม่ได้ติดตั้งบริดจ์หรือไม่มีช่องทางบริดจ์จะมีแค่การ์ดเครื่องมือ ส่วน Relay ตอนนี้มีเฉพาะการ์ดเครื่องมือที่แสดงตามบันทึกการสนทนา

## เวอร์ชันโฮสต์

`engines.dsh` ในเทมเพลตประกาศรองรับทั้ง 0.2.x เดิมและ `>=0.3.0-alpha.1 <0.4.0-0` ให้รัน `dsh --version` เช็กเป้าหมายก่อน ถ้าใช้แค่ส่วนติดต่อเนทีฟ `ctx.dshGo` ของสกิลนี้ก็ไม่จำเป็นต้องแก้เวอร์ชันโปรโตคอล แต่ถ้าต้องควบคุม Agent / เซสชันของเอนจินด้วย ในเวอร์ชัน 0.3 ให้ใช้ `ctx.agents` และชนิด `SessionData` ตามทางการ อย่าไปลอก factory `agentLoop` เก่าหรือสถานะส่วนตัวของ `projection` มาใช้ ความสามารถเหล่านี้ไม่ได้จำลองไว้ในโฮสต์ทดสอบของสกิลนี้ ต้องทดสอบกับโฮสต์เป้าหมายจริง ส่วน `settings.plugins.tab` ในหน้าตั้งค่าเว็บถูกลบออกแล้ว ให้ส่วนขยายเว็บใช้ `settings.section` ตามสกิลทางการ อย่าอ้างว่าเข้ากันได้ทั้งโฮสต์เพียงเพราะ `--load` ผ่าน

## ขั้นตอน

1. **สร้างโฟลเดอร์** (วางไว้ใต้ `$DSH_HOME/dsh-go/plugins/` เพื่อไม่ให้หายตอนรีเซ็ตเอนจิน ค่าเริ่มต้นของ `DSH_HOME` คือ `~/.dsh`):
   ```sh
   P="${DSH_HOME:-$HOME/.dsh}/dsh-go/plugins/local-quote"
   mkdir -p "$(dirname "$P")" && cp -r "${DSH_HOME:-$HOME/.dsh}/skills/dsh-go-plugin/template" "$P"
   ```
2. **เปลี่ยนชื่อ**: ตั้งค่า `name` ใน `package.json`, `name` ใน `cordis.patch.yml` และ `name` ใน `lib/index.js` ให้ตรงกันทั้งสามที่ โดยขึ้นต้นด้วย `local-` และใช้เฉพาะตัวพิมพ์เล็ก ตัวเลข และ `-`
3. **เขียนรายการประกาศ** (`package.json` → `dshGo` ดูตารางด้านล่าง) ประกาศเฉพาะส่วนที่ได้ใช้จริง และใส่ `wants` เฉพาะสิ่งที่ต้องอ่านจริง
4. **เขียนโค้ดจัดการ** (`lib/index.js`): เขียนทั้งหมดไว้ใน `ctx.inject(['dshGo'], (ctx) => { … })`
5. **ตรวจสอบด้วยตัวเอง** และแก้จนกว่าจะไม่มี "error" เหลืออยู่:
   ```sh
   node "${DSH_HOME:-$HOME/.dsh}/skills/dsh-go-plugin/kit/bin/check.mjs" "$P" --load
   ```
   `--load` จะโหลดโค้ดของคุณในสภาพแวดล้อมแยกเพื่อตรวจว่ามีฟังก์ชันจัดการครบไหม และมุมมองที่ฟังก์ชันวาดออกมาตัวแอปเรนเดอร์ได้หรือเปล่า
   ใส่ `--json` เพื่อส่งออกให้เครื่องอ่าน, `--lang zh` เพื่อระบุภาษา, `--budget toolCard|panel|strip` เพื่อตรวจงบประมาณมุมมองตามการ์ดเครื่องมือ พาเนล หรือแถบสถานะ, `--app <เวอร์ชัน>` เพื่อตรวจ `minApp` เทียบกับเวอร์ชันแอปเป้าหมาย (ถ้าไม่ระบุจะตรวจกับ `999.0.0` ทำให้ `minApp` ไม่ถูกบล็อก ตอนเช็กเวอร์ชันเป้าหมายต้องระบุให้ชัด) ส่วนฟิลด์ใหม่กว่าอย่างตำแหน่งพาเนลจะไม่ถูกตรวจตามเวอร์ชัน
6. **ติดตั้ง** (ติดตั้งแล้วมีผลทันที ไม่ต้องรีสตาร์ท):
   ```sh
   dsh plugin --profile web add "$P"
   ```
   โปรไฟล์ที่เอนจินบนเครื่องมือถือใช้คือ `web` การติดตั้งนี้สร้างลิงก์ไปยังโฟลเดอร์ดังกล่าว ห้ามลบโฟลเดอร์ทิ้ง
7. **หลังแก้โค้ด**: ถ้าแก้รายการประกาศ (`package.json`) ระบบจะอ่านใหม่ให้อัตโนมัติ แต่ถ้าแก้โค้ดใน `lib/` ต้องให้ผู้ใช้ไปกดรีสตาร์ทเอนจินในหน้า "เอนจิน" ของแอปจึงจะมีผล
8. **แจ้งผู้ใช้**ว่าแก้ส่วนไหนไปบ้างและดูได้ที่ไหน: แคปซูลอยู่เหนือช่องพิมพ์ รายการเมนูอยู่เมื่อกดค้างข้อความผู้ช่วยโดยจัดกลุ่มตามปลั๊กอิน แถบสถานะอยู่เหนือช่องพิมพ์ และพาเนลอยู่ในแท็บ "ปลั๊กอิน" ของหน้ารายละเอียดแชทหรือ "ฟีเจอร์ทั้งหมด" เมื่อผู้ใช้กดปุ่มที่ต้องอ่านคลิปบอร์ด / ช่องพิมพ์ / ข้อความ เป็นครั้งแรก แอปจะถามขออนุญาตผู้ใช้หนึ่งครั้ง

ถอนการติดตั้ง: รัน `dsh plugin --profile web remove local-quote` แล้วค่อยลบโฟลเดอร์

## ไฟล์รายการ (`package.json` → `dshGo`)

```json
{
  "v": 1,
  "title": { "zh": "引用", "en": "Quote" },
  "icon": "bolt",
  "wants": ["clipboard"],
  "contributes": {
    "composer.actions": [
      { "id": "summarize", "label": "总结", "effect": { "type": "insert", "text": "总结上面的对话，列三条要点。" } },
      { "id": "paste-quote", "label": { "zh": "引用剪贴板", "en": "Quote clip" }, "icon": "document" }
    ],
    "message.actions": [{ "id": "save", "label": "存进笔记", "icon": "note" }],
    "composer.strip":   [{ "id": "today", "icon": "chart", "panel": "stats" }],
    "panels":           [{ "id": "stats", "title": "统计", "icon": "chart", "placement": ["session.tab", "features"] }]
  }
}
```

| สล็อต | ต่อปลั๊กอิน | เพดานข้อความ | ฟิลด์ | เมื่อกด |
|---|---|---|---|---|
| `composer.actions` | 2 | `label` 10 ตัวอักษร | `id` `label` `icon?` `effect?` | มี `effect`: แอปทำทันทีไม่ต้องเขียนโค้ด ไม่อย่างนั้นเรียก `on(id)` |
| `message.actions` | 2 | `label` 12 ตัวอักษร | เหมือนด้านบน | เหมือนด้านบน |
| `composer.strip` | 1 | `text` 24 ตัวอักษร | `id` `icon?` `text?` `panel?` | `panel` → เปิดพาเนลนั้น ไม่อย่างนั้น `on(id)` |
| `panels` | 4 | `title` 16 ตัวอักษร | `id` `title` `icon?` `placement?` `presentation?` `view?` | ปุ่ม / แถว / ตัวเลือกในมุมมอง → `actions` |
| `composer.tools` | 2 | `label` 8 ตัวอักษร | `id` `label` `icon?` `effect?` `panel?` `requires?` | `panel` / `effect` แอปทำทันที (ใส่ได้อย่างใดอย่างหนึ่ง) ไม่อย่างนั้น `on(id)` |
| `session.actions` | 2 | `label` 12 ตัวอักษร | `id` `label` `icon?` `effect?` `requires?` | เหมือนแคปซูล |
| `turn.note` | 1 | ช่วงละ 16 ตัวอักษร | `id` | กดไม่ได้ ใช้ `emit({ หมายเลขรอบ: { text, tone? } })` ใน `turnNote(id, (scope, emit) => …)` |

แอปยังมีเพดานรวมทั้งระบบด้วย: แคปซูลเหนือช่องพิมพ์รวมไม่เกิน 8 อัน, เครื่องมือในพาเนลปุ่มบวกรวมไม่เกิน 8 อัน, หมายเหตุท้ายรอบแสดงพร้อมกัน 2 อัน และ note feed 8 รายการ ส่วนที่เกินจะไม่แสดง ส่วนปุ่มบนพาเนลในสถานะ `pending` ใช้ `label` ได้ไม่เกิน 16 ตัวอักษร

- `title`, `label`, `text` เขียนเป็นสตริงเดี่ยวหรือ `{ "zh": "…", "en": "…" }` ก็ได้ โดยทั้งภาษาจีนและอังกฤษต้องไม่เกินเพดาน ส่วนชื่อปลั๊กอิน `title` ต้อง ≤ 24 ตัวอักษร
- `id`: ขึ้นต้นด้วยตัวอักษรหรือตัวเลข ใช้ได้เฉพาะตัวอักษร ตัวเลข และ `_ . -` ยาว ≤ 40 ตัวอักษร และ**ห้ามซ้ำกันทั้งปลั๊กอิน** (นับข้ามสล็อตด้วย)
- `wants`: `clipboard` และ `draft` (ข้อความในช่องพิมพ์) ใช้ได้เฉพาะแคปซูลและ `composer.tools` ส่วน `message` (เนื้อความคำตอบที่ถูกกดค้าง) ใช้ได้เฉพาะรายการเมนู
- `placement`: `session.tab` (หน้ารายละเอียดแชท `scope` มี `sessionId` ให้ เป็นค่าเริ่มต้น), `features` (ฟีเจอร์ทั้งหมด), `chat.panel` (แผ่นป๊อปอัปที่เปิดจากแคปซูล "ปลั๊กอิน" เหนือช่องพิมพ์ในหน้าแชท `scope` มี `sessionId` ให้), `plugin` (พาเนลในทางเข้าของปลั๊กอินเอง สำหรับแอปเวอร์ชันค่อนข้างใหม่) ใส่เป็นสตริงเดี่ยวหรืออาร์เรย์ก็ได้ แอปเวอร์ชันเก่าจะข้ามค่าที่ไม่รู้จัก และถ้าพาเนลถูกวางไว้แค่ใน `plugin` จะถอยกลับไปที่ `session.tab`
- `presentation`: `page` (ดันเปิดเต็มหน้า ค่าเริ่มต้น) หรือ `sheet` (แผ่นป๊อปอัป) รองรับเฉพาะแอปเวอร์ชันค่อนข้างใหม่ แอปเก่าจะข้ามค่านี้และเปิดเป็นหน้าเต็มตามเดิม
- ฟังก์ชันมุมมองให้เช็กคอมโพเนนต์ที่วาดได้จาก `caps.components` และเช็กความสามารถของพื้นผิวจาก `caps.surfaces` (เช่น `hasSurface(caps, 'panels')`) ส่วน `chat.panel` เป็นค่า `placement` ในรายการประกาศ ไม่ได้ตรวจผ่าน `caps.surfaces` การต่อรองและถอยกลับของตำแหน่ง `plugin` ให้ยึดตามกติกาด้านบน
- `effect` แบบสแตติกใช้ได้เฉพาะ `insert` `command` `open` `link` `toast` `copy`
- `icon`: bolt star sparkle heart flag bookmark pin bell clock alarm calendar todo note document folder search code terminal globe chart lightbulb book puzzle robot chat mail translate image camera mic link summary wrench bug travel school home play refresh archive team wallet palette coin money speaker read copy quote share edit write save paste add remove delete clear fork regenerate reply select-text qr download downloads external info warning check done success error question pending running tip list table panel sidebar menu more expand collapse file folder-open workspace storage pdf zip slides article text diff gallery audio music video video-file play-video pause stop replay generate-image generate-video diagram plugin bot agent skill model tool workflow goal plan job automation command trajectory web web-search browser history time today timezone schedule repeat reminder user account group chats mention invite announcement reaction poll notification send community forum feedback wechat qq telegram discord phone computer cloud server power restart retry theme color text-size pet featured badge favorite settings

ไอคอนที่แอปไม่รู้จักจะวาดเป็นไอคอนเริ่มต้นให้โดยไม่ฟ้อง error อย่าใช้ไอคอนแนวแม่กุญแจ กุญแจ หรือโล่ เพื่อสื่อถึงความปลอดภัยหรือความเป็นส่วนตัว เพราะแอปไม่ได้รับประกันความหมายเหล่านั้น อาจทำให้ผู้ใช้เข้าใจผิด
- `minApp`: ไม่บังคับ ระบุเวอร์ชันแอปขั้นต่ำ (เช่น `"1.0.16"`) ถ้าเวอร์ชันแอปต่ำกว่านี้ ส่วนเนทีฟจะไม่แสดงและขึ้นเตือนให้ผู้ใช้อัปเดตแอป
- `assets`: ไม่บังคับ โฟลเดอร์รูปภาพที่มีอยู่ในแพ็กเกจ เช่น `"assets": "assets"` เมื่อวางรูปไว้ที่ `assets/icons/a.png` ในมุมมองให้อ้างอิงด้วย `src: "asset:icons/a.png"` โดยพาธหลัง `asset:` จะอ้างอิงเทียบกับโฟลเดอร์นี้
- `capabilities`: รายการความสามารถเสริม `files` หมายถึงต้องการใช้ตัวเลือกระบบเพื่อเลือกไฟล์/รูปภาพ (ดูหัวข้อ "การเลือกไฟล์และรูปภาพ" ด้านล่าง) ส่วน `host-root` หมายถึงเปิดทางให้ส่งต่อไปยังหน้าจอ Root โฮสต์แบบเนทีฟของแอปเมื่อผู้ใช้กดอย่างชัดเจน (ดูหัวข้อ "Root ของโฮสต์และ Agent MCP ภายนอก" ด้านล่าง) เมื่อแอปเก่าหรือบริดจ์เก่าไม่ต่อรองความสามารถ พาเนลปกติก็ยังเปิดใช้งานได้

## การจัดการเหตุการณ์ (`ctx.dshGo`)

```js
export const name = 'local-quote'
export function apply(ctx) {
  ctx.inject(['dshGo'], (ctx) => {
    // 胶囊 / 菜单项 / 状态条的点按：(scope, event) → 效果
    ctx.dshGo.on('paste-quote', (scope, event) => scope.clipboard ? { insert: `> ${scope.clipboard}` } : { toast: '剪贴板里没有文字' })

    // 状态条：推 { text ≤ 24, icon?, tone? }；返回取消函数
    ctx.dshGo.strip('today', (scope, emit, caps) => {
      const tick = () => emit({ text: caps.locale.startsWith('en') ? `Today ${count()}` : `今日 ${count()}` })
      tick()
      const timer = setInterval(tick, 60_000)
      return () => clearInterval(timer)
    })

    // 面板：视图（结构）+ 数据（推完整对象，桥接算差量）+ 视图里点按的处理
    ctx.dshGo.panel('stats', {
      view: (scope, caps) => ({ type: 'stack', children: [
        { type: 'metric', label: '今日', value: { $: 'data.today' } },
        { type: 'actions', items: [{ label: '清零', action: 'reset' }] },
      ] }),
      data: (scope, emit, caps) => { emit({ today: count() }); return () => {} },
      actions: { reset: (scope, event) => ({ toast: '已清零', patch: { today: 0 } }) },
    })
  })
}
```

| พารามิเตอร์ | เนื้อหา |
|---|---|
| `scope` | `{ sessionId?, turnId?, messageId?, callId? }` ตอนกดอาจมี `clipboard` / `draft` / `message` ที่ประกาศขอไว้เพิ่มมาด้วย |
| `event` | `{ surface, id, action?, value?, locale }` เมื่อกดในพาเนล: `action` คือ action id ในมุมมอง ส่วน `value` คือ args (`options` → `{ value }`, `confirm` → `{ confirmed }`) |
| `caps` | ฟังก์ชันมุมมอง: `{ protocol, app, locale, surfaces, components }` ฟังก์ชันข้อมูล: `{ protocol, locale }` |

**เอฟเฟกต์ที่คืนค่าได้** (ต่อครั้ง ≤ 4 รายการ และต้องคืนค่าภายใน 3 วินาทีหลังกดจึงจะทำงาน):

| รูปแบบ | การทำงาน |
|---|---|
| `{ insert: '…' }` | วางลงในช่องพิมพ์ (≤ 2000 ตัวอักษร) **ไม่มีวันส่งให้อัตโนมัติ** |
| `{ toast: '…' }` | ข้อความแจ้งสั้นบรรทัดเดียว (≤ 40 ตัวอักษร) |
| `{ copy: '…' }` | คัดลอก (≤ 8000 ตัวอักษร) |
| `{ link: 'https://…' }` | เปิดในเบราว์เซอร์หลังผู้ใช้ยืนยัน รับเฉพาะ https |
| `{ open: 'panel:stats' }` / `{ open: 'รหัสหน้า' }` | เปิดพาเนลของปลั๊กอินนี้หรือหน้าในแอป |
| `{ command: 'compact' }` | รันคำสั่ง slash ในแชทปัจจุบัน |
| `{ refresh: true }` / `{ patch: { today: 0 } }` | ดึงมุมมองของพาเนลต้นทางใหม่ / ผสานข้อมูลใหม่ ต้องมีพาเนลต้นทางเริ่มต้นจากการเรียกครั้งนี้ |
| `{ type: 'refresh', id: 'stats' }` / `{ refresh: 'stats' }` | ดึงมุมมองของพาเนล `stats` ที่ปลั๊กอินนี้ประกาศไว้ใหม่ |
| `{ type: 'patch', id: 'stats', data: { today: 0 } }` | ผสานข้อมูลเข้าพาเนล `stats` ที่ปลั๊กอินนี้ประกาศไว้ |
| ใส่หลายคีย์ในอ็อบเจกต์เดียว | ทำงานตามลำดับครบทุกคีย์ เช่น `{ copy: md, toast: 'คัดลอกแล้ว' }` |

`actions` ของพาเนลจะมีพาเนลต้นทางเริ่มต้นให้ แต่ `on(id)` ของแคปซูล / เมนูไม่มี จึงต้องระบุเป้าหมายให้ชัดเจน รูปแบบย่อจะขยายแค่คีย์เอฟเฟกต์ระดับบนสุด: `{ patch: X }` จะถือว่า `X` ทั้งก้อนคือข้อมูล โดยไม่เอา `id` ข้างในมาเป็นพาเนลเป้าหมาย ถ้าจะระบุเป้าหมายให้ใช้รูปแบบ `type` เต็มตามตารางด้านบน

**งานช้า (เรียกโมเดล, ต่อเน็ต) ให้ใช้เอฟเฟกต์แบบรอผล**: ส่ง `pending` กลับไปก่อน แอปจะขึ้นสถานะรอ ผลลัพธ์ต้องมาภายใน ≤ 60 วินาที และคืนได้เฉพาะ `insert` `copy` `toast` `patch` ทำงานพร้อมกันได้สูงสุด 2 งานต่อปลั๊กอิน เมื่อเกิดการยกเลิก หมดเวลา หรือขาดการเชื่อมต่อ `signal` จะถูกทริกเกอร์ พอได้รับก็ให้หยุดทำงานทันที

```js
ctx.dshGo.on('translate', (scope) => ({
  pending: { label: '正在翻译', timeoutMs: 60_000 },
  result: async (signal) => ({ insert: await translate(scope.clipboard, signal) }),
}))
```

## มุมมอง (พาเนล, การ์ดเครื่องมือ)

โครงสร้างเป็นต้นไม้คอมโพเนนต์ JSON ค่าใด ๆ สามารถเขียนการผูกข้อมูลเป็น `{ "$": "data.a.b" }` เพื่อดึงจากข้อมูลที่ส่งมาได้ ถ้าดึงไม่เจอจะแสดงเป็น "—" ส่วนการ์ดเครื่องมือไม่มีช่องทางข้อมูล ให้เขียนค่าลงไปตรง ๆ

**เลือกเวอร์ชันมุมมองก่อน**: ถ้าโหนดรากไม่ใส่ `v` หรือใส่ `v: 1` ระบบจะใช้คอมโพเนนต์ v1 และสไตล์ดั้งเดิม ถ้าต้องการคอนโทรลเพิ่มเติม คอมโพเนนต์โครงสร้าง หรือสไตล์แบบมีขอบเขต ให้ใส่ `v: 2` ที่โหนดราก ส่วน `dshGo.v` ในไฟล์รายการยังคงเป็น `1` แยกคนละส่วนกับเวอร์ชันมุมมอง

ตารางด้านล่างแสดงเฉพาะคอมโพเนนต์พื้นฐานของ v1 ส่วนรายการคอมโพเนนต์และฟิลด์ฉบับเต็มของ v2 ดูได้ใน `kit/schema/view.schema.json` ที่ติดมากับชุดคิท และดูคำอธิบายคอมโพเนนต์ใหม่ สไตล์ และฟอร์มได้ใน `docs/plugins/components.md`, `styles.md`, `inputs.md` ของคลังโค้ดแอป อย่าปฏิเสธ v2 เพียงเพราะคอมโพเนนต์ไม่อยู่ในตารางด้านล่าง เมื่อต้องรองรับแอปเวอร์ชันเก่าให้ลดระดับตาม `caps.components` / `adaptView` ของ SDK โดยยังคงฟิลด์ข้อความพื้นฐานอย่าง `text` ไว้

```json
{"v":2,"type":"stack","accent":"teal","children":[
  {"type":"text","text":"示例","style":{"size":"title","weight":"bold"}},
  {"type":"emptyState","title":"暂时没有内容"}
]}
```

| คอมโพเนนต์ | ฟิลด์ |
|---|---|
| `stack` / `row` | `children` (`row` จะขึ้นบรรทัดใหม่อัตโนมัติบนจอแคบ) โหนดรากใส่ `title` ได้ |
| `text` | `text`, `tone?: muted` |
| `metric` | `label` `value` `tone?: good\|warn\|bad\|info` `caption?` |
| `chart` | `kind: bar\|hbar\|line\|donut` `categories` `series: [{ name?, values }]` `unit?` `caption?` |
| `compare` | `items: [{ title, badge?, rows: [[ชื่อ, ค่า]] }]` (2–4 รายการ) |
| `steps` | `items: [{ label, status: done\|current\|todo\|failed, detail? }]` |
| `callout` | `text` `tone?: info\|good\|warn\|bad` |
| `list` | `items: [{ title, subtitle?, trailing?, icon?, tone?, action? }]` (≤ 50) |
| `keyValue` | `items: [[ชื่อ, ค่า], …]` หรือ `[{ label, value, tone? }]` หรือ `{ ชื่อ: ค่า }` (≤ 24) |
| `progress` | `value` `max?` (ค่าเริ่มต้น 100) `label?` `caption?` `tone?` |
| `table` | `columns: [ข้อความ \| { label, align? }]` (≤ 8) `rows: [[…]]` (≤ 50) |
| `actions` | `items: [{ label, action, icon?, style?: primary\|plain }]` (≤ 4, มี `primary` ได้ไม่เกินหนึ่งปุ่ม) |
| `options` | `id` `options: [{ label, value? }]` `multi?` `selected?` |
| `confirm` | `id` `confirmLabel?` `cancelLabel?` |
| `image` | `src`: `asset:icons/a.png` (ไฟล์ png / jpg / jpeg / webp / gif ภายในโฟลเดอร์ `assets` ของรายการประกาศ) หรือ `data:image/png;base64,…` (รองรับ jpeg / jpg / webp / gif ด้วย ความยาวสตริงทั้งหมด ≤ 65536 ตัวอักษร); `alt?` `aspect?` |

`action` เขียนเป็นสตริง action id หรือ `{ "id": "open", "args": { … } }` (`args` ≤ 1 KiB) เพดานขนาด: พาเนล 32 KiB / 120 คอมโพเนนต์ / ลึก 8 ชั้น, การ์ดเครื่องมือ 8 KiB / 40 คอมโพเนนต์ / ลึก 6 ชั้น โดยระยะที่ 0 การ์ดเครื่องมือยังกดไม่ได้

การ์ดเครื่องมือ:

```js
presentationMeta: (args, value) => {
  try {   // 抛错或返回 undefined / NaN 会让整次工具调用失败
    const text = JSON.stringify({ type: 'stack', title: `${value.city} · 今天`, children: [{ type: 'metric', label: '气温', value: `${value.temp}°` }] })
    return text.length < 8000 ? { 'dsh-go/view': JSON.parse(text) } : {}
  } catch { return {} }
},
```

## การเลือกไฟล์และรูปภาพ (NA v1.3, ไม่บังคับ)

ปลั๊กอินเปิดตัวเลือกไฟล์ของระบบได้เมื่อผู้ใช้กดปุ่ม สิ่งที่ผู้ใช้เลือกจะถูกส่งไปยังโฮสต์ปัจจุบัน และปลั๊กอินจะอ่านไบต์ผ่าน handle แบบใช้ครั้งเดียว โดยไม่ได้รับพาธไฟล์บนเครื่องมือถือ

- เพิ่ม `"capabilities": ["files"]` ในรายการประกาศ และเพิ่ม `"requires": ["files"]` ในปุ่มที่เรียกใช้ตัวเลือกไฟล์ ส่วนปุ่มเลือกไฟล์ในพาเนลให้แสดงเฉพาะเมื่อ `caps.features?.includes('files')` เป็นจริง ไม่อย่างนั้นให้แสดงข้อความอธิบายธรรมดาแทน
- เอฟเฟกต์: `effects.pickFile('selected', { maxFiles: 2 })` หรือ `effects.pickImage(...)` ถ้าไม่ใช้ SDK ให้คืน `{ type: 'pickFile', action: 'selected', maxFiles: 2 }` โดย `maxFiles` ค่าเริ่มต้นคือ 1 และรับเฉพาะช่วง 1–4
- callback จะถูกส่งไปที่ `actions[action]` ของพาเนลเดียวกัน หรือถอยกลับไปที่ `ctx.dshGo.on(รหัสการมีส่วนร่วม, handler)` ค่า `event.value` จะเป็น `{ status: 'selected', files: [{ handle, name, bytes, mediaType, access }] }`, `cancelled` หรือ `error`
- ภายใน callback ให้เรียก `ctx.dshGo.readPickedFile(handle)` เพื่ออ่านไบต์ (ได้เป็นสำเนาแยกต่างหาก) ตัว handle ใช้ได้เฉพาะใน callback ที่กำลังรอดำเนินการนี้เท่านั้น พอจบ callback หมดเวลา ถอนการติดตั้ง หรือหลุดการเชื่อมต่อก็จะอ่านไม่ได้อีก ห้ามเก็บ handle ไว้ใช้ทีหลัง และห้ามเอา `name` ไปต่อเป็นพาธไฟล์
- บนแอปที่รองรับพาเนลเนทีฟและเข้าถึงบริดจ์ที่เข้ากันได้ แม้ไม่ได้ต่อรอง `files` ก็ยังแสดงพาเนลที่ไม่ต้องเลือกไฟล์ได้ตามปกติ ส่วนการส่งต่อผ่าน DSH Remote ตอนนี้ยังไม่มีช่องทางบริดจ์เนทีฟ จึงใช้พาเนลเนทีฟไม่ได้ ส่วน `dshGo.v` ยังคงเป็น `1` ห้ามใส่เป็น `1.3`
- การเรียกเปิดตัวเลือกไฟล์ต้องเกิดจากท่าทางสัมผัสของผู้ใช้ (`userGesture`) เท่านั้น ห้ามสั่งทำงานเองในเบื้องหลัง

## Root ของโฮสต์และ Agent MCP ภายนอก (NA v1.4, ไม่บังคับ)

- เพิ่ม `"capabilities": ["host-root"]` ในรายการประกาศ และเพิ่ม `"requires": ["host-root"]` ให้ปุ่มที่ต้องใช้ความสามารถนี้ ถ้าไม่ได้ติดตั้งหรือไม่ได้ต่อรองความสามารถ แอปจะไม่แสดงปุ่มทางเข้าที่เกี่ยวข้อง
- เอฟเฟกต์: `effects.hostRoot('authorize' | 'terminal' | 'settings')` (คือ `{ type: 'hostRoot', op }`) ใช้ได้เฉพาะในผลลัพธ์ `invoke` แบบทันทีที่เกิดจากการกดชัดเจน (`userGesture: true`) เท่านั้น ห้ามใช้ใน `effect` แบบสแตติก ผลลัพธ์รอผล และ callback การเลือกไฟล์เด็ดขาด ส่วนฟิลด์ส่วนเกินจะถูกตัดทิ้ง
- การแชร์ stdio MCP ให้แบ็กเอนด์ Agent ภายนอก: เรียก `ctx.dshGo.mcpServer(id, { name, args, command?, capability?, available? })` ภายใน `ctx.inject(['dshGo'], ...)` โดย `args[0]` ต้องชี้ไปยังไฟล์จริงภายในโฟลเดอร์แพ็กเกจเท่านั้น, `command` ละไว้ได้หรือต้องเป็น `process.execPath` เท่านั้น, ห้ามใช้ชื่อสงวน (`phone` / `peers` / `dsh` / `ask_dsh` / `dsh-go`), **ห้ามส่ง `env` เด็ดขาด** และระบบจะบังคับ `trusted: false` เสมอ วงจรชีวิตจะถูกยกเลิกการลงทะเบียนอัตโนมัติเมื่อปลั๊กอินถูกถอนการติดตั้ง ปิดใช้งาน หรือโหลดใหม่

## สล็อตเพิ่มเติม หลายแบ็กเอนด์ ฮุก สตอเรจ ธีม และแคนวาสออฟไลน์ (NA v1.5, ไม่บังคับ)

`dshGo.v` ยังคงเป็น `1` ความสามารถใหม่ทั้งหมดจะลดระดับอัตโนมัติตามการต่อรอง แอปเวอร์ชันเก่าจะข้ามพื้นผิวและความสามารถที่ไม่รู้จักไปเอง

- **สล็อตแบบประกาศเพิ่มใหม่**:
  - การตั้งค่าและการนำทาง: `settings.items` (กลุ่มที่ควบคุมไว้: `ai|appearance|general|phone|host|plugins`, คอนโทรล: `toggle|select|action|panel`, ใช้คู่กับ `ctx.dshGo.settings(dataFn)`), `chat.header.actions` (บังคับ `icon`, ≤ 1), `emptyState.starters` (≤ 2), `quickPanel.entries` (≤ 2), `drawer.shortcuts` (≤ 1), `drawer.sessionBadge` (≤ 1, ใช้คู่กับ `ctx.dshGo.sessionBadge(id, dataFn)`), `overview.cards` (≤ 1, ≤ 16 KiB, ใช้คู่กับ `ctx.dshGo.overviewCard`)
  - เวิร์กเบนช์และช่องรับข้อมูล: `files.actions` / `artifacts.actions` (กรองตาม `extensions` ได้), `diff.actions` (ใช้คู่กับ `wants: ["diff"]` ได้), `terminal.toolbar`, `composer.commands` (คำสั่ง `/cmd` กำหนดเอง เลี่ยงชื่อสงวนในตัว), `composer.mentions` (`@prefix` กำหนดเอง ใช้คู่กับ `ctx.dshGo.mention(id, fn)`), `message.fences` (เรนเดอร์ code fence กำหนดเองเป็นมุมมอง v2 ใช้คู่กับ `ctx.dshGo.fence(id, fn)`), `composer.docks` (มุมมองแบบพับเก็บได้ ≤ 12 KiB ใช้คู่กับ `ctx.dshGo.dock`)
- **ตัวกรองหลายแบ็กเอนด์**: สล็อตโต้ตอบทั้งหมดรองรับฟิลด์เสริม `backends` (เช่น `["dsh"]`, `["external"]`, `["*"]` หรืออาร์เรย์รหัสแบ็กเอนด์เฉพาะอย่าง `["claude"]`) ถ้าละไว้ค่าเริ่มต้นจะแสดงเฉพาะบนแบ็กเอนด์ `dsh`
- **Effects เพิ่มเติม**:
  - `effects.open(page, params)`: หน้าใน whitelist รองรับ `params` แบบมีโครงสร้าง (`terminal` มี `cwd`/`initialInput` และห้ามมีอักขระขึ้นบรรทัดใหม่/control char, `session` มี `sessionId`/`messageId`, รวมถึง `session-detail`, `files`/`artifacts`, `settings`, `panel:<id>`, `canvas:<id>`) ต้องต่อรอง `open-params` ก่อน
  - `effects.attach(src, name, mediaType?)`: ต้องประกาศความสามารถ `"attach"` เพื่อแนบไฟล์รอส่ง (`asset:<path>` หรือ `stage:<token>` แบบใช้ครั้งเดียวที่สร้างจาก `ctx.dshGo.stageAttachment({ name, body, mediaType })`) ไม่มีวันส่งให้อัตโนมัติ
  - `effects.prompt({ action, title, fields, description?, submitLabel? })`: ต้องเกิดจากการกดชัดเจนและต่อรอง `prompt` ก่อน เก็บข้อมูล 1–3 ฟิลด์ (`text|number|toggle|select`) แล้วส่งต่อผ่าน `invoke` ที่มี `promptId` ห้ามซ้อนป๊อปอัป
- **ฮุกวงจรชีวิตและสตอเรจส่วนตัว**:
  - เหตุการณ์อะซิงโครนัสแบบอ่านอย่างเดียว: ประกาศ `"hooks"` แล้วสมัครรับผ่าน `ctx.dshGo.onEvent('session.opened' | 'turn.completed' | 'agent.toolDone' | 'app.foreground', fn)` ความล้มเหลวจะถูกแยกเก็บและนับเข้าวงจรตัดการทำงาน (circuit breaker)
  - ดักก่อนส่งข้อความ: ประกาศ `"before-send"` และต้องได้รับอนุญาตจากผู้ใช้โดยตรงก่อน จากนั้นใช้ `ctx.dshGo.onBeforeSend(fn)` คืน `{ allow, modifiedText?, warning?, confirmPrompt? }` มี timeout แข็งที่ 300 ms แบบ fail-open และห้ามแก้ข้อความธรรมดาให้กลายเป็นคำสั่ง slash `/`
  - KV ส่วนตัวขนาดเบา: `ctx.dshGo.storage` มีคำสั่ง `get/set/delete/list/clear` สองระดับคือระดับโกลบอลและ `.session(sessionId)` (โควตา 1 MiB ต่อปลั๊กอิน แยกพื้นที่ทางกายภาพจาก `plugin-config` และล้างข้อมูลอัตโนมัติเมื่อถอนการติดตั้งหรือลบเซสชัน)
- **ธีมแบบประกาศและแคนวาสออฟไลน์**:
  - `contributes.themes` (≤ 2): แพ็กเกจธีมล้วนระดับ Token แบบไม่ต้องเขียนโค้ด (`extends`, `seed`, ชุดสี 48 คีย์สำหรับ `light`/`dark`, `surface`, `bubble`) ไม่ต้องใช้ไฟล์ JS หรือแอสเซ็ต
  - `contributes.canvases` (≤ 2): ต้องประกาศความสามารถ `"canvas"` ระบุโฟลเดอร์ย่อยสแตติกในแพ็กเกจ `root` และไฟล์เริ่มต้น `.html` `entry` (≤ 50 ไฟล์, ไฟล์ละ ≤ 2 MiB, รวม ≤ 4 MiB, ห้ามต่อเน็ตภายนอกและห้าม `eval` แนะนำให้ใส่ `fallbackPanel` เผื่อไคลเอนต์ที่ไม่รองรับแคนวาส) สื่อสารข้อมูลและ action ระหว่างกันได้ผ่าน `ctx.dshGo.canvas(id, { data, actions })`

## เสียงและซับไตเติล (v1.2, ไม่บังคับ)

เพิ่ม `"capabilities": ["audio", "voice", "micro", "overlay"]` ในรายการประกาศ (ใช้ตัวไหนค่อยใส่ตัวนั้น) และเพิ่ม `media: [{ id }]`, `micro: [{ id }]`, `overlays: [{ id, channel }]` ใน `contributes` (แต่ละชนิด ≤ 2 และ `id` ห้ามซ้ำกับการมีส่วนร่วมอื่น) ส่วนปุ่มที่ต้องใช้เสียงให้เพิ่ม `"requires": ["audio"]`

```js
ctx.dshGo.on('read', (scope) => [   // 同一 instance：App 当作一个会话
  { type: 'audio', op: 'play', instance: 'reading', src: 'media:speech', key: 'k1' },
  { type: 'voice', op: 'start', instance: 'reading' },
  { type: 'overlay', op: 'show', instance: 'reading', id: 'subtitle' },
])
ctx.dshGo.media('speech', async (scope, { key, signal }) => ({ body: wavBuffer, contentType: 'audio/wav' }))   // 整段，≤ 16 MiB，30 秒内
ctx.dshGo.micro('caption', { data: (scope, emit) => { emit({ text: '读到这里', progress: 0.3 }); return () => {} } })   // 只能 { text ≤ 240 字, progress 0–1 }
ctx.dshGo.onCapability((scope, { event }) => {})   // audio.ended / voice.speechStart / …；返回值不执行
```

งานช้าอย่าง TTS ให้วางไว้ใน `media` ห้ามเอาไปไว้ใน `on` ตัวแอปจะจัดการให้เอง: หยุดเล่นทันทีเมื่อผู้ใช้เริ่มพูดแล้วค่อยแจ้งเตือน ขอสิทธิ์ฟังเสียงจากผู้ใช้ ทำงานเฉพาะตอนอยู่เบื้องหน้า และหยุดฟังพร้อมปิดซับไตเติลอัตโนมัติเมื่อเสียงจบ ถ้ายังไม่มี TTS ก็สร้างเสียงชั่วคราวแทนได้เหมือนใน `examples/plugins/dsh-go-example-readaloud`

## กติกา

- v1 คงสไตล์เดิมไว้ ส่วน v2 ใช้สี ขนาดตัวอักษรเชิงความหมาย น้ำหนักฟอนต์ spans และสไตล์คอนเทนเนอร์ตามที่ระบุในเอกสารได้ ห้ามเขียน CSS ตามใจชอบ ไฟล์ฟอนต์ ขนาดพิกเซลตายตัว ความโปร่งใส ไล่เฉดสี หรือพารามิเตอร์แอนิเมชัน ส่วนขนาดเรขาคณิตจริง สีที่อ่านชัด และขอบเขตเนื้อหายังเป็นหน้าที่ของแอปในการตัดสินใจ
- ข้อความบน UI ให้สั้นกระชับ ใช้เครื่องหมายวรรคตอนที่สะอาด ข้อความ error ต้องอ่านเข้าใจง่ายเหมือนคนพูด ไม่โยน exception ภาษาอังกฤษให้ผู้ใช้เห็น
- ห้ามใส่ API Key หรือ Token ลงในมุมมอง รายการประกาศ หรือโค้ด ส่วนข้อความคลิปบอร์ด / ข้อความแชทที่อ่านมา ให้ใช้เฉพาะการแตะครั้งนั้นเท่านั้น
- ห้ามทำอะไรที่มี side effect ตอนที่ผู้ใช้ยังไม่ได้แตะ และ `insert` ต้องไม่มีวันกดส่งเองเด็ดขาด
- เขียนฟิลด์ตาม schema และแค็ตตาล็อกคอมโพเนนต์ของเวอร์ชันมุมมองที่เลือก แล้วตรวจสอบด้วยตัวเช็กที่ติดมาให้ อย่าแต่งฟิลด์ที่ระบบไม่รองรับขึ้นมาเอง ดูคู่มือฉบับเต็มได้ใน `docs/plugins/` ของคลังโค้ดแอป
