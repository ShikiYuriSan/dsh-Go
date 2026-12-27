# @dsh-go/plugin-kit

[中文](README.md) · [English](README.en.md) · ไทย

ชุดเครื่องมือสำหรับนักพัฒนาปลั๊กอินเนทีฟของ dsh-go ไม่มี runtime dependency ใด ๆ ใช้ Node 22.19+ ไม่ได้เผยแพร่บน npm ให้อ้างอิงตรงจากรีโพนี้หรือคัดลอกเฉพาะไฟล์ที่ต้องใช้เข้าไปในปลั๊กอินของคุณได้เลย

| ส่วนประกอบ | จุดเริ่มต้น | หน้าที่ |
|---|---|---|
| ไทป์ | `types/index.d.ts` (`types/schema.d.ts` สร้างจาก schema) | ไทป์ TypeScript สำหรับ view, manifest, effect, `ctx.dshGo` และ `caps` |
| ตัวสร้างคอมโพเนนต์ | `stack()` `row()` `text()` `metric()` `chart()` `list()` `keyValue()` `progress()` `table()` `actions()` `image()` … `bind()` `action()` | สร้างโหนด JSON ธรรมดา พร้อมตัดพร็อพเพอร์ตี้ที่เป็น `undefined` ออกให้ |
| การ์ดเครื่องมือ | `toolCard(build)` | ห่อ `presentationMeta` ให้ปลอดภัย: ไม่โยน exception, JSON ไม่เสียรูป, ขนาด ≤ 8 KiB |
| ตรวจความสามารถ | `hasComponent` `hasSurface` `appAtLeast` `localize` `adaptView` | ลดระดับการแสดงผลตามความสามารถของแอปและภาษา |
| เอฟเฟกต์ | `effects.insert()` … `effects.deferred()`; `checkEffects` `checkPending` | สร้างอ็อบเจกต์ effect และตรวจค่าที่ handler คืนกลับด้วยโค้ดชุดเดียวกับบริดจ์ |
| โฮสต์จำลองสำหรับเทสต์ | `@dsh-go/plugin-kit/testing` → `createTestHost()` | รัน `apply(ctx)` โดยไม่ต้องสตาร์ต DSH: แปลง manifest, invoke, สร้าง view, ส่งข้อมูล และเอฟเฟกต์แบบเลื่อนเวลา ได้ผลลัพธ์ตรงกับบริดจ์จริง |
| ตัวตรวจสอบ | `bin/check.mjs`; `@dsh-go/plugin-kit/check` | ตรวจ manifest (ตัวพาร์สของบริดจ์) + ตรวจ view (คู่แฝดบรรทัดต่อบรรทัดของตัวพาร์สในแอป ใช้ถ้อยคำเดียวกับแอป) + `--load` สำหรับโหลดฝั่งโฮสต์ |
| Schema | `schema/*.schema.json` | นิยามโปรโตคอลและ view ที่เครื่องอ่านได้ ใช้ `lib/json-schema.js` ตรวจสอบตรงได้เลย |

## โฮสต์ 0.3 และโปรโตคอลเนทีฟ

ชุดเครื่องมือนี้กำหนดโครงสร้าง manifest ของ `dshGo`, view และข้อความบริดจ์ฝั่งแอป โดยไม่คัดลอกไทป์ Agent / Session ของเอนจินมาซ้ำ สำหรับ `ctx.agents` และ `SessionData` ใน 0.3.0-rc.2 ให้ใช้ไทป์สาธารณะจากแพ็กเกจเอนจินเป้าหมายโดยตรง โปรโตคอลเนทีฟเดิมยังคงเป็น v1 และ view ยังรองรับ v1 / v2 เช่นเดิม การย้ายรุ่นรอบนี้จึงไม่ต้องเปลี่ยน wire schema หรือไทป์ที่สร้างไว้ ส่วนการเพิ่มหน้าตั้งค่าบนเว็บเปลี่ยนจาก `settings.plugins.tab` ที่ถอดออกแล้วมาใช้ `settings.section` แทน ดูรายละเอียดการย้ายรุ่นใน[ความเข้ากันได้และเวอร์ชัน](../../docs/plugins/en/versions.md)

เทมเพลตยังคงช่วง 0.2.x เดิมไว้พร้อมเพิ่ม 0.3 เข้ามาด้วย `createTestHost()` จำลองเฉพาะรอยต่อของปลั๊กอินเนทีฟ ไม่ได้จำลอง `AgentRegistry` หรือ `SessionData` ครบชุด ปลั๊กอินที่เรียกใช้บริการเหล่านี้ยังต้องทดสอบกับโฮสต์จริง เป้าหมายการติดตั้งต้องตรงตามช่วง Node ของโฮสต์ 0.3 คือ `^24.22.3 || >=26.13.1` ขอบล่างของ Node ที่ชุดเครื่องมือนี้ต้องการไม่ถือเป็นขอบล่างของโฮสต์

## check

```sh
node sdk/plugin-kit/bin/check.mjs <โฟลเดอร์ปลั๊กอิน | package.json | view.json | -> [--load] [--json] [--lang en] [--budget toolCard|panel|strip] [--app x.y.z]
```

ตัวอย่างผลลัพธ์ (เมื่อรันด้วย `--lang en`):

```
dsh-go-example-quick 0.1.0
  Native UI shows (2 capsule(s) · 2 menu item(s))
  Host half loaded: 4 item(s) ready
```

```
broken-demo 0.0.1
  error /dsh/bundle/patch: Bundle patch file ./missing.yml not found
  Native UI shows (2 capsule(s) · 1 menu item(s) · 1 strip · 1 panel(s))
    error /dshGo/contributes/composer.actions/1/id: id a is already used by composer.actions
    note /dshGo/contributes/composer.actions/0/label: exceeds 10 characters for locale en-US; truncated
    note /dshGo/icon: Unknown icon; drawn as the default icon
  Host half loaded: 1 item(s) ready
    error /runtime/inject: ctx.inject(['dshGo?']) never runs: cordis has no optional syntax; write ['dshGo']
  View views/p.json (panel): renders, 3 problem(s)
    error view.children[0].type: Unknown component "gauge"; available: stack, row, text, …
    error view.children[1].value: Expected string or number
    note view.children[2].items[0].action: Action id "bad id" is invalid; this item is not tappable
```

| รหัสออก (Exit code) | ความหมาย |
|---|---|
| 0 | ไม่มี error (มี note/คำแนะนำได้) |
| 1 | มีบางรายการที่ไม่ทำงาน |
| 2 | ส่วนเนทีฟทั้งหมดไม่แสดงผล (manifest ไม่ถูกต้อง หรือโปรโตคอลไม่รองรับ), view ทั้งก้อนแสดงไม่ได้ หรือโหลดฝั่งโฮสต์ไม่ผ่าน |
| 3 | อ่านอินพุตไม่ได้ |

- ปัญหาของ manifest: พาธเป็น JSON Pointer เทียบจาก `package.json` พร้อมข้อความภาษาอังกฤษสำหรับนักพัฒนาจากบริดจ์ (หน้ารายละเอียดปลั๊กอินในแอปก็แสดงข้อความเดียวกันนี้) ส่วนข้อค้นพบจากตัวแอปเอง (เช่น ไม่รู้จักไอคอน) จะแสดงตามภาษาที่เลือก
- ปัญหาของ view: พาธและถ้อยคำตรงกับหน้ารายละเอียดปลั๊กอินในแอปแบบคำต่อคำ (`lib/messages.json` ซิงก์มาจากไฟล์ ARB ของแอป และฝั่งแอปก็รันเคสใน `test/parity/` ด้วยเช่นกัน)
- ความยาวข้อความวัดครบทั้งภาษาจีนและภาษาอังกฤษ ส่วน `--load` จะโหลดโค้ดของคุณใน `DSH_HOME` ชั่วคราวโดยไม่แตะโฟลเดอร์ DSH จริง

`--load` เริ่มจากคอนฟิกว่าง ตรวจสอบและเติมค่าเริ่มต้นผ่าน Standard Schema ของ `Config` ในปลั๊กอินเอง แล้วค่อยเรียก `apply` ถ้าไม่ได้ export `Config` ไว้ก็จะส่งอ็อบเจกต์ว่างเข้าไป เช่นเดียวกับโฮสต์จริง ตัวตรวจรับเฉพาะการตรวจสอบคอนฟิกแบบ synchronous เท่านั้น ถ้าฟิลด์บังคับไม่มีค่าเริ่มต้น การตรวจสอบโยน error หรือใช้ตัวตรวจแบบ async ระบบจะรายงานว่าโหลดไม่ผ่านและไม่เรียก `apply` ตัวตรวจไม่ได้อ่านไฟล์คอนฟิกบนโฮสต์ของผู้ใช้

ค่าพารามิเตอร์ต้องระบุให้ครบ: `--lang zh|en`, `--budget toolCard|panel|strip` และ `--app x.y.z` ถ้าพารามิเตอร์ผิดจะคืนรหัส 3 และเมื่อใส่ `--json` ก็ยังคงส่งออกอ็อบเจกต์ JSON วินิจฉัยที่พาร์สได้ ถ้าส่งหลายเป้าหมายจะตรวจแยกทีละรายการ และถ้าอ่าน stdin ไม่ได้ก็ยังไม่ขัดขวางการตรวจไฟล์ถัดไป ชื่อไฟล์ที่ขึ้นต้นด้วย `-` ให้วางหลัง `--` เช่น `node bin/check.mjs -- --view.json`

`package.json` ต้องเป็น JSON object เท่านั้น ถ้า `contributes.panels` ผิดรูปแบบ ระบบยังคงเก็บผลการวินิจฉัยจากบริดจ์ไว้ ส่วน static view ใช้กฎพาธภายในแพ็กเกจของบริดจ์ พาธนอกแพ็กเกจและ symlink ที่ปฏิเสธไปแล้วจะไม่โดนอ่านซ้ำเป็น App view อีก นี่เป็นข้อกำหนดเพื่อความสอดคล้องของตัวตรวจเท่านั้น ส่วน `--load` ยังคงรันโค้ดของปลั๊กอินจริงและไม่ใช่แซนด์บ็อกซ์

## โฮสต์จำลองสำหรับเทสต์

```js
import { createTestHost } from '@dsh-go/plugin-kit/testing'
import { apply } from '../lib/index.js'

const host = createTestHost({ dir: pluginDir, services: { sessions } })
apply(host.ctx)
host.contributions()                                                  // แถวข้อมูลที่แอปได้รับ
await host.invoke('translate', { context: { clipboard: 'hi' } })      // { effects, pending?, settled? }
await host.view('usage', { sessionId: 's1' })                         // { view, stats }
const feed = host.subscribe('today', { sessionId: 's1' })             // feed.data / feed.history
host.emitEvent('session/event', session, event)
```

## การดูแลรักษา

| สคริปต์ | รันเมื่อไหร่ |
|---|---|
| `node scripts/gen-types.mjs` | เมื่อแก้ schema |
| `node scripts/sync-bridge.mjs` | เมื่อแก้ `runtime/bridge/dsh-go-bridge/lib/native/{limits,util,effects,manifest,capabilities}.js` ของบริดจ์ |
| `node scripts/sync-messages.mjs` | เมื่อแก้ไฟล์ ARB หมวด `view` / `plugview` ของแอป |
| `node scripts/gen-parity.mjs` | เมื่อแก้ `lib/view-check.js` (หลังตัวพาร์สของแอปเปลี่ยน) ให้รีวิว diff ก่อนคอมมิต |
| `node scripts/sync-skill.mjs` | เมื่อมีรายการด้านบนเปลี่ยน หรือแก้ `skill/`: สร้างสกิล `dsh-go-plugin` ที่ติดมากับแอปใหม่ |
| `scripts/wire-check.sh` | เมื่ออยากตรวจ schema กับแพ็กเก็ตบริดจ์จริง: รัน integration test ของโปรโตคอลและตัวอย่าง end-to-end ผ่านพร็อกซีบันทึกแล้วตรวจทีละข้อความ |

`npm test` (`node --test`) จะเช็กด้วยว่าไฟล์ที่สร้างจากสคริปต์ข้างบนล้าสมัยหรือยัง ส่วนการตรวจไทป์ต้องรัน `npm install` ก่อน (ลงแค่ devDependency `typescript` ตัวเดียว)

## สัญญาอนุญาต

MIT © DSH-TUI (ccch1mneyyy)
