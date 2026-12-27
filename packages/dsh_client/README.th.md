# dsh_client

ไคลเอนต์ Dart ล้วนสำหรับ API ของ DeepSeek Harness `dsh web` (เอนจินที่ตรึงไว้ปัจจุบัน: DSH 0.3.0-rc.2 โดยมีฟิกซ์เจอร์ฐานที่จับไว้ใน `test/fixtures/`)

## เลเยอร์ต่างๆ

| เลเยอร์ | บทบาท |
|---|---|
| `DshCarrier` | ชั้นส่งข้อมูลแบบถอดเปลี่ยนได้: การเรียกแบบ unary ร่วมกับลิงก์ที่มัลติเพล็กซ์สตรีมเชิงตรรกะ |
| `DshHttpCarrier` (ค่าเริ่มต้น) | `DshConnection` (ล็อกอินด้วย launch-token, คุกกี้, แทนที่ `Host`, ไม่ส่ง `Origin`), `POST /api/<endpoint>`, WebSocket `/api/remote.mux` |
| `DshRpc` | `call(endpoint, args)` → `{ok, value \| error}` |
| `DshMux` | แฮนด์เช็กพร้อมใช้งานของ `$events`, รุ่นการเชื่อมต่อ (generations), backoff ตอนเชื่อมใหม่, เปิดสตรีมใหม่/ซิงก์ซ้ำ, รายการรออนุมัติ |
| `DshClient` | API สำหรับแอป: `connect`, `listSessions`, `createSession`, `watch`, `prompt`, `cancel`, `history`, `respondApproval`, `answerQuestion`, `listModels`, `setModel`, `setProviderKey`, `archiveSession`, `watchWorkspaces`, `hostEvents`, `renameSession`, `setPermissionPreset`, `executeCommand`, `close`, ... |
| `ChatTranscript` | ตัวลดรูปทางเลือกเสริมสำหรับแปลงอีเวนต์เป็นรายการแชต |

## Carrier

```dart
// เอนจินในเครื่อง (เหมือนเดิม):
final local = await DshClient.connect(launchUrl: 'dsh web: http://127.0.0.1:3080/?token=…');

// carrier อื่นใดก็ได้ เช่น อุโมงค์ระยะไกลแบบเข้ารหัสจาก package:dsh_remote:
final client = await DshClient.connectCarrier(myCarrier);   // หรือ DshClient.withCarrier(myCarrier)
```

carrier หนึ่งตัวต้องอิมพลีเมนต์:

- `call(endpoint, args)`: คืน `RpcOk` / `RpcError` สำหรับผลลัพธ์จากโฮสต์ และโยนข้อยกเว้นเมื่อเกิดความผิดพลาดระดับ carrier
- `openLink(options)`: คืน `DshMuxLink` โดยลิงก์จะส่งมอบเฟรม `{type: item|end|error, streamId, ...}` ให้สตรีมที่เปิดผ่าน `open(streamId, endpoint, {args})` รองรับ `cancel(streamId)` และรายงานการขาดของตัวเองครั้งเดียวผ่าน `onLost`

`DshMux` จัดการทุกอย่างที่อยู่เหนือลิงก์เดี่ยวให้ทั้งหมด carrier ตัวใหม่จึงได้ระบบเชื่อมใหม่ generation และการซิงก์ `watch()` ซ้ำมาใช้ฟรีเลย

carrier ยังจำกัดพื้นผิวที่รองรับให้แคบลงได้ด้วย:

- `supportsUplink`: เมื่อเป็น `false` การเรียก `MuxStream.send` จะโยน `UnsupportedError`
- `allowsEndpoint` และ `DshClient.supportsEndpoint` รายงานเฉพาะเส้นทางฝั่งเครื่องเท่านั้น โฮสต์รุ่นเก่ายังอาจปฏิเสธเมธอดได้ สำหรับฟีเจอร์เสริมให้ใช้ `client.isOptionalEndpointAbsent(error, endpoint)` แทนการดักจับ `METHOD_NOT_ALLOWED` แบบเหมาเข่ง
- `DshCarrierRefusedException(code)`: carrier จะโยนข้อยกเว้นนี้จาก `openLink` เมื่อมีเพียงการดำเนินการจากผู้ใช้เท่านั้นที่แก้ได้ จากนั้น mux จะหยุดที่สถานะ `DshConnectionState.unauthorized` (เหมือน HTTP 401/403) จนกว่าจะเรียก `mux.reconnect()`

`listSessions()` รวมทั้งแถวที่เก็บถาวรและ subagent ไว้ด้วย ส่วน `listSessionsFor` จะขอเพียงพาร์ทิชันเดียวถ้า carrier กับโฮสต์รองรับการกรอง มิฉะนั้นจะคืนรายการทั้งหมด ห้ามนำผลลัพธ์ของพาร์ทิชันเดียวไปเขียนทับแคชรวมทุกเซสชัน

`tryStagePromptFile` คืนใบเสร็จที่ผูกกับเซสชัน หรือคืน `null` เมื่อปลอดภัยที่จะใช้พาธพื้นที่ทำงานแทน การไม่ได้รับคำตอบถือเป็นข้อผิดพลาด ไม่ใช่สัญญาณให้ fallback ส่วน `readFile` รองรับการอ่านดาวน์โหลดไบนารีแบบทีละส่วนได้ โดย carrier เดิมยังคงใช้ HTTP และ windowed read แบบเดิม

`DshClient.connection` ใช้ได้เฉพาะบน HTTP carrier เท่านั้น บน carrier อื่นจะโยน `StateError`

## การทดสอบ

```bash
dart test -x live                                   # ฟิกซ์เจอร์, transcript, โฮสต์ HTTP จำลอง, carrier ในหน่วยความจำ
DSH_LIVE_URL='<dsh web launch URL>' dart test test/live_test.dart   # ทดสอบกับ dsh web จริงโดยไม่ส่ง prompt
dart run bin/probe.dart --url '<launch url>' --list-only
```
