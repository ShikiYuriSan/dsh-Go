# จากโฟลเดอร์เปล่าสู่ตลาด: สร้างปลั๊กอินการ์ดเครื่องมือแบบเนทีฟ

[中文](../from-zero.md) · [English](../en/from-zero.md)

มาสร้างปลั๊กอิน DSH ที่ติดตั้งใช้งานได้จริงเริ่มตั้งแต่โฟลเดอร์เปล่า ปลั๊กอินนี้จะนับจำนวน Unicode code point, ไบต์ UTF-8 และจำนวนบรรทัด แสดงผลเป็นการ์ดเนทีฟใน dsh-go พร้อมคงผลลัพธ์เครื่องมือแบบปกติไว้ให้โมเดลและหน้าเว็บ DSH อ่านต่อได้ ตัวอย่างนี้ไม่ยิงคำขอเครือข่าย ไม่เขียนไฟล์ และไม่อ่านคลิปบอร์ด ผลลัพธ์มีแค่ตัวเลขที่นับได้เท่านั้น

ลำดับงานคือ: เขียน bundle → รันเทสต์และตรวจ view → ติดตั้งลงโฮสต์ → ตรวจ tarball สำหรับเผยแพร่ → เผยแพร่แพ็กเกจของคุณ → ตรวจดัชนีตลาด ทุกขั้นตอนมีผลลัพธ์ให้ตรวจสอบได้ชัดเจน

## 1. เตรียมสภาพแวดล้อมสำหรับพัฒนา

ฐานการพัฒนาคือ **DSH และ dsh-tools 0.3.0-rc.2** ซึ่งโฮสต์ต้องการ Node `^24.22.3 || >=26.13.1` ใน manifest ยังคงช่วงรุ่นเก่า 0.2.x ตั้งแต่ 0.2.1-rc.2 ไว้ด้วย แต่การประกาศช่วงที่รับรองไม่ได้แทนการทดสอบบริการที่ใช้งานจริงบนแต่ละโฮสต์เป้าหมาย สำหรับ HarmonyOS ไม่รองรับการติดตั้งหรือถอนแพ็กเกจปลั๊กอินบุคคลที่สามบนเครื่อง ให้พัฒนาและทดสอบบนเครื่องเดสก์ท็อปหรือโฮสต์ Android แทน

`engines.dsh` และ dependency ของ dsh-tools ระบุ**ช่วงเวอร์ชันที่คุณตั้งใจรองรับและทดสอบจริง** แบบเดียวกับปลั๊กอินตัวอย่างในคลังนี้: `">=0.2.1-rc.2 <0.3.0-0 || >=0.3.0-alpha.1 <0.4.0-0"` ตอนติดตั้ง DSH จะเทียบเวอร์ชันด้วย semver ถ้าคุณล็อกเป็นเวอร์ชันเป๊ะตัวเดียว พอเอนจินอัปเดต (เช่น rc.2 → rc.4) ปลั๊กอินจะโดนปฏิเสธทันทีแม้โค้ดไม่เปลี่ยนสักบรรทัด ขอบล่างคือเวอร์ชันเก่าที่สุดที่คุณทดสอบแล้ว และแต่ละช่วงหยุดก่อนขึ้น minor ถัดไปเพราะรุ่น 0.x อาจมี breaking change ใน minor ใหม่ พร้อมระบุขอบล่างของ prerelease ให้ชัด ถ้าจะรองรับเวอร์ชันนอกช่วงนี้ ให้รันเทสต์ชุดเดียวกันบนเวอร์ชันนั้นก่อนค่อยขยายช่วง

คุณต้องมี `dsh` CLI ที่ติดตั้งแล้ว และซอร์สโค้ด dsh-go ฉบับเต็มที่มี `sdk/plugin-kit/` อยู่ด้วย ตัว SDK แจกจ่ายมาพร้อมคลังซอร์สโค้ดและไม่ได้เผยแพร่ขึ้น npm ชื่อ `@dsh-go/plugin-kit` ในตัวอย่างไม่ใช่คำสั่งให้ติดตั้งแพ็กเกจสาธารณะจาก npm คู่มือนี้เรียกตัวตรวจจากซอร์สโค้ดโดยตรง ส่วนตัวปลั๊กอินตอนรันไทม์ใช้ `dsh-tools` ของ DSH เท่านั้น

```sh
node --version
npm --version
pnpm --version
dsh --version

# Replace this with your complete dsh-go development checkout.
DSHGO_DEV_ROOT=/absolute/path/to/dsh-go
mkdir -p dsh-text-metrics-demo/lib dsh-text-metrics-demo/test
cd dsh-text-metrics-demo
```

## 2. เขียนปลั๊กอินให้ครบชุด

วางไฟล์ทั้งเจ็ดนี้ลงในโฟลเดอร์ที่เพิ่งสร้าง `dsh.bundle.patch` ใน `package.json` ประกาศชั้นติดตั้ง ส่วน `cordis.patch.yml` เมาต์จุดเข้าใช้งานของแพ็กเกจ สังเกตว่าไม่มี manifest `dshGo` เลย เพราะ**การ์ดแสดงผลเครื่องมือไม่ต้องใช้ manifest ของบริดจ์เนทีฟ**

`render` สร้างข้อความธรรมดาให้โมเดลอ่าน ส่วน `presentationMeta` ส่งการ์ดให้แอป การ์ดใช้คอมโพเนนต์คงที่กับค่าจริง ไม่มี data binding หรือปุ่มของการ์ดเครื่องมือ `toolCard` แปลง view เป็น JSON ล้วน แล้วถอยกลับไปเป็นผลลัพธ์ปกติแบบไม่มีการ์ดทันทีถ้าสร้างพลาดหรือขนาด view เกิน 8 KiB

ขีดจำกัดอินพุตนับเป็น UTF-16 code unit ส่วนผลลัพธ์ code point ไม่ใช่ grapheme cluster อักขระผสมและอิโมจิจึงอาจต่างจากจำนวนตัวอักษรที่ตาเห็น CRLF นับเป็นหนึ่งการขึ้นบรรทัดใหม่ และข้อความว่างมี 0 บรรทัด ทุกนิยามนี้เขียนยืนยันไว้ในชุดเทสต์เรียบร้อย

### package.json

<!-- file: package.json -->
```json
{
  "name": "dsh-text-metrics-demo",
  "version": "0.1.0",
  "private": true,
  "description": "A DSH tool with a bilingual native text-metrics card.",
  "type": "module",
  "main": "./lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./package.json": "./package.json",
    "./cordis.patch.yml": "./cordis.patch.yml"
  },
  "files": ["lib", "cordis.patch.yml", "README.md"],
  "scripts": { "test": "node --test test/*.test.js" },
  "engines": { "node": ">=22.19", "dsh": ">=0.2.1-rc.2 <0.3.0-0 || >=0.3.0-alpha.1 <0.4.0-0" },
  "peerDependencies": { "@deepseek-ai/dsh-tools": ">=0.2.1-rc.2 <0.3.0-0 || >=0.3.0-alpha.1 <0.4.0-0" },
  "devDependencies": { "@deepseek-ai/dsh-tools": "0.3.0-rc.2" },
  "dsh": { "bundle": { "patch": "./cordis.patch.yml" } }
}
```

### cordis.patch.yml

<!-- file: cordis.patch.yml -->
```yaml
- insert:
    - id: text-metrics-demo
      name: dsh-text-metrics-demo
```

### lib/measure.js

<!-- file: lib/measure.js -->
```js
export function measure(text) {
  if (typeof text !== 'string' || text.length > 8000) {
    throw new TypeError('text must be a string of at most 8000 UTF-16 code units')
  }
  return {
    codePoints: [...text].length,
    utf8Bytes: Buffer.byteLength(text, 'utf8'),
    lines: text === '' ? 0 : text.split(/\r\n|\r|\n/).length,
  }
}
```

### lib/view.js

<!-- file: lib/view.js -->
```js
export function metricsView(value) {
  const en = value.language === 'en'
  return {
    type: 'stack',
    title: en ? 'Text metrics' : '文本统计',
    children: [
      { type: 'metric', label: en ? 'Code points' : '码点', value: value.codePoints },
      { type: 'metric', label: en ? 'UTF-8 bytes' : 'UTF-8 字节', value: value.utf8Bytes },
      { type: 'metric', label: en ? 'Lines' : '行', value: value.lines },
      { type: 'text', text: en ? 'Code points are not grapheme clusters.' : '码点数不等于肉眼看到的字形数。', tone: 'muted' },
    ],
  }
}

export function toolCard(build) {
  return (args, value) => {
    try {
      const json = JSON.stringify(build(args, value))
      if (json === undefined || Buffer.byteLength(json, 'utf8') > 8 * 1024) return {}
      return { 'dsh-go/view': JSON.parse(json) }
    } catch {
      return {}
    }
  }
}
```

### lib/index.js

เครื่องมือนี้แค่วัดข้อความที่รับเข้ามา ไม่ได้พึ่งพาโฮสต์ที่ใช้รัน การประกาศ `host: 'independent'` ช่วยให้เรียกใช้ได้แม้จะเลือกโฮสต์ SSH เป็นตัวรัน

<!-- file: lib/index.js -->
```js
import { defineTool } from '@deepseek-ai/dsh-tools'
import { measure } from './measure.js'
import { metricsView, toolCard } from './view.js'

export const name = 'text-metrics-demo'
export const inject = ['tools']

export function apply(ctx) {
  ctx.tools.register(defineTool({
    name: 'text_metrics',
    host: 'independent',
    description: 'Count Unicode code points, UTF-8 bytes and lines in text. Does not store or send the text.',
    parameters: {
      text: { type: 'string', required: true, description: 'Text, at most 8000 UTF-16 code units.' },
      language: { type: 'string', enum: ['zh', 'en'], description: 'Card language. Default zh.' },
    },
    output: {
      schema: {
        type: 'object',
        additionalProperties: false,
        properties: {
          codePoints: { type: 'integer', required: true },
          utf8Bytes: { type: 'integer', required: true },
          lines: { type: 'integer', required: true },
          language: { type: 'string', enum: ['zh', 'en'], required: true },
        },
      },
      render: (_args, value) => [{
        type: 'text',
        text: `${value.codePoints} code points; ${value.utf8Bytes} UTF-8 bytes; ${value.lines} lines.`,
      }],
      presentationMeta: toolCard((_args, value) => metricsView(value)),
    },
    isConcurrencySafe: () => true,
    execute: (args) => ({ ...measure(args.text), language: args.language === 'en' ? 'en' : 'zh' }),
  }))
}
```

### test/metrics.test.js

<!-- file: test/metrics.test.js -->
```js
import assert from 'node:assert/strict'
import { test } from 'node:test'
import { validateJsonSchemaValue } from '@deepseek-ai/dsh-tools'
import { apply } from '../lib/index.js'
import { measure } from '../lib/measure.js'
import { metricsView, toolCard } from '../lib/view.js'

test('Unicode code points, UTF-8 bytes and CRLF are counted explicitly', () => {
  assert.deepEqual(measure('你好\nA'), { codePoints: 4, utf8Bytes: 8, lines: 2 })
  assert.deepEqual(measure('A😀\r\n中'), { codePoints: 5, utf8Bytes: 10, lines: 2 })
  assert.deepEqual(measure('e\u0301'), { codePoints: 2, utf8Bytes: 3, lines: 1 })
})

test('empty text and input bounds have defined behavior', () => {
  assert.deepEqual(measure(''), { codePoints: 0, utf8Bytes: 0, lines: 0 })
  assert.equal(measure('😀'.repeat(4000)).codePoints, 4000)
  assert.throws(() => measure('😀'.repeat(4001)), TypeError)
  assert.throws(() => measure(null), TypeError)
})

test('real defineTool output validates and carries both model text and a card', async () => {
  const registered = []
  apply({ tools: { register: definition => registered.push(definition) } })
  assert.equal(registered.length, 1)
  const tool = registered[0]
  assert.equal(tool.name, 'text_metrics')
  for (const language of ['zh', 'en']) {
    const args = { text: '你好\nA', language }
    const value = await tool.execute(args)
    assert.deepEqual(validateJsonSchemaValue(tool.output.schema, value, 'value'), [])
    const meta = tool.output.presentationMeta(args, value)
    assert.deepEqual(meta['dsh-go/view'], metricsView(value))
    assert.ok(Buffer.byteLength(JSON.stringify(meta['dsh-go/view']), 'utf8') < 8192)
    assert.equal(tool.output.render(args, value)[0].type, 'text')
    assert.ok(!JSON.stringify(meta).includes(args.text))
  }
})

test('a broken or oversized card does not fail the tool result', () => {
  assert.deepEqual(toolCard(() => { throw new Error('broken view') })({}, {}), {})
  assert.deepEqual(toolCard(() => undefined)({}, {}), {})
  assert.deepEqual(toolCard(() => ({ text: 'x'.repeat(8192) }))({}, {}), {})
})
```

### README.md

<!-- file: README.md -->
```markdown
# Text metrics / 文本统计

The `text_metrics` tool counts Unicode code points, UTF-8 bytes and lines.
It does not store the input or make network requests. dsh-go shows a native
card; the DSH web client keeps the ordinary text result.

`text_metrics` 统计码点、UTF-8 字节和行数，不保存输入、不发网络请求。
码点不是字形；空文本为0行。输入上限8000个UTF-16码元。

Development baseline: DSH and dsh-tools 0.3.0-rc.2; host Node ^24.22.3 || >=26.13.1. Supports DSH >=0.2.1-rc.2 <0.3.0-0 || >=0.3.0-alpha.1 <0.4.0-0.
Run `npm install --ignore-scripts` and `npm test` before installing this local bundle.
This tutorial package is private; choose a unique name and a license before publishing.
```

## 3. รันเทสต์และตรวจสอบวิวเนทีฟ

รันคำสั่งต่อไปนี้ในโฟลเดอร์ปลั๊กอิน:

```sh
npm install --ignore-scripts
npm test
node "$DSHGO_DEV_ROOT/sdk/plugin-kit/bin/check.mjs" . --load
```

ชุดเทสต์ใช้ตัวนิยามและตัวตรวจผลลัพธ์จาก `@deepseek-ai/dsh-tools` จริง แต่ `ctx.tools.register` เป็นแค่ตัวเก็บรายการสำหรับทดสอบ ขั้นตอนนี้จึงยังไม่ใช่การบูตโฮสต์เต็มรูปแบบ ผลที่ควรเห็นคือผ่านครบ 4 เคส และมี `text_metrics` โผล่ในรายการเครื่องมือที่ตัวตรวจจับได้ ข้อความ “No dshGo manifest: only zero-cost extensions such as tool cards (presentationMeta)” ถือเป็นเรื่องปกติสำหรับตัวอย่างนี้

ส่งออกผลลัพธ์แบบคงที่เป็นไฟล์ JSON เพื่อให้ตัวตรวจและพรีวิวใช้งาน:

```sh
node --input-type=module > card.json <<'JS'
import { measure } from './lib/measure.js'
import { metricsView, toolCard } from './lib/view.js'
const args = { text: '你好\nA', language: 'en' }
const value = { ...measure(args.text), language: args.language }
console.log(JSON.stringify(toolCard((_args, v) => metricsView(v))(args, value), null, 2))
JS
node "$DSHGO_DEV_ROOT/sdk/plugin-kit/bin/check.mjs" card.json --lang en
```

ผลลัพธ์ควรได้ 4 code points, 8 UTF-8 bytes และ 2 lines โดยไม่มีปัญหาเรื่อง view อย่าลืมเช็กป้ายชื่อทั้งภาษาจีนและอังกฤษด้วย เพราะชื่อหัวข้อที่พอดีในภาษาหนึ่งไม่ได้รับประกันว่าอีกภาษาจะไม่ล้น

### ทางเลือกเสริม: เรนเดอร์ภาพด้วยคอมโพเนนต์เนทีฟของแอป

เมื่อแอปในซอร์สโค้ดเตรียม Flutter dependency, ไฟล์แปลภาษาที่ generate แล้ว และฟอนต์ไว้พร้อม คุณสามารถเรนเดอร์การ์ดด้วยตัวเรนเดอร์ของแอปเองได้ (ดูรายละเอียดที่[พรีวิววิว JSON บนเครื่อง](preview.md)):

```sh
node "$DSHGO_DEV_ROOT/sdk/plugin-kit/bin/preview.mjs" card.json \
  --out preview-320-2x --width 320 --height 900 --scale 2 \
  --theme both --lang en --flutter /absolute/path/to/flutter/bin/flutter
```

โฟลเดอร์ปลายทางต้องเป็นโฟลเดอร์ใหม่ ตรวจดู `light.png`, `dark.png` และผลวินิจฉัย JSON ของทั้งสองภาพ แล้วลองรันอีกครั้งลงโฟลเดอร์ใหม่อีกอันด้วย `--scale 1.3 --lang zh` ภาพที่ได้ครอบคลุมเฉพาะหน้าจอแรกเท่านั้น ถ้า `remainingScrollExtent` มากกว่าศูนย์แสดงว่ายังมีเนื้อหาด้านล่างต่อ การพรีวิวไม่ได้ต่อกับโฮสต์และไม่ได้รัน action ใด ๆ

## 4. ติดตั้งลงโฮสต์ที่คุณใช้งานจริง

```sh
# Still inside the plugin directory. The path belongs to the engine's machine.
DSH_TUTORIAL_PLUGIN_DIR="$PWD"
dsh plugin --profile web add "$DSH_TUTORIAL_PLUGIN_DIR"
dsh --profile web --dump-config
```

`--dump-config` ยืนยันได้แค่ว่าชั้น bundle ประกอบเข้าด้วยกันได้ แต่ไม่ได้พิสูจน์ว่าไฟล์ entry ของ JavaScript โหลดสำเร็จแล้ว ให้ตรวจการโหลดใน profile `web` ที่รันอยู่จริงด้วย หรือสั่งเปิดด้วย `dsh web` จากนั้นลองให้โมเดลเรียก `text_metrics` โดยส่งข้อความสองบรรทัดคือ "你好" กับ "A" คุณควรเห็นทั้งผลลัพธ์ข้อความธรรมดาและการ์ดเนทีฟพร้อมกัน

| โฮสต์ | ตำแหน่งที่ติดตั้งและตรวจสอบ |
|---|---|
| เอนจินบนเครื่อง | ใช้ Terminal บนเครื่องในแอป และเก็บโฟลเดอร์ไว้ภายในสภาพแวดล้อมนั้น |
| โฮสต์ SSH | ใช้ Terminal ของเครื่องระยะไกล พาธบนเครื่องพัฒนาไม่ได้คัดลอกไปให้เอง |
| โฮสต์ Relay | ติดตั้งบนเครื่องที่รัน DSH ตัวการ์ดเครื่องมือส่งมากับบันทึกเครื่องมือเดิม ตัวอย่างนี้จึงไม่ต้องตั้งอุโมงค์ REST เพิ่ม |

การติดตั้งจากพาธบนเครื่องในรุ่นนี้เป็นการลิงก์ไปยังโฟลเดอร์ ถ้าย้ายหรือลบโฟลเดอร์ จุดเข้าใช้งานจะพังทันที หลังแก้ไฟล์ใต้ `lib/` ให้ทำตาม[การโหลดซ้ำบนเครื่อง](local-development.md) การรีสตาร์ตเอนจินบนเครื่องจะขัดจังหวะงานที่กำลังทำอยู่ การถอนออกแล้วติดตั้งใหม่ไม่ได้รับประกันว่าโมดูลที่โหลดเข้าหน่วยความจำไปแล้วจะถูกล้างทิ้ง และบันทึกบทสนทนาเก่าจะไม่คำนวณ presentation metadata ใหม่ ต้องสั่งเรียกเครื่องมือรอบใหม่

## 5. ตรวจสอบแพ็กเกจที่จะแจกจ่ายจริง

```sh
npm pack --dry-run --json --ignore-scripts
npm pack --ignore-scripts
```

เช็กให้ชัวร์ว่าใน tarball มีครบทั้ง `package.json`, `cordis.patch.yml`, `lib/index.js`, `lib/measure.js`, `lib/view.js` และ README โดยต้องโหลดเองได้โดยไม่อ้างอิงพาธกลับไปหาซอร์สโค้ดพัฒนา ไฟล์ตั้งค่าบัญชี สถานะโฮสต์ชั่วคราว และข้อมูลเทสต์ไม่ควรหลุดติดไปในรีลีส ส่วน `node_modules` สำหรับพัฒนาจะไม่แพ็กติดไปด้วย แต่ peer dependency จะคอยคุมไลบรารีที่ใช้ร่วมกับอินสแตนซ์ของโฮสต์

ลองติดตั้งไฟล์ tarball จริงลงในโฟลเดอร์ home ว่างสำหรับทดสอบ เพื่อไม่ให้ลิงก์โฟลเดอร์เดิมมาบังตาเวลาลืมใส่ไฟล์:

```sh
DSH_TUTORIAL_HOME="$(mktemp -d)/dsh-home"
DSH_HOME="$DSH_TUTORIAL_HOME" dsh plugin --profile web add "$PWD/dsh-text-metrics-demo-0.1.0.tgz"
DSH_HOME="$DSH_TUTORIAL_HOME" dsh web --no-open
```

ถ้าเปลี่ยนชื่อแพ็กเกจแล้ว ให้ใช้ชื่อไฟล์ tarball ตามที่ `npm pack` รายงานจริง

โฟลเดอร์ตั้งค่าที่แยกออกมานี้ไม่ได้ดึงการตั้งค่าโมเดลเดิมของคุณมาด้วย ให้ตรวจการบูตและการโหลดปลั๊กอินก่อน ถ้าอยากลองเรียกเครื่องมือผ่านโมเดลก็ค่อยตั้งค่าโมเดลในสภาพแวดล้อมทดสอบนี้ พอตรวจเสร็จแล้วให้ปิดโพรเซสทดสอบ ตัวอย่าง JavaScript ล้วนนี้ไม่ต้องบิลด์ตอนติดตั้ง แต่ถ้าวันหลังเปลี่ยนไปใช้ TypeScript ให้สร้างไฟล์ entry ให้เสร็จก่อนแพ็กและตรวจดูข้างใน tarball จริงด้วย ส่วนการติดตั้งจากซอร์ส Git มีกฎอนุญาต build script แยกต่างหาก การทดสอบแพ็กเกจ npm ไม่ได้พิสูจน์ว่าเส้นทางนั้นใช้งานได้

## 6. เผยแพร่เวอร์ชันของคุณเอง

ตัวอย่างนี้ใส่ `private:true` กันเผลอเผยแพร่ ก่อนปล่อยรีลีสจริง ให้เปลี่ยนค่าตามตารางด้านล่างแล้วทำซ้ำขั้นตอนที่ 3–5:

| ตำแหน่ง | สิ่งที่ต้องเตรียม |
|---|---|
| `package.json.name` | ตั้งชื่อแพ็กเกจเฉพาะที่คุณเป็นเจ้าของ เช่น `@your-scope/dsh-text-metrics` โดยแทนที่ scope ตัวอย่าง |
| `name` ใน `cordis.patch.yml` | ต้องตรงกับชื่อแพ็กเกจทุกตัวอักษร |
| `id` ของ patch, `export const name` ของโมดูล และ `name` ของเครื่องมือ | ใช้คำนำหน้าของคุณเองเพื่อไม่ให้แพ็กเกจที่ดัดแปลงจากบทเรียนมาชนแถวหรือชื่อเครื่องมือกัน พร้อมอัปเดตค่าคาดหวังในเทสต์ |
| `version`, `engines.dsh`, ช่วง peer | ให้ `engines.dsh` และ peer ระบุช่วงเวอร์ชันที่ทดสอบจริง (ขอบล่างคือรุ่นเก่าสุดที่ทดสอบ ขอบบนหยุดก่อน minor ถัดไป) ชื่อกับเลขเวอร์ชันที่เผยแพร่ไปแล้วใช้ซ้ำไม่ได้ |
| `repository` | ชี้ไปยังคลัง GitHub สาธารณะจริงของแพ็กเกจ ถ้ารวมหลายแพ็กเกจในคลังเดียว (monorepo) ให้ระบุ `directory` ให้ถูกต้อง |
| `keywords` | ใส่ `dsh-plugin` และ `dsh-bundle` ตามความเหมาะสมเพื่อช่วยให้ระบบค้นหาเจอ |
| README, สัญญาอนุญาต และ `files` | อธิบายวิธีติดตั้ง วัตถุประสงค์ เส้นทางข้อมูล และความเข้ากันได้ เลือกสัญญาอนุญาตพร้อมแนบไฟล์ LICENSE และ metadata ให้ตรงกัน |
| `private` | ลบออกเป็นขั้นตอนสุดท้ายหลังเตรียมทุกอย่างข้างต้นครบแล้ว |

ฟิลด์แพ็กเกจและ repository ด้านล่างเป็นตัวอย่างสำหรับนำไปรวมเข้ากับ manifest ฉบับเต็ม ไม่ใช่ใช้แทนทั้งไฟล์:

```json
{
  "name": "@your-scope/dsh-text-metrics",
  "repository": { "type": "git", "url": "git+https://github.com/your-account/your-repo.git" },
  "keywords": ["dsh-plugin", "dsh-bundle"]
}
```

ชื่อแพ็กเกจที่มี scope จะขึ้นต้นด้วย `@` จึงต้องใส่เครื่องหมายคำพูดครอบไว้ใน YAML ตัวอย่างหลังเปลี่ยนชื่อแล้ว:

```yaml
- insert:
    - id: your-prefix-text-metrics
      name: "@your-scope/dsh-text-metrics"
```

การรัน `npm publish --dry-run --offline` แบบออฟไลน์ตรวจได้แค่การแพ็กไฟล์บนเครื่อง ไม่ได้ตรวจสิทธิ์บัญชี ความว่างของชื่อ หรือเงื่อนไขการขึ้นตลาด

ให้ตรวจ registry เป้าหมาย ชื่อแพ็กเกจ และการตั้งค่าการมองเห็นในบัญชี npm ของคุณก่อน แล้วซ้อมยิงด้วย:

```sh
npm publish --dry-run --access public --ignore-scripts
```

โหมด dry run ยังไม่ได้เผยแพร่จริง พอเห็นรายชื่อไฟล์ถูกต้องครบแล้วค่อยเผยแพร่จริงพร้อมผ่านขั้นตอนล็อกอินและ 2FA ของ npm:

```sh
npm publish --access public --ignore-scripts
npm view @your-scope/dsh-text-metrics name version repository dist.integrity --json
```

ตัวอย่างนี้ไม่มีสคริปต์บิลด์อย่าง `prepare` หรือ `prepublishOnly` คำสั่งข้างต้นจึงปิดการรันสคริปต์ไว้อย่างชัดเจน ถ้ารุ่นถัดไปต้องใช้สคริปต์เหล่านี้ ให้บิลด์และรันเทสต์ให้เรียบร้อยก่อนค่อยเข้าสู่ขั้นตอนเผยแพร่ที่เหมาะสม การอัปโหลดแค่คลังซอร์สโค้ดไม่ได้ทำให้เกิดแพ็กเกจ npm ที่ติดตั้งได้ ดูรายละเอียดการจัดการบัญชีและตัวเลือกคำสั่งได้ที่[เอกสารการเผยแพร่ของ npm](https://docs.npmjs.com/cli/v11/commands/npm-publish/)

## 7. ตรวจสอบดัชนีตลาดที่ dsh-go ดึงไปใช้จริง

> กติกาการยื่นเข้าตลาดทางการ (`dsh-go-market`) ทั้ง 10 หมวดหมู่ 18 แท็ก การตรวจไฟล์เดี่ยวบนเครื่อง (`node scripts/check.mjs plugins/<filename>.json`) และขั้นตอน auto-merge อ่านได้ที่[การเผยแพร่และขึ้นตลาด](market.md)

ตลาดปลั๊กอินในแอปมีสองหน้ามุมมองที่แยกอิสระต่อกัน คือ **DSH Go Market** และ **Community** โหลดข้อมูลได้โดยไม่บล็อกกันเอง และอ่าน **format-1 index** ดังนี้:

- **ตลาดทางการ (มุมมอง `DSH Go Market`)**: `https://dl.chimneys.ai/market/index.json` (สำรอง `https://go.chimneys.ai/market/index.json`) หลัง PR ใน `dsh-go-market` merge อัตโนมัติแล้ว ให้รอ GitHub Pages อัปเดต (~10 นาที) และ CDN/Worker รีเฟรช (~10 นาที) แอปแคชไว้บนเครื่อง 6 ชั่วโมง แต่ลากลงเพื่อรีเฟรชจะเช็กใหม่ทันที
- **แหล่งชุมชนเริ่มต้น (มุมมอง `Community` — DSH Market Pro)**: `https://dsh-market-pro.com/index.json` (มี Fastly/jsDelivr mirror สำรองและแคช ETag บนเครื่องในตัว) ดูแลแบบโอเพนซอร์สภายใต้สัญญาอนุญาต MIT โดย Bruce Van ไม่ได้สังกัด DeepSeek หรือ DSH Go และการมีชื่ออยู่ไม่ได้แปลว่าผ่านการตรวจความปลอดภัย มีหมวดหมู่ชัดเจน มี mirror ที่เข้าถึงได้จากจีน และรองรับทั้งแหล่ง npm กับ Git (การติดตั้งจาก Git ต้องให้โฮสต์เป้าหมายเข้าถึง GitHub ได้)
- **แหล่งชุมชนทางเลือก (มุมมอง `Community` — dshfind, สลับได้ในแตะเดียว)**: `https://api.dshfind.com/market/dsh-index.json` ครอบคลุมระบบนิเวศแพ็กเกจ npm วงกว้าง แต่การต่อตรงจากจีนแผ่นดินใหญ่อาจติดบล็อก ถ้าอยากให้ dshfind ค้นพบ ให้ติด topic `dsh-plugin` ที่คลัง GitHub สาธารณะและตรวจลิงก์ `repository` ในแพ็กเกจ npm ให้ตรงกัน (ระบบจะประมวลผลในรอบรีเฟรชถัดไปโดยไม่รับประกันเวลาแน่นอน และยังตรวจคีย์เวิร์ด `dsh-plugin` กับ `dsh-bundle` บน npm ด้วย) เกณฑ์การคัดเข้า (ณ ตุลาคม 2026): ระบบจำแนกได้ว่าเป็นปลั๊กอิน ไม่มีธงความเสี่ยง มี bundle เผยแพร่บน npm แล้ว ลิงก์ repository ย้อนกลับตรงกัน ชื่อแพ็กเกจและเลขเวอร์ชันเป๊ะถูกต้อง และไม่รวม `@deepseek-ai/*` ส่วนความเข้ากันได้ตอนรันไทม์ฝั่งตัวติดตั้งเป็นคนเช็ก และธงความเสี่ยงมาจากฝั่งตลาด

ค้นหาชื่อแพ็กเกจแบบตรงตัวใน format-1 index ใดก็ได้ (ค่าเริ่มต้นคือ DSH Market Pro เปลี่ยน `DSH_MARKET_INDEX_URL` ได้ตามต้องการ):

```sh
# Official market: https://dl.chimneys.ai/market/index.json
# DSH Market Pro (default community catalog): https://dsh-market-pro.com/index.json
# dshfind (switchable community catalog): https://api.dshfind.com/market/dsh-index.json
DSH_PLUGIN_PACKAGE_NAME=@your-scope/dsh-text-metrics \
DSH_MARKET_INDEX_URL=https://dsh-market-pro.com/index.json \
node --input-type=module <<'JS'
const response = await fetch(process.env.DSH_MARKET_INDEX_URL)
if (!response.ok) throw new Error(`index HTTP ${response.status}`)
const index = await response.json()
const entry = index.plugins?.find(p => p.name === process.env.DSH_PLUGIN_PACKAGE_NAME)
console.log(entry ? JSON.stringify(entry, null, 2) : 'Not in this index yet')
JS
```

สุดท้ายให้ลองค้นหาแพ็กเกจในแอป ตรวจหน้ามุมมองที่เปิดอยู่ แหล่งชุมชน เวอร์ชัน ประเภทแหล่งที่มา และโฮสต์เป้าหมาย (ถ้าเพิ่งเผยแพร่ให้ลากลงเพื่อรีเฟรชก่อน) จากนั้นติดตั้งแล้วสั่งเรียกเครื่องมือรอบใหม่ หน้าเว็บ แพ็กเกจบน npm รายการในดัชนี และการติดตั้งใช้งานได้ในแอปคือสี่สถานะที่แยกขาดจากกัน ให้ตรวจยืนยันทีละขั้น ถ้าอยากขึ้นตลาดทางการ ให้เปิด PR ที่ `dsh-go-market` ตาม[การเผยแพร่และขึ้นตลาด](market.md) ส่วนถ้าแหล่งชุมชนบุคคลที่สามยังไม่ขึ้นชื่อแพ็กเกจของคุณ ให้ติดต่อผู้ดูแลแหล่งนั้นพร้อม URL คลังสาธารณะ เลขเวอร์ชัน npm เป๊ะ ๆ และผลลัพธ์การคิวรีดัชนี โดยไม่ต้องส่งคำขอขึ้นตลาดมาที่ `dsh-Go`

## 8. การแก้ปัญหาเบื้องต้น

| อาการ | สิ่งที่ควรเช็กก่อน |
|---|---|
| ติดตั้งแล้วแต่ไม่เมาต์ | `dsh.bundle.patch`, ไฟล์ patch ใน tarball และฟิลด์ `name` ข้างในว่าตรงกับชื่อแพ็กเกจไหม |
| CLI ปฏิเสธเวอร์ชัน | เทียบ `dsh --version` กับ `engines.dsh` ทดสอบบนเวอร์ชันเป้าหมายก่อนค่อยปรับช่วง |
| `--load` ผ่านแต่โฮสต์จริงโหลดพลาด | profile จริง การหาโมดูล peer dependency และล็อก เพราะตัวเก็บรายการในเทสต์ไม่ใช่โฮสต์เต็มรูปแบบ |
| เครื่องมือทำงานสำเร็จแต่ไม่มีการ์ดขึ้น | ดู metadata ของการเรียกครั้งใหม่ ถ้า view โยน error หรือขนาดเกิน ระบบจะถอยกลับเป็น `{}` ตามกติกา |
| บางส่วนของการ์ดเป็นกล่องแทนที่ | รันตัวตรวจเพื่อดู JSON path ที่เป๊ะ แล้วแก้โหนดนั้นก่อนลองเรียกใหม่ |
| แก้โค้ดแล้วไม่มีผลอะไรเปลี่ยน | เช็กว่าเอนจินโหลดไฟล์จากตำแหน่งไหนจริง ๆ และพฤติกรรมการโหลดโมดูลซ้ำ |
| บนเว็บไซต์มีชื่อแต่ในแอปไม่ขึ้น | ลิงก์ย้อนกลับจาก npm, bundle, เลขเวอร์ชันเป๊ะ, ผลคิวรี format-1 index, มุมมอง/แหล่ง/ตัวกรองในแอป รวมถึงรอบอัปเดตตลาดทางการและการลากลงเพื่อรีเฟรช |

## แหล่งอ้างอิง

เทียบโครงสร้างโค้ดกับ[เริ่มต้นอย่างเร็ว](quickstart.md), [การรองรับโฮสต์](hosts.md), [เช็กลิสต์ตรวจสอบ](checklist.md), ตัว SDK และ[ตัวอย่างสภาพอากาศ](../../../examples/plugins/dsh-go-example-weather/)ในคลังนี้

พฤติกรรมของ bundle และ profile อธิบายไว้ใน[คู่มือการเผยแพร่ทางการของ DSH](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/publish.md) ตลาดทางการ: [dsh-go-market](https://github.com/ccch1mneyyy/dsh-go-market) แหล่งชุมชนบุคคลที่สาม: [DSH Market Pro / awesome-dsh-plugin-pro](https://github.com/bruc3van/awesome-dsh-plugin-pro) (MIT, Bruce Van) รวมถึง[เอกสารระบบค้นพบของ dshfind](https://github.com/hikariming/dshfind/blob/3ee8543f3ec60792cae0523d4a149cba0d68770c/README.zh-CN.md) และ[ตัวสร้างดัชนี](https://github.com/hikariming/dshfind/blob/3ee8543f3ec60792cae0523d4a149cba0d68770c/scripts/lib/dsh-index.mjs)
