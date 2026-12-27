# สารบัญคอมโพเนนต์

วิวของปลั๊กอินคือต้นไม้คอมโพเนนต์แบบ JSON ที่แต่ละโหนดอยู่ในรูป `{ "type": name, …properties }` ใน v1 มีทั้งหมด 16 ตัว โดย 10 ตัวแรกเหมือนกับการ์ด `dsh-ui` ของโมเดล ส่วน 6 ตัวหลังมีเฉพาะในปลั๊กอิน พอเป็น v2 ก็เพิ่มเข้ามาอีก 26 ตัว (ช่องรับข้อมูล โครงสร้างหน้า สถานะว่าง และแกลเลอรี) เอกสารข้อกำหนด: [`docs/design/native-plugins-views.md`](../../design/native-plugins-views.md) และสคีมาสำหรับเครื่องอ่าน: [`sdk/plugin-kit/schema/view.schema.json`](../../../sdk/plugin-kit/schema/view.schema.json)

ภาพตัวอย่างด้านล่างมาจากชุด golden test ของแอป (โหมดสว่างและมืด ความกว้าง 390) ซึ่งเรนเดอร์ด้วยโค้ดชุดเดียวกับที่รันบนมือถือจริง

## สไตล์ v2

ใส่ `v: 2` ไว้ที่ root เพื่อใช้งานขนาดฟอนต์เชิงความหมาย น้ำหนักตัวอักษร ข้อความแบบ span และสีที่อ่านง่าย รวมถึงรูปแบบการ์ด ระยะห่าง การจัดแนว และคอลัมน์แบบกำหนดสัดส่วน ดูไวยากรณ์ งบประมาณ และความเข้ากันได้ที่[สไตล์](styles.md) ถ้าไม่ระบุเวอร์ชัน ระบบจะเรนเดอร์แบบ v1 ตามเดิม

## เลย์เอาต์และข้อความ

| คอมโพเนนต์ | พร็อพเพอร์ตี้ | หมายเหตุ |
|---|---|---|
| `stack` | `children`: อาเรย์คอมโพเนนต์ | เรียงแนวตั้ง โหนด root ใส่ `title` (ข้อความสรุปตอนการ์ดเครื่องมือพับอยู่) และ `v: 1` หรือ `v: 2` เพิ่มได้ |
| `row` | `children` | เรียงแนวนอน คำนวณขนาดคอลัมน์ตามลูกที่กว้างที่สุด ขึ้นบรรทัดใหม่อัตโนมัติบนจอแคบ และจัดแนวคอลัมน์ให้ตรงกัน |
| `text` | `text`; `tone?: muted` | ย่อหน้า วิวของปลั๊กอินรองรับย่อหน้า การขึ้นบรรทัดใหม่ `**ตัวหนา**` และ `` `โค้ด` `` ส่วนลิงก์จะแสดงเป็นข้อความธรรมดา |
| `callout` | `text`; `tone?: info\|good\|warn\|bad` | แถบแจ้งเตือน |
| `steps` | `items: [{ label, status: done\|current\|todo\|failed, detail? }]` (≤ 12) | ขั้นตอนการทำงาน ใส่เป็นสตริงตรง ๆ ได้ (นับเป็น `todo`) |
| `compare` | `items: [{ title, badge?, rows: [[name, value]] }]` (2–4 รายการ, รายการละ ≤ 8 แถว) | การ์ดเปรียบเทียบเรียงซ้อนแนวตั้ง โดย `rows` เขียนเป็นอ็อบเจกต์ `{ name: value }` ก็ได้ |

| โหมดสว่าง | โหมดมืด |
|---|---|
| ![text, steps, callout, compare (light)](../../../app/test/chat/dsh_ui/goldens/dsh_ui_content_light.png) | ![text, steps, callout, compare (dark)](../../../app/test/chat/dsh_ui/goldens/dsh_ui_content_dark.png) |

## ตัวเลขและกราฟ

| คอมโพเนนต์ | พร็อพเพอร์ตี้ | หมายเหตุ |
|---|---|---|
| `metric` | `label`, `value`; `tone?: good\|warn\|bad\|info`; `caption?` | ตัวเลขสำคัญหนึ่งค่า ใส่ลูกน้ำหลักพันอัตโนมัติตั้งแต่ 10,000 ขึ้นไป ย่อขนาดหน่วยลง และใช้ตัวเลขความกว้างเท่ากัน (tabular digits) |
| `chart` | `kind: bar\|hbar\|line\|donut`; `categories`; `series: [{ name?, values }]`; `unit?`; `caption?` | ≤ 60 จุด, ≤ 6 ชุดข้อมูล กราฟโดนัทวาดเฉพาะชุดแรก ค่า `null` จะเว้นช่องว่างไว้ |
| `progress` | `value`; `max?` (ค่าเริ่มต้น 100); `label?`; `caption?`; `tone?` | แถบความคืบหน้า ถ้าไม่ใส่ `caption` จะแสดงเป็นเปอร์เซ็นต์ให้เอง |

| โหมดสว่าง | โหมดมืด |
|---|---|
| ![metric, chart (light)](../../../app/test/chat/dsh_ui/goldens/dsh_ui_display_light.png) | ![metric, chart (dark)](../../../app/test/chat/dsh_ui/goldens/dsh_ui_display_dark.png) |

## 6 คอมโพเนนต์เฉพาะปลั๊กอิน

| คอมโพเนนต์ | พร็อพเพอร์ตี้ | ขีดจำกัด | หมายเหตุ |
|---|---|---|---|
| `list` | `items: [{ title, subtitle?, trailing?, icon?, tone?, action? }]` | 50 แถว | รายการแบบแถว `trailing` คือค่าด้านท้ายแถว แถวที่มี `action` จะแตะได้และมีลูกศรชี้ขวา |
| `keyValue` | `items: [[name, value]]`, `[{ label, value, tone? }]` หรือ `{ name: value }` | 24 รายการ | แสดงแบบ "ชื่อ …… ค่า" จัดค่าชิดขวาด้วยตัวเลขความกว้างเท่ากัน |
| `progress` | ดูด้านบน | — | — |
| `table` | `columns: [text \| { label, align?: start\|end }]`; `rows: [[cell]]` | 8 คอลัมน์, 50 แถว | คอลัมน์ที่เป็นตัวเลขล้วนจะชิดขวาอัตโนมัติ เลื่อนแนวนอนได้เมื่อตารางกว้างเกินจอ |
| `actions` | `items: [{ label, action, icon?, style?: primary\|plain }]` | 4 ปุ่ม, `primary` ได้ไม่เกิน 1 | 1–2 ปุ่มวางข้างกันเท่ากัน 3–4 ปุ่มเรียงแนวตั้ง |
| `image` | `src`; `alt?`; `aspect?` (กว้าง / สูง, 0.25–4); `caption?` | `data:` ≤ 64 KiB; ด้านละ ≤ 4096, รวม ≤ 4 ล้านพิกเซล | `src` รับเฉพาะ `asset:icons/a.png` (ไฟล์ png / jpg / webp / gif ในโฟลเดอร์ `assets` ตาม manifest) หรือ `data:image/…;base64,…` |

| โหมดสว่าง | โหมดมืด |
|---|---|
| ![list, keyValue, progress, table, actions, image (light)](../../../app/test/plugins/view/goldens/plugin_view_blocks_light.png) | ![list, keyValue, progress, table, actions, image (dark)](../../../app/test/plugins/view/goldens/plugin_view_blocks_dark.png) |

## สถานะว่าง แกลเลอรี วงแหวนความคืบหน้า และเส้นแนวโน้ม (v2)

ใช้งานได้เฉพาะเมื่อ root ระบุ `v: 2` แอปเวอร์ชันเก่าจะไม่รู้จัก `emptyState` กับ `gallery` แล้ววาดกล่องเทาแทน ส่วน `progress.shape` กับ `metric.trend` จะถูกข้ามไปและวาดเป็นแถบกับตัวเลขตามปกติ ถ้าอยากรองรับแอปเก่าด้วย ให้ใช้ `adaptView(view, caps)` จาก SDK ระบบจะแปลงแกลเลอรีเป็น `image` ใน `grid` (หรือเรียงแนวตั้งถ้าไม่มี `grid`) และแปลงสถานะว่างเป็น `callout` พร้อมปุ่ม

| คอมโพเนนต์ / พร็อพเพอร์ตี้ | รูปแบบ | ขีดจำกัด | หมายเหตุ |
|---|---|---|---|
| `emptyState` | `title`; `message?`; `icon?`; `action?: { label, action, icon? }` | หัวข้อ 40, ข้อความ 120, ปุ่ม 12 ตัวอักษร และมีปุ่มได้อย่างมาก 1 ปุ่ม | หน้าตาสถานะว่างแบบเดียวกับแอป: ไอคอนพื้นวงกลมขนาด 48 (ตามสี accent ของ view) หัวข้อ ข้อความหนึ่งบรรทัด และปุ่มเส้นขอบกว้างพอดีข้อความ จัดกึ่งกลางทั้งหมด ในการ์ดเครื่องมือจะไม่แสดงปุ่ม |
| `gallery` | `items: [{ src, alt?, caption?, action? }]`; `columns?: 2–4`; `aspect?: 0.5–2` (กว้าง / สูง, ค่าเริ่มต้น 1) | พาเนล 24 รูป, การ์ดเครื่องมือ 8 รูป; `src` กติกาเดียวกับ `image` | ช่องขนาดเท่ากัน ระยะห่าง 8 มุมโค้ง 8 ถ้าไม่ระบุ `columns` จะจัด 3 คอลัมน์เมื่อพื้นที่กว้าง 320 ขึ้นไป นอกนั้น 2 คอลัมน์ และลดคอลัมน์ลงถ้าช่องแคบกว่า 72 แถวไหนมีช่องที่มี `caption` ทุกช่องในแถวนั้นจะกันพื้นที่คำอธิบายเท่ากัน ช่องที่มี `action` พอกดจะส่งไปหาปลั๊กอิน ส่วนการแตะช่องอื่นหรือกดค้างที่ช่องไหนก็ตามจะเปิดหน้าดูรูปของแอป (ปัดดูทั้งชุด ถ่างนิ้วซูม ส่วนการบันทึกและแชร์เป็นคำสั่งของแอปเอง ปลั๊กอินเข้าไม่ถึง) ช่องที่ `src` ไม่ถูกต้องจะวาดกล่องเทาอ่อนและไม่เข้าหน้าดูรูป |
| `shape` ของ `progress` | `"bar"` (ค่าเริ่มต้น) \| `"ring"` | — | วงแหวนเส้นผ่านศูนย์กลาง 64 เส้นหนา 6 ตรงกลางแสดงเปอร์เซ็นต์ (หรือ `caption`) มี `label` จัดกึ่งกลางข้างใต้ และจัดกึ่งกลางคอลัมน์เมื่ออยู่ใน `row` / `grid` |
| `trend` ของ `metric` | ตัวเลข 2–30 ค่า ใส่ `null` แทรกได้ | 30 จุด | เส้นกราฟสูง 24 กว้างเท่าตัว `metric` อยู่ใต้ตัวเลข ใช้สีตามโทนหรือสี accent ค่า `null` จะเว้นช่วงเส้นและจุดสุดท้ายมีวงกลมกำกับ ไม่มีแกนหรือตัวเลขกำกับ |

| โหมดสว่าง | โหมดมืด |
|---|---|
| ![Ring progress, trend line, gallery (light)](../../../app/test/plugins/view/goldens/plugin_view_figures_light.png) | ![Ring progress, trend line, gallery (dark)](../../../app/test/plugins/view/goldens/plugin_view_figures_dark.png) |
| ![Empty state (light)](../../../app/test/plugins/view/goldens/plugin_view_empty_light.png) | ![Empty state (dark)](../../../app/test/plugins/view/goldens/plugin_view_empty_dark.png) |

```json
{ "v": 2, "type": "stack", "accent": "app", "children": [
  { "type": "row", "children": [
    { "type": "progress", "shape": "ring", "value": 72, "label": "This month" },
    { "type": "metric", "label": "Today", "value": "¥3.1", "tone": "good", "trend": [1.2, 2.0, 1.4, null, 2.6, 3.1] }
  ]},
  { "type": "gallery", "items": [
    { "src": "asset:stickers/sea.webp", "alt": "Sea", "caption": "Seaside" },
    { "src": "asset:stickers/sunset.webp", "alt": "Sunset", "action": { "id": "pick", "args": { "id": "sunset" } } }
  ]}
]}
```

## ตัวเลือกและการยืนยัน

| คอมโพเนนต์ | พร็อพเพอร์ตี้ | เมื่อแตะ |
|---|---|---|
| `options` | `id`; `options: [{ label, description?, value? }]` (≤ 8, ใส่เป็นสตริงตรง ๆ ได้); `multi?`; `selected?` | invoke ไปที่ `id` พร้อม `value: { value }` (ถ้าเลือกหลายข้อจะเป็น `{ values }`) สถานะที่เลือกอิงตามค่า `selected` ที่คุณส่งไป |
| `confirm` | `id`; `confirmLabel?`, `cancelLabel?` (≤ 12) | invoke ไปที่ `id` พร้อม `value: { confirmed: true \| false }` |

ตัวอย่างพาเนลปลั๊กอิน (ตัวเลขสำคัญ แถบความคืบหน้า รายการ ปุ่ม ตัวเลือก ข้อความ และแถบแจ้งเตือน):

| โหมดสว่าง | โหมดมืด |
|---|---|
| ![plugin panel (light)](../../../app/test/plugins/view/goldens/plugin_view_panel_light.png) | ![plugin panel (dark)](../../../app/test/plugins/view/goldens/plugin_view_panel_dark.png) |

## การ์ดเครื่องมือ

การ์ดที่อยู่ในแถวเรียกใช้เครื่องมือ ตอนพับอยู่แถวจะแสดง `title` ของ view ใน phase 0 ยังแตะไม่ได้ ปุ่มกับ confirm จะซ่อนไว้ ส่วน options แสดงแบบอ่านอย่างเดียว

| โหมดสว่าง | โหมดมืด |
|---|---|
| ![tool card (light)](../../../app/test/plugins/view/goldens/plugin_toolcard_light.png) | ![tool card (dark)](../../../app/test/plugins/view/goldens/plugin_toolcard_dark.png) |

## เมื่อเกิดข้อผิดพลาดหรือไม่มีข้อมูล

| กรณี | สิ่งที่แสดง |
|---|---|
| โหนดลูกผิดรูปแบบ (`type` ไม่รู้จัก หรือขาดพร็อพเพอร์ตี้บังคับ) | เฉพาะโหนดนั้นกลายเป็นกล่องสีเทา "Can’t display this section" ส่วนที่เหลือวาดต่อตามปกติ |
| โหนด root พัง ขนาด view เกิน หรือซ้อนลึกเกินไป | แสดงข้อความบรรทัดเดียว "Plugin view has an error" |
| คอมโพเนนต์ที่รับอาเรย์ได้ค่า `[]` หรือ binding หาไม่เจอ | แสดง "No data yet" — ไม่นับเป็น error |
| ข้อความที่ผูก binding ไว้ไม่มีค่า | แสดง "—" |
| แหล่งรูปภาพไม่ถูกต้องหรือถอดรหัสไม่ได้ | แสดงกล่องแทนที่ "Can’t display image" |

| โหมดสว่าง | โหมดมืด |
|---|---|
| ![errors and empty states (light)](../../../app/test/plugins/view/goldens/plugin_view_states_light.png) | ![errors and empty states (dark)](../../../app/test/plugins/view/goldens/plugin_view_states_dark.png) |

## กติการ่วมกัน

| หัวข้อ | กติกา |
|---|---|
| พร็อพเพอร์ตี้ข้อความ | รับเป็นสตริง ถ้าส่งตัวเลขมาก็แสดงเป็นข้อความ (ใส่ลูกน้ำหลักพันตั้งแต่ 10,000 ขึ้นไป) |
| โทนสี (Tones) | `good` `warn` `bad` `info` `muted` รวมทั้งชื่อแทน `success` `warning` `danger` `error` `note` `secondary` ก็ใช้ได้ แอปเป็นคนเลือกสีจริงให้เอง |
| ไอคอน | bolt star sparkle heart flag bookmark pin bell clock alarm calendar todo note document folder search code terminal globe chart lightbulb book puzzle robot chat mail translate image camera mic link summary wrench bug travel school home play refresh archive team wallet palette coin money speaker read copy quote share edit write save paste add remove delete clear fork regenerate reply select-text qr download downloads external info warning check done success error question pending running tip list table panel sidebar menu more expand collapse file folder-open workspace storage pdf zip slides article text diff gallery audio music video video-file play-video pause stop replay generate-image generate-video diagram plugin bot agent skill model tool workflow goal plan job automation command trajectory web web-search browser history time today timezone schedule repeat reminder user account group chats mention invite announcement reaction poll notification send community forum feedback wechat qq telegram discord phone computer cloud server power restart retry theme color text-size pet featured badge favorite settings (รวม 162 ไอคอน ไม่มีแม่กุญแจ กุญแจ หรือโล่) ถ้าชื่อไม่รู้จักจะวาดไอคอนเริ่มต้นแทน |
| พร็อพเพอร์ตี้ที่ไม่รู้จัก | ใน v1 จะข้ามไปเลย ส่วนฟิลด์ style ที่ไม่รู้จักหรือสงวนไว้ใน v2 จะข้ามพร้อมบันทึกผลวินิจฉัย |
| การผูกข้อมูล (Bindings) | ค่าไหนก็เขียนเป็น `{ "$": "data.a.b" }` หรือ `data.rows[0].name` เพื่ออ่านจากข้อมูลที่ส่งมาได้ ยกเว้น `type` ที่ผูกไม่ได้ การ์ดเครื่องมือไม่มีโมเดลข้อมูล |
| การกระทำ (Actions) | เขียนได้ทั้ง `"action": "id"` หรือ `{ "id": "open", "args": { … } }` โดย `args` ≤ 1 KiB |

## ขีดจำกัด

| รายการ | การ์ดเครื่องมือ | พาเนล | แถบสถานะ |
|---|---|---|---|
| ขนาด view (JSON) | 8 KiB | 32 KiB | 2 KiB |
| จำนวนคอมโพเนนต์ / ความลึก | 40 / 6 | 120 / 8 | 8 / 3 |
| จำนวนลูกต่อ `stack` / `row` | 16 | 32 | 4 |
| ข้อความ / ป้ายชื่อ | 2000 / 200 | 2000 / 200 | 200 |

ถ้าขนาดเกินหรือซ้อนลึกกว่า 64 ชั้น แอปจะถอยกลับทั้งบล็อก ส่วนข้อจำกัดอื่นที่เกินจะตัดส่วนเกินออกแล้วใส่ข้อความตัวเล็กไว้ใต้คอมโพเนนต์ที่ถูกตัด ซึ่งตรงกับสิ่งที่คำสั่ง `check` รายงานและใช้ถ้อยคำเดียวกับหน้ารายละเอียดปลั๊กอินในแอป

## ช่องรับข้อมูลและโครงสร้างหน้าใน view v2

รายละเอียดคอมโพเนนต์รับข้อมูลและโครงสร้างอีก 24 ตัว ฟอร์ม two-way binding สูตรคำนวณแบบจำกัดขอบเขต การจัดคิว และงบประมาณแต่ละตำแหน่งอยู่ใน[ช่องรับข้อมูล ฟอร์ม และสถานะบนเครื่อง](inputs.md) ส่วนสถานะว่างและแกลเลอรีดูได้จากด้านบน ลองรันดูของจริงได้ที่[ตัวอย่าง workbench](../../../examples/plugins/dsh-go-example-workbench/)
