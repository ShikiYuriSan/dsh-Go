# เริ่มต้นอย่างเร็ว: ทำการ์ดเครื่องมือแบบเนทีฟให้ปลั๊กอิน

ใช้เวลา 5 นาที ขอแค่มีปลั๊กอิน DSH ที่ลงทะเบียนเครื่องมือด้วย `defineTool` อยู่แล้ว พอทำเสร็จ เครื่องมือนี้จะแสดงเป็นการ์ดเนทีฟในแอป DSH Go ส่วนหน้าเว็บ DSH Web ก็ยังคงใช้การ์ดทั่วไปตามเดิม

ดูตัวอย่างที่รันได้จริงแบบครบชุดได้ที่ [`examples/plugins/dsh-go-example-weather`](../../../examples/plugins/dsh-go-example-weather/)

## 1. เขียนฟังก์ชันสร้างวิว

เขียนเป็น pure function ที่รับค่าผลลัพธ์ของเครื่องมือแล้วคืนโครงสร้างต้นไม้คอมโพเนนต์ ไม่ทำ I/O ใด ๆ

```js
// lib/view.js
export function weatherView(value) {
  return {
    type: 'stack',
    title: `${value.city} · next 3 days`,              // the collapsed tool row shows this
    children: [
      { type: 'row', children: value.days.map((d) => ({
        type: 'metric', label: d.label, value: `${d.high}° / ${d.low}°`, caption: d.text,
      })) },
      { type: 'text', text: 'Data: Open-Meteo', tone: 'muted' },
    ],
  }
}
```

ดูรายการคอมโพเนนต์และฟิลด์ทั้งหมดได้ใน [คอมโพเนนต์](components.md)

## 2. คืนค่าจาก `presentationMeta`

```js
import { defineTool } from '@deepseek-ai/dsh-tools'
import { toolCard } from './tool-card.js'          // or toolCard from @dsh-go/plugin-kit
import { weatherView } from './view.js'

ctx.tools.register(defineTool({
  name: 'weather_forecast',
  // …parameters, host and execute as before
  output: {
    schema,
    render: (args, value) => [{ type: 'text', text: summary(value) }],   // what the model reads
    presentationMeta: toolCard((args, value) => weatherView(value)),    // what the app draws
  },
}))
```

การเพิ่มการ์ดไม่ได้เปลี่ยนเป้าหมายการรันของเครื่องมือ ให้คงค่า `host` เดิมของเครื่องมือเอาไว้

`toolCard()` จะห่อวิวให้อยู่ใต้ `{ "dsh-go/view": view }` และช่วยกันพลาด 3 เรื่องที่จะทำให้ **การเรียกเครื่องมือทั้งรอบล้มเหลว**:

| กฎของ DSH | สิ่งที่ `toolCard()` จัดการให้ |
|---|---|
| `presentationMeta` โยน error → การเรียกเครื่องมือล้มเหลว | ดักจับ error แล้วคืน `{}` (ไม่แสดงการ์ด) |
| ไม่ใช่ JSON แบบไร้การสูญเสีย (`undefined`, `NaN`, `Infinity`, `-0`, `Date`, `Map`) → การเรียกเครื่องมือล้มเหลว | แปลงผ่าน JSON รอบหนึ่ง ฟิลด์ `undefined` จะหายไป ตัวเลขไม่จำกัดค่าจะกลายเป็น `null` |
| วิวใหญ่เกิน 8 KiB | คืน `{}` เพราะการ์ดจะบันทึกลงประวัติแชท ขนาดจึงต้องเล็ก |

ถ้าไม่ได้ลง SDK ก็คัดลอก 12 บรรทัดนี้ไปวางในปลั๊กอินได้เลย:

```js
// lib/tool-card.js
export function toolCard(build, maxBytes = 8 * 1024) {
  return (args, value) => {
    try {
      const text = JSON.stringify(build(args, value))
      if (text === undefined || Buffer.byteLength(text, 'utf8') > maxBytes) return {}
      return { 'dsh-go/view': JSON.parse(text) }
    } catch {
      return {}
    }
  }
}
```

## 3. ตรวจสอบก่อนใช้งาน

```sh
node sdk/plugin-kit/bin/check.mjs card.json --lang en     # one view; { "dsh-go/view": … } files get tool-card limits
node sdk/plugin-kit/bin/check.mjs . --load --lang en      # plugin dir: package.json, manifest, and loads your code
```

ใน unit test ก็เช็กเอาต์พุตจากฟังก์ชันวิวตรง ๆ ได้เลย:

```js
import { checkView } from '@dsh-go/plugin-kit/check'
const result = checkView(weatherView(sample), { budget: 'toolCard', lang: 'en' })
assert.deepEqual(result.issues, [])
```

ผลที่พิมพ์ออกมาจะตรงกับหน้ารายละเอียดปลั๊กอินในแอป พร้อมระบุพาธ เช่น `error view.children[0].children[2].value: Expected a string or number`

## 4. ติดตั้งแล้วดูผลจริง

```sh
dsh plugin --profile web add /absolute/path/to/your-plugin
```

ถ้าเป็นเอนจินบนเครื่องให้รันใน Terminal ของแอป ส่วนโฮสต์ระยะไกลให้รันบนเครื่องโฮสต์นั้น เสร็จแล้วลองให้โมเดลเรียกใช้เครื่องมือดู

## การ์ดไม่ขึ้น?

| สิ่งที่เห็น | สาเหตุ |
|---|---|
| แถวเครื่องมือยังเป็นชื่อ + อาร์กิวเมนต์แบบเดิม | `presentationMeta` คืน `{}` อาจเพราะฟังก์ชันวิวโยน error, ขนาดวิวเกิน 8 KiB หรือการเรียกเครื่องมือล้มเหลว (การเรียกที่ล้มเหลวจะไม่มีการ์ด) |
| การเรียกเครื่องมือล้มเหลวทั้งรอบ พร้อมข้อความอ้างถึง `presentationMeta` | ไม่ได้ใช้ `toolCard()` เลยมีฟิลด์ `undefined` หรือ `NaN` หลุดออกไป |
| มีแถบสีเทา "แสดงผลส่วนนี้ไม่ได้" ภายในการ์ด | โหนดลูกตัวใดตัวหนึ่งเขียนผิด ส่วนอื่นยังคงวาดให้ตามปกติ รันตัวตรวจสอบเพื่อดูพาธที่ผิด |
| ขึ้นแค่ "วิวปลั๊กอินมีข้อผิดพลาด" | โหนดรูตพัง อาจไม่ใช่อ็อบเจกต์หรือสะกด `type` ผิด |
| แชทเก่าไม่แสดงการ์ด | การ์ดจะมีเฉพาะการเรียกที่เกิดขึ้นหลังติดตั้งปลั๊กอินเท่านั้น `presentationMeta` จะไม่รันย้อนหลังให้บันทึกเก่า |

## ก้าวต่อไป

- ตำแหน่งเนทีฟอื่นนอกจากการ์ด (แคปซูล เมนูข้อความตอบกลับ แถบสถานะ พาเนล): [สล็อต](slots.md)
- อะไรที่ปรับแต่งไม่ได้และเหตุผลเบื้องหลัง: [กฎการออกแบบ](design-rules.md)
- เช็กให้ครบก่อนเผยแพร่: [รายการตรวจสอบ](checklist.md)
