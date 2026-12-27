# สล็อต

นอกจากการ์ดเครื่องมือแล้ว ปลั๊กอินยังไปโผล่ในตำแหน่งเนทีฟของ DSH Go ได้อีก 4 จุด โดยประกาศตำแหน่งผ่านแมนิเฟสต์ `dshGo` ใน `package.json` ส่วนเนื้อหาจะส่งมาจากฝั่งโฮสต์ (โค้ด Node ของปลั๊กอินที่รันในเอนจิน) ผ่าน `ctx.dshGo` อ่านสเปกเต็มได้ที่ `docs/design/native-plugins-protocol.md`

| สล็อต (surface) | ตำแหน่งเนทีฟ | ฟิลด์ของรายการ | ต่อปลั๊กอิน | ขีดจำกัดข้อความ | เมื่อแตะ |
|---|---|---|---|---|---|
| `composer.actions` | แถวแคปซูลเหนือช่องพิมพ์ ใช้แถวเดียวกับแคปซูลจาก `ui.json` ของผู้ใช้ | `id`, `label`, `icon?`, `effect?` | 2 | `label` 10 ตัวอักษร | ถ้ามี `effect` → แอปรันเองเลย ถ้าไม่มี → invoke `on(id)` |
| `message.actions` | เมนูข้อความของฝั่งผู้ช่วยและผู้ใช้ รวมถึงแถบเครื่องมือเลือกข้อความในแชท จัดกลุ่มตามปลั๊กอินใต้ `title` | เหมือนด้านบน | 2 | `label` 12 ตัวอักษร | เหมือนด้านบน |
| `composer.strip` | แถบ 1 บรรทัดเหนือช่องพิมพ์ จะหลบให้ระหว่างกำลังสร้างคำตอบ ถ้ามีหลายปลั๊กอินจะสลับกันแสดง | `id`, `icon?`, `text?`, `panel?` | 1 | `text` 24 ตัวอักษร | ถ้ามี `panel` → เปิดพาเนลนั้น ถ้าไม่มี → invoke `on(id)` |
| `panels` | รายละเอียดแชท › ปลั๊กอิน, ฟีเจอร์ทั้งหมด, พาเนลในหน้าแชท | `id`, `title`, `icon?`, `placement?`, `view?` | 4 | `title` 16 ตัวอักษร | ปุ่ม แถว ตัวเลือกในวิว → invoke |

การ์ดเครื่องมือ (`presentationMeta`) ไม่ใช้สล็อตและไม่ต้องเขียนแมนิเฟสต์ ดูวิธีทำใน [เริ่มต้นอย่างเร็ว](quickstart.md)

## แมนิเฟสต์

```jsonc
// package.json
"dshGo": {
  "v": 1,
  "title": { "zh": "快捷", "en": "Quick" },
  "icon": "bolt",
  "wants": ["clipboard", "message"],
  "contributes": {
    "composer.actions": [
      { "id": "summarize", "label": { "zh": "总结", "en": "Summarize" }, "icon": "summary",
        "effect": { "type": "insert", "text": "Summarize the chat above in three points." } },
      { "id": "translate", "label": { "zh": "译成英文", "en": "To English" }, "icon": "translate" }
    ],
    "message.actions": [{ "id": "copy-md", "label": { "zh": "复制为 Markdown", "en": "Copy as MD" }, "icon": "document" }],
    "composer.strip":   [{ "id": "today", "icon": "chart", "panel": "usage" }],
    "panels":           [{ "id": "usage", "title": { "zh": "用量", "en": "Usage" }, "icon": "chart", "placement": ["session.tab", "features"] }]
  }
}
```

| ฟิลด์ | บังคับ | กฎ |
|---|---|---|
| `v` | ใช่ | `1` |
| `minApp` | ไม่ | `"x.y.z"` ถ้าเปิดบนแอปเวอร์ชันเก่ากว่า ส่วนเนทีฟจะไม่แสดง |
| `title` | ไม่ | ชื่อที่แสดง ≤ 24 ตัวอักษร ถ้าไม่ใส่จะใช้ชื่อแพ็กเกจ |
| `icon` | ไม่ | ชื่อไอคอน (ดูรายการด้านล่าง) ถ้าใส่ชื่อที่ระบบไม่รู้จักจะวาดเป็นไอคอนทั่วไป |
| `wants` | ไม่ | ข้อมูลที่แนบไปตอนแตะ: `draft` (ข้อความในช่องพิมพ์) และ `clipboard` — ใช้ได้เฉพาะ `composer.actions` กับ `composer.tools` ส่วน `message` (ข้อความเป้าหมายของฝั่งผู้ช่วยหรือผู้ใช้ หรือข้อความที่ไฮไลต์ไว้เมื่อกดจากแถบเครื่องมือเลือกข้อความ) — ใช้ได้เฉพาะ `message.actions` แอปจะขออนุญาตผู้ใช้ 1 ครั้งก่อนการแตะครั้งแรก |
| `assets` | ไม่ | โฟลเดอร์รูปภาพ (เทียบกับโฟลเดอร์แพ็กเกจ) สำหรับใช้ในคอมโพเนนต์ `image` |
| `contributes` | ใช่ | แมปจากชื่อสล็อต → อาเรย์รายการ |

- ฟิลด์ข้อความ (`title`, `label`, `text`) ใส่เป็นสตริงธรรมดา หรือ `{ "zh": "…", "en": "…" }` ก็ได้ แอปจะเลือกตามภาษาของแอปตามลำดับ: แท็กตรงเป๊ะ → รหัสภาษา → `en` → `zh` → รายการแรก
- `id`: `^[A-Za-z0-9][A-Za-z0-9_.-]{0,39}$` และ **ต้องไม่ซ้ำกันข้ามทุกสล็อตภายในปลั๊กอินเดียวกัน**
- ขนาดทั้งก้อน `dshGo` ต้อง ≤ 16 KiB
- ถ้ารายการไหนเขียนผิด แอปจะตัดทิ้งแค่รายการนั้น รายการอื่นทำงานต่อตามปกติ ดูจุดที่ผิดได้ในหน้ารายละเอียดปลั๊กอิน ("UI เนทีฟ") หรือรัน `check`

ชื่อไอคอน (162 ชื่อ ใช้ชุดเดียวกันทั้งในแมนิเฟสต์และในวิว): bolt star sparkle heart flag bookmark pin bell clock alarm calendar todo note document folder search code terminal globe chart lightbulb book puzzle robot chat mail translate image camera mic link summary wrench bug travel school home play refresh archive team wallet palette coin money speaker read copy quote share edit write save paste add remove delete clear fork regenerate reply select-text qr download downloads external info warning check done success error question pending running tip list table panel sidebar menu more expand collapse file folder-open workspace storage pdf zip slides article text diff gallery audio music video video-file play-video pause stop replay generate-image generate-video diagram plugin bot agent skill model tool workflow goal plan job automation command trajectory web web-search browser history time today timezone schedule repeat reminder user account group chats mention invite announcement reaction poll notification send community forum feedback wechat qq telegram discord phone computer cloud server power restart retry theme color text-size pet featured badge favorite settings

## ฝั่งโฮสต์: `ctx.dshGo`

```js
export function apply(ctx) {
  ctx.inject(['dshGo'], (ctx) => {          // runs only on hosts with the dsh-go bridge
    ctx.dshGo.on('translate', (scope, event) => ({ insert: `Translate into English:\n\n${scope.clipboard}` }))
    ctx.dshGo.strip('today', (scope, emit, caps) => watch(() => emit({ text: label(caps.locale) })))
    ctx.dshGo.panel('usage', {
      view: (scope, caps) => usageView(scope, caps),
      data: (scope, emit, caps) => watch(() => emit(usageData(scope))),
      actions: { copy: (scope, event) => ({ copy: summary(), toast: 'Copied' }) },
    })
  })
}
```

**ต้องเขียน `['dshGo']` เท่านั้น ห้ามเขียน `['dshGo?']`** และห้ามใส่ `dshGo` ไว้ใน `inject` ระดับบนสุดของปลั๊กอิน เพราะแบบแรก callback จะไม่เคยรันเลย ส่วนแบบหลังจะทำให้ปลั๊กอินทั้งตัวสตาร์ตไม่ขึ้นบนโฮสต์ที่ไม่มีบริดจ์

| เมธอด | ใช้ทำอะไร |
|---|---|
| `on(id, handler)` | รับการแตะจากแคปซูล เมนู หรือแถบสถานะ `handler(scope, event)` คืนค่าเอฟเฟกต์ ถ้าเป็นงานช้าให้คืนผลลัพธ์แบบเลื่อนส่ง ([แอ็กชันและเอฟเฟกต์](actions.md)) |
| `strip(id, dataFn)` | เนื้อหาของแถบสถานะ โดย `dataFn(scope, emit, caps)` เรียก `emit({ text, icon?, tone? })` และคืนฟังก์ชันยกเลิก |
| `panel(id, { view, data?, actions? })` | พาเนล โดย `view` เป็นวิวตรง ๆ หรือ `(scope, caps) => view`, `data(scope, emit, caps)` ส่งข้อมูลเข้าไป และ `actions` จัดการการแตะในวิว |
| `turnNote(id, dataFn)` | โน้ตท้ายรอบ โดย `dataFn(scope, emit, caps)` เรียก `emit({ [turn]: { text, tone? } })` และคืนฟังก์ชันยกเลิก ดูเพิ่มใน [ตำแหน่งใหม่ที่เพิ่มเข้ามา](#ตำแหน่งใหม่ที่เพิ่มเข้ามา) |
| `refresh(id, scope?)` | แจ้งเมื่อโครงสร้างวิวของพาเนลเปลี่ยนเพื่อให้แอปมาดึงใหม่ ส่วนแถบสถานะและโน้ตท้ายรอบไม่มีวิว แค่เรียก `emit` ต่อได้เลย |

**อาร์กิวเมนต์ของ callback**

| ชื่อ | เนื้อหา |
|---|---|
| `scope` | `{ sessionId?, turnId?, messageId?, callId? }` ตอนแตะจะแนบ `draft` / `clipboard` / `message` มาให้ด้วย (เมื่อประกาศใน `wants`, ผู้ใช้อนุญาต และตรงสล็อต) |
| `caps` | ฟังก์ชันวิวได้รับ `{ protocol, app, locale, surfaces, components }` เพื่อบอกว่าแอปวาดอะไรได้บ้างและใช้ภาษาอะไร ส่วนฟังก์ชันข้อมูลได้รับ `{ protocol, locale }` เอาไว้แปลข้อความที่ส่งออกไป |
| `event` | `{ surface, id, action?, value?, locale }` สำหรับการแตะในพาเนล: `action` คือ action id ของวิว, `value` คือ `args` ของมัน ถ้าเป็น `options` → `{ value }` / `{ values }` และ `confirm` → `{ confirmed }` |
| `emit(data)` | ส่งข้อมูล **ทั้งก้อน** เสมอ (อ็อบเจกต์หรือ `null`) บริดจ์จะคำนวณ diff, คุมอัตราที่ 4 Hz และจำกัดขนาด 32 KiB ให้เอง ค่า `null` ในข้อมูลหมายถึงไม่มีค่านั้น |

ถ้า callback โยน error, หมดเวลา (3 วินาที) หรือคืนค่าผิดรูปแบบ บริดจ์จะดักจับไว้แล้วนับเป็นการละเมิด 1 ครั้ง ถ้านับติดกันครบ 5 ครั้ง ปลั๊กอินจะลดระดับไปใช้เวอร์ชันเว็บจนกว่าจะโหลดใหม่

## เลือกใช้สล็อตไหนดี

| สิ่งที่อยากทำ | สิ่งที่ควรใช้ |
|---|---|
| ใส่ประโยคตายตัวลงในช่องพิมพ์ | `composer.actions` + `effect` แบบสแตติก ไม่ต้องเขียนโค้ดฝั่งโฮสต์ |
| แปลงข้อความจากคลิปบอร์ดหรือข้อความในช่องพิมพ์ | `composer.actions` + `wants` + `on(id)` |
| จัดการข้อความหรือส่วนที่ไฮไลต์ เช่น คัดลอก เก็บเข้าคลัง ส่งต่อไปที่อื่น | `message.actions` + `wants: ["message"]` |
| ตัวเลขที่อยากให้เห็นตลอดเวลา เช่น ยอดใช้งาน ยอดคงเหลือ บริบท | `composer.strip` + `strip(id)` แล้วกดเปิดไปที่ `panel` |
| หน้าข้อมูลเต็มรูปแบบที่มีกราฟ รายละเอียด รายการ และปุ่ม | `panels` + `panel(id)` |
| แสดงผลลัพธ์เครื่องมือเป็นการ์ด | การ์ดเครื่องมือ ไม่ต้องใช้สล็อต |

## ตำแหน่งวางพาเนล

| `placement` | ตำแหน่งที่แสดง | `scope` |
|---|---|---|
| `session.tab` (ค่าเริ่มต้น) | รายละเอียดแชท › ปลั๊กอิน | มี `sessionId` |
| `features` | ฟีเจอร์ทั้งหมด | ว่าง |
| `chat.panel` | ชีตปลั๊กอินของหน้าแชท เปิดจากแคปซูลตัวสุดท้ายเหนือช่องพิมพ์ โดยพาเนลเนทีฟจะเรียงขึ้นก่อนตามชื่อปลั๊กอิน ตามด้วยส่วนหน้าแชทของปลั๊กอินเว็บ (ดู [พาเนลเว็บ](web-panels.md#ชีตปลั๊กอินในหน้าแชท)) | มี `sessionId` |
| `plugin` | หน้ารายละเอียดปลั๊กอิน อยู่ใต้การตั้งค่าและสวิตช์ ต้องใช้แอปเวอร์ชันใหม่ ถ้าเปิดบนแอปเก่า พาเนลที่วางเฉพาะตรงนี้จะถอยไปแสดงในรายละเอียดแชทแทน | ว่าง |

**รูปแบบการเปิด:** ถ้าใส่ `"presentation": "sheet"` เมื่อเปิดจากแถบสถานะ, `open: "panel:<id>"` หรือ `composer.tools` แอปจะเด้งขึ้นมาเป็นชีตโดยไม่ต้องออกจากหน้าเดิม ค่าเริ่มต้นคือเปิดหน้าใหม่ทับเข้าไป แอปเวอร์ชันเก่าจะข้ามฟิลด์นี้แล้วเปิดหน้าใหม่ตามปกติ

พาเนลเดียววางไว้หลายที่ได้ ให้แยกแยะตำแหน่งในฟังก์ชันวิวจาก `scope.sessionId` (ทั้ง `session.tab` และ `chat.panel` จะส่งค่านี้มาให้) แคปซูล "ปลั๊กอิน" จะโผล่ขึ้นมาเฉพาะตอนที่แชทนั้นมีรายการให้เปิดในชีต และไม่กินโควต้าแคปซูล 8 ตัว

## ตำแหน่งใหม่ที่เพิ่มเข้ามา

ตำแหน่งกลุ่มนี้ต้องใช้แอปเวอร์ชันใหม่ เช็กก่อนได้ด้วย `hasSurface(caps, 'composer.tools')` ถ้าแอปยังไม่รองรับ ตำแหน่งพวกนี้ก็จะไม่แสดง ส่วนที่เหลือยังทำงานตามเดิม

| สล็อต | ตำแหน่งที่แสดง | ฟิลด์ของรายการ | ต่อปลั๊กอิน | ข้อความ | เมื่อแตะ |
|---|---|---|---|---|---|
| `composer.tools` | พาเนลเครื่องหมายบวกของช่องพิมพ์ อยู่บนกริดเดียวกับไทล์ไฟล์แนบ | `id`, `label`, `icon?`, `effect?`, `panel?`, `requires?` | 2 (ทั้งพาเนลแสดงสูงสุด 8 รายการ) | `label` 8 ตัวอักษร | ถ้ามี `panel` หรือ `effect` แอปรันเองเลย ถ้าไม่มีทั้งคู่จึง invoke `on(id)` ห้ามใส่ทั้ง `panel` และ `effect` พร้อมกัน |
| `session.actions` | แถวคำสั่งในหน้าข้อมูลของแถบด้านข้าง (แสดงชื่อปลั๊กอินทางขวา) และเมนูกดค้าง/คลิกขวาในลิ้นชักหรือแถบรายชื่อเซสชัน (รวมเซสชันที่ไม่ได้เปิดอยู่ด้วย) | `id`, `label`, `icon?`, `effect?`, `requires?` | 2 | `label` 12 ตัวอักษร | เหมือนแคปซูล โดย `scope` จะมี `sessionId` ของเซสชันเป้าหมาย |
| `turn.note` | ท้ายเชิงอรรถของแต่ละรอบสนทนา | `id` | 1 (หนึ่งรอบแสดงสูงสุด 2 ปลั๊กอิน) | ชุดละ 16 ตัวอักษร | แตะไม่ได้ การแตะเชิงอรรถยังคงเปิดดู trajectory ตามเดิม |

```jsonc
"contributes": {
  "panels": [{ "id": "stickers", "title": "Stickers", "placement": ["chat.panel"], "presentation": "sheet" }],
  "composer.tools": [{ "id": "open-stickers", "label": "Stickers", "icon": "image", "panel": "stickers" }],
  "session.actions": [{ "id": "export", "label": "Export notes", "icon": "archive" }],
  "turn.note": [{ "id": "cost" }]
}
```

**โน้ตท้ายรอบ** ส่งมาจาก `turnNote(id, dataFn)` ฝั่งโฮสต์ แชทหนึ่งจะมี 1 subscription และการส่งข้อมูลแต่ละรอบจะต้องส่งครบทุกรอบสนทนาที่จะแสดง โดยใช้หมายเลขรอบเป็นคีย์:

```js
ctx.dshGo.turnNote('cost', (scope, emit) => watchCosts(scope.sessionId, (costs) =>
  emit(Object.fromEntries(costs.map((c) => [c.turn, { text: `¥${c.yuan.toFixed(2)}` }])))))
```

- ส่งได้สูงสุด 64 รอบต่อครั้ง ถ้าเกินจะเก็บเฉพาะรอบล่าสุด ข้อความที่ยาวเกิน 16 ตัวอักษรจะตัดทิ้ง และรายการที่ผิดรูปแบบจะคัดออก
- ถ้าพื้นที่เชิงอรรถไม่พอ โน้ตท้ายรอบจะหายไปก่อน โดยระยะเวลา จำนวนขั้นตอน และค่าใช้จ่ายจะได้สิทธิ์แสดงก่อน
- `tone` กำหนดสีของโน้ตนั้นแยกทีละปลั๊กอิน ถ้าไม่ระบุจะใช้สีเดียวกับเชิงอรรถ
- ปลั๊กอินที่ไม่ได้ประกาศ `turn.note` จะไม่สร้าง subscription ใด ๆ แชทหนึ่งจะติดตามเฉพาะปลั๊กอิน 8 ตัวแรกที่เปิดโน้ตท้ายรอบไว้ ตัวที่อยู่ถัดไปจะไม่แสดง
- บริดจ์รุ่นเก่าไม่มี `turnNote` ถ้าเรียกใช้ตรง ๆ จะทำให้การลงทะเบียนที่อยู่ด้านหลังหยุดทั้งหมด เพื่อความเข้ากันได้ให้เช็กก่อนด้วย `if (typeof ctx.dshGo.turnNote === 'function')`

## พาเนลแบบสแตติก

ถ้าไม่อยากเขียนโค้ดฝั่งโฮสต์ ก็ชี้ไฟล์วิวไว้ในแมนิเฟสต์ได้เลย เช่น `{ "id": "help", "title": "Help", "view": "./views/help.json" }` ต้องเป็น JSON แบบเข้มงวด ขนาด ≤ 32 KiB ตามรูปแบบ [คอมโพเนนต์](components.md) แต่ถ้าฝั่งโฮสต์ลงทะเบียน `panel(id)` ไว้ ตัวที่ลงทะเบียนจะได้สิทธิ์เหนือไฟล์สแตติก
