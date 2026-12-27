# dsh_remote

ไคลเอนต์ Dart ล้วนสำหรับ [ds-harness-remote](https://github.com/liguobao/ds-harness-remote) (李国宝, MIT) เชื่อมต่อไปยัง API ของ DSH Harness บนโฮสต์ระยะไกลผ่าน Server Relay หรือเชื่อมต่อตรงผ่าน WebRTC DataChannel (LAN / P2P / TURN) เมื่อแอปจัดเตรียมสแต็ก WebRTC มาให้ โดยทั้งสองเส้นทางเข้ารหัสแบบ end-to-end ด้วย `Noise_IK_25519_ChaChaPoly_SHA256` ผลลัพธ์ที่ได้คือ `DshClient` ปกติจาก `package:dsh_client` ทำให้แชต, `watch`, การอนุมัติ, โมเดล และคีย์ทำงานเหมือนเอนจินในเครื่องทุกประการ

ขอบเขตโปรโตคอลที่รองรับ: Noise IK (`fixtures/crypto/v1/noise-ik.json`), การควบคุม/เจรจา (`fixtures/protocol/v1`), การค้นหา gateway รายโฮสต์, การส่งผ่าน Relay (Control WS และ `transport.relay.attach`), WebRTC แบบตรง/LAN/TURN (`WebRtcTransport` ผ่าน `peerConnector` ที่แอปส่งให้ พร้อมสลับกลับ Relay อัตโนมัติ), การถ่ายโอนแบบแบ่งชิ้น, ใบเสร็จไฟล์และการส่งไฟล์พื้นที่ทำงานแบบไบนารี, สแนปช็อตบทสนทนา, DSH Web ระยะไกล และการจับคู่อุปกรณ์ด้วย QR v1

## เริ่มใช้งานอย่างรวดเร็ว (แอป Flutter)

```yaml
dependencies:
  dsh_remote: {path: ../packages/dsh_remote}   # re-exports package:dsh_client
```

```dart
import 'package:dsh_remote/dsh_remote.dart';

// 1. Secrets go through your SecretStore (flutter_secure_storage).
class SecureStore implements SecretStore {
  final s = const FlutterSecureStorage();
  @override Future<String?> read(String k) => s.read(key: k);
  @override Future<void> write(String k, String v) => s.write(key: k, value: v);
  @override Future<void> delete(String k) => s.delete(key: k);
}

final account = RemoteAccount(
  secrets: SecureStore(),
  serverUrl: 'https://dsh.r2049.cn',   // default; any self-hosted origin works
  deviceName: 'Pixel 9 · DSH App',      // shown in the account's device list
  platform: 'dsh-app-android',
  clientVersion: appVersion,
);

// 2. Sign in (once; tokens persist and refresh themselves).
if (await account.currentUser() == null) {
  final login = await account.startLogin();          // QR / browser sign-in
  await launchUrl(login.loginUrl);                   // Custom Tab or browser
  final user = await login.result;                   // polls every 2 s
  // Self-hosted Server: await account.loginWithPassword(email, password);
}

// 3. Hosts.
final hosts = await account.listHosts();             // online, versions, fingerprint, trust

// 4. Connect: a ready DshClient (same API as local).
final client = await account.connectHost(
  hosts.firstWhere((h) => h.online),
  onState: (s) => ui.showConnection(s),              // connecting/connected/reconnecting/failed/closed
  confirmNewHost: (h) => ui.confirmFingerprint(h.name, h.fingerprint!),  // optional first-use prompt
);
final sessions = await client.listSessions();
client.watch(sessions.first.sessionId).listen(transcript.apply);
await client.prompt(sessionId, 'hi');
await client.close();                                // or account.logout()
```

## พื้นผิว API

### `RemoteAccount`: หนึ่งบัญชีบนหนึ่งเซิร์ฟเวอร์

| สมาชิก | หมายเหตุ |
|---|---|
| `RemoteAccount({required SecretStore secrets, Object? serverUrl, deviceName, platform, clientVersion, ...})` | `serverUrl` ค่าเริ่มต้นคือ `https://dsh.r2049.cn` จะถูกจัดรูปเป็น origin และอนุญาต HTTP แบบไม่เข้ารหัสเฉพาะ loopback หรือโฮสต์ส่วนตัว พื้นที่จัดเก็บแบ่งแยกตาม origin |
| `RemotePeerConnector? peerConnector` (ตั้งค่าได้), `onDirectFallback`, `directTimeout = 8 s` | สแต็ก WebRTC สำหรับเส้นทางตรง ถ้าเป็น `null` (ค่าเริ่มต้น) ทุกการเชื่อมต่อจะวิ่งบน Relay เหมือนเดิม ระบบจะอ่านค่านี้ทุกครั้งที่เชื่อมหรือเชื่อมใหม่ แพ็กเกจนี้ไม่มี WebRTC ในตัว แอปต้องอิมพลีเมนต์ `RemotePeerConnection` (flutter_webrtc) ส่วน `onDirectFallback` รายงานเหตุผลที่เส้นทางตรงตกกลับมาใช้เส้นทางสำรอง |
| `bool compactHistory` (ตั้งค่าได้, ค่าเริ่มต้น `false`) | จับค่าต่อไคลเอนต์ `connectHost` ใหม่หนึ่งตัว แล้วตั้งค่าซ้ำทุกครั้งที่เชื่อมใหม่พร้อมยืนยันตัวตนเมื่อโฮสต์ประกาศ `remote.history.compact.v1` การเปลี่ยนค่านี้ไม่เปลี่ยนโหมดประวัติหรือสตรีมที่เปิดอยู่ของไคลเอนต์เดิม ถ้าโฮสต์เลิกสนับสนุนโหมดกระชับบนไคลเอนต์แบบกระชับเดิมจะจบทันทีด้วย `HISTORY_MODE_CHANGED` แทนที่จะผสมรูปแบบแคชเข้าด้วยกัน |
| `Future<RemoteUser?> currentUser()` | กู้ข้อมูลรับรองที่เก็บไว้ คืน `null` เมื่อออกจากระบบหรือ refresh token หมดอายุ `RemoteUser.provider` คือผู้ให้บริการที่อุปกรณ์ใช้ล็อกอิน (`github`, `zhihu`, `password`, ...) หรือเป็น `null` สำหรับข้อมูลรับรองที่เก็บไว้ก่อนเริ่มบันทึกฟิลด์นี้ |
| `Future<List<OAuthProvider>> loginProviders()` | ผู้ให้บริการที่รองรับ QR ตามที่เซิร์ฟเวอร์กำหนด (`github`, `google`, `zhihu`, ...) จะว่างบนเซิร์ฟเวอร์ที่โฮสต์เอง |
| `Future<RemoteLogin> startLogin({String? providerId})` | การล็อกอินด้วย QR / เบราว์เซอร์ที่ **ไม่ต้องใช้ app URL scheme** ฟิลด์ได้แก่ `loginUrl` (เปิดลิงก์นี้), `expiresAt`, `providerId`, `result` (`Future<RemoteUser>`) และ `cancel()` ให้เก็บ `result` ทำงานค้างไว้ขณะเปิด Custom Tab การโพลจะเดินต่อเมื่อแอปกลับมาอยู่เบื้องหน้า web token ใช้ครั้งเดียวจะถูกใช้ลงทะเบียนอุปกรณ์นี้เพียงครั้งเดียวและไม่ถูกจัดเก็บ |
| `Future<RemoteUser> loginWithPassword(email, password)` | สำหรับเซิร์ฟเวอร์ที่โฮสต์เอง หรือบัญชีที่ได้รับเชิญบนเซิร์ฟเวอร์แบบโฮสต์ |
| `Future<void> logout({bool revokeDevice = true})` | ปิดการเชื่อมต่อและเพิกถอนอุปกรณ์บนเซิร์ฟเวอร์ (แบบ best effort) ลบ token ทั้งหมด และลบตัวตนด้วยเมื่อเพิกถอน แต่ยังคง host pin ไว้ |
| `Future<void> refresh()` / `Future<String> accessToken({forceRefresh})` | ปกติรีเฟรชอัตโนมัติ (ก่อนหมดอายุ 60 วินาที) แบบ single-flight เพราะ refresh token มีการหมุนเวียน และการใช้ตัวเก่าซ้ำจะเพิกถอนทั้งชุด |
| `Future<List<RemoteHost>> listHosts()` | ดึง descriptor ของทุกโฮสต์พร้อมกันแบบขนานเพื่อรายงาน identity key และสถานะความเชื่อถือ |
| `Future<bool> supportsPairing()`, `resolvePairing(scan)`, `claimPairing(offer, {deepseekUserId})` | การจับคู่อุปกรณ์ v1 (สแกน QR ของคอมพิวเตอร์ ดูด้านล่าง) |
| `Future<void> forgetHost(hostId)` | ลบ pin ทิ้ง ใช้หลังจากผู้ใช้ยืนยันแล้วว่าโฮสต์ติดตั้งใหม่จริงอย่างถูกต้อง |
| `Future<DshClient> connectHost(host, {onState, confirmNewHost, muxOptions, timeout = 30 s, tracer})` | ดูรายละเอียดด้านล่าง |
| `Stream<RemoteConnectionState> connectionStates`, `connectionState`, `activeClient` | ติดตามการเชื่อมต่อที่ใช้งานอยู่ ณ ขณะนั้น |
| `Future<void> close()` | ปิดการเชื่อมต่อที่ใช้งานอยู่และ HTTP client |

ฟิลด์ของ `RemoteHost`: `id`, `name` (ไม่น่าเชื่อถือ ต้อง escape ใน UI), `platform`, `online`, `harnessVersion` (DSH บนโฮสต์), `pluginVersion` (ds-harness-remote), `lastSeenAt`, `identityKey`, `fingerprint` (`ABCD EF01 2345`), `pinnedIdentityKey` และ `trust` (`pinned | unpinned | keyChanged | unknown`)

### `connectHost`

เมธอดนี้จะคืนค่าเมื่อ `$events` generation แรกพร้อมใช้งาน และจะโยน `RemoteConnectException(failure)` ใน 3 กรณี: ทันทีเมื่อเจอความล้มเหลวแบบสิ้นสุด (terminal), ทันทีเมื่อเจอ `HOST_OFFLINE` และกรณีอื่นเมื่อพ้น `timeout` ขั้นตอนเปิดการเชื่อมต่อมีดังนี้:

1. ดึง descriptor ของโฮสต์แล้วตรวจ **pin** การเชื่อมครั้งแรกจะตรึงคีย์หลังจาก `confirmNewHost` คืน `true` เมื่อส่ง callback นี้เข้ามา ไม่งั้นจะเชื่อถือเมื่อใช้ครั้งแรก (trust on first use) ถ้าคีย์เปลี่ยนจะ fail closed ทันทีด้วย `PEER_IDENTITY_MISMATCH` ตั้งแต่ยังไม่เปิดซ็อกเก็ต การล็อกอิน การเช็กอุปกรณ์กับ pin และการรีเฟรชยังคงวิ่งบนเซิร์ฟเวอร์บัญชี HTTP 429 หมายถึง rate limit ถึงแม้เนื้อหาคำตอบจะสื่อถึงการเพิกถอนก็ตาม ห้ามไปหมุนเวียนตัวตนอุปกรณ์เด็ดขาด
2. ค้นหา gateway ของโฮสต์บนเซิร์ฟเวอร์บัญชี (`GET /api/v1/routing/hosts/{hostId}`) สำหรับแพ็กเกจ standard และ Pro ให้ใช้ API origin ที่ยืนยันตัวตนแล้วคู่กับ Control URL ที่ตรงกันเป๊ะ ไม่ใช่ชื่อโฮสต์ที่ประกอบเอาเองจาก lane หรือ node ID เส้นทาง standard รุ่นเก่าที่ไม่มี endpoints หรือไม่มี discovery API จะยังคงใช้เซิร์ฟเวอร์ที่ตั้งค่าไว้เดิม ส่วนกรณีแจ้งชัดเจนว่าไม่พบอุปกรณ์ โฮสต์ออฟไลน์ สิทธิ์ไม่ผ่าน หรือ gateway ไม่ว่าง ไม่นับเป็นคำตอบรุ่นเก่า ให้คง Control การกู้คืน และข้อมูลรับรอง TURN เฉพาะการเชื่อมต่อไว้บน gateway ที่เลือก

   Control WebSocket: `hello` → `connect.request` → `connect.accepted` ถ้า token ถูกปฏิเสธจะรีเฟรชแล้วลองใหม่ 1 ครั้ง เมื่อ `connect.accepted` แนบการจัดสรร Relay มาด้วย (ทั้งเซิร์ฟเวอร์และโฮสต์อยู่บน `transport.relay.attach`) ไคลเอนต์จะเปิด data WebSocket ของโหนด ส่ง `relay.attach` พร้อมตั๋วใช้ครั้งเดียว รอ `relay.ready` แล้วประกาศ `transport.selected` หลังจากนั้น ciphertext กับ heartbeat ของโหนดจะวิ่งบนซ็อกเก็ตนี้ ส่วนแฮนด์เช็กอยู่บน Control socket ถ้าไม่มีการจัดสรร (เช่น `apps/server` ที่โฮสต์เอง หรือโฮสต์รุ่นก่อน 0.6.0) ทุกอย่างจะวิ่งบน Control socket ทั้งหมด

   **เส้นทางตรง** (เมื่อมี `peerConnector`): จะลอง ICE แบบตรงล้วนก่อน ถัดมาถ้าลองแบบ TURN ล้วนจะใช้อุโมงค์ Control ใหม่พร้อม ICE แบบ relay ล้วน ถ้า DataChannel ล่าสุดยังไม่เคยเปิดเลย Relay จะใช้อุโมงค์เดิมต่อได้ แต่ถ้าเคยเปิดแล้วค่อยพัง Relay ต้องเปิดอุโมงค์ใหม่ timeout ของ WebRTC ที่เจรจาไว้จำกัดไม่เกิน 15 วินาที ไคลเอนต์จะประกาศ `transport.selected` ก่อนเริ่ม Noise เพียงครั้งเดียวบนเส้นทางสุดท้ายที่เลือก
3. ทำ Noise IK ในฐานะผู้ริเริ่ม (initiator) คีย์ static ของโฮสต์ต้องตรงกับ pin และ prologue จะผูกการเชื่อมต่อเข้ากับ device id ทั้งสองฝั่ง
4. เรียก `harness.transport.describe` โฮสต์ต้องประกาศ `harness.remote.v3` (DSH 0.2.x Session V3) โฮสต์รุ่นเก่ากว่าหรือที่รองรับแค่ ApiProxy จะล้มเหลวด้วย `HARNESS_VERSION_INCOMPATIBLE` ขนาดข้อความเริ่มต้นที่ 4 MiB จะขยายเป็น 16 MiB สำหรับเซสชัน Noise นี้ได้ก็ต่อเมื่อมี `remote.secure.16m.v1` และคำตอบ `remote.secure.negotiate` ที่ตรงกันเท่านั้น
5. เมื่อมี `remote.history.compact.v1` ให้รอคำขอเข้ารหัส `remote.history.configure({compact: compactHistory})` และตรวจค่าที่สะท้อนกลับมาให้ตรงเป๊ะก่อนเปิดเผยเซสชันหรือเปิดสตรีม โฮสต์ที่ไม่รองรับจะไม่ถูกส่ง RPC ตั้งค่านี้ ตัวโฮสต์จะสรุปเฉพาะรายละเอียดเครื่องมือในประวัติ อีเวนต์สด การอนุมัติ และบันทึกต้นฉบับไม่เปลี่ยนแปลง โหมดแรกที่เจรจาผ่านจะถูกตรึงไว้ตลอดอายุของ `DshClient` ตัวเดียว (รวมถึงตอนเชื่อมใหม่อัตโนมัติ) เพื่อกันแคช transcript แบบเต็มกับแบบกระชับปนกัน: โฮสต์ที่ตอนแรกไม่รองรับจะอยู่โหมดเต็มต่อไปแม้ภายหลังได้ความสามารถเพิ่ม ขณะที่การสูญเสียการรองรับแบบกระชับจะจบไคลเอนต์แบบกระชับทันทีด้วย `HISTORY_MODE_CHANGED` การเปลี่ยนการตั้งค่าหรือกู้คืนจากข้อผิดพลาดนี้ต้องสร้างไคลเอนต์และ transcript ใหม่ อ้างอิงรูปแบบสายส่ง: [โปรโตคอลต้นน้ำ §17](https://github.com/liguobao/ds-harness-remote/blob/479b94341c0d0de63846f21d0fcca26997d158d1/docs/protocol.md#17-capability)

แคชเส้นทางที่สำเร็จไว้ 5 นาทีแยกตามเซิร์ฟเวอร์ บัญชี อุปกรณ์ไคลเอนต์ และโฮสต์ โดยการอ่านแคชไม่ต่ออายุให้ การปิด Control ด้วยโค้ด `1013 / rediscover gateway` เป๊ะมีลำดับความสำคัญเหนือการกู้ lease: ทิ้งเส้นทางเดิมแล้วสร้าง Noise ใหม่โดยไม่นับการย้ายครั้งนี้เป็นความล้มเหลวของเส้นทางตรง ความล้มเหลวตอนตั้งค่าที่ลองใหม่ได้ก็จะล้างเส้นทางที่แคชไว้เช่นกันแม้ไม่มีสัญญาณปิด

lease ที่ยืนยันแล้วช่วยให้ไคลเอนต์ต่อ Control ใหม่ได้ขณะที่ Relay socket แยกหรือ WebRTC DataChannel ยังมีชีวิตอยู่ โดยไม่ต้องเปลี่ยน Noise, RPC หรือ `$events` ถ้า data plane ขาดหรือการกู้คืนถูกปฏิเสธ mux จะเปิดอุโมงค์ใหม่และซิงก์สตรีมใหม่ ถึงไม่มี business RPC ตัว Control ก็ไม่หมดอายุ ตัว watchdog อิงตาม heartbeat ที่เจรจากันไว้ และการเปลี่ยนแปลง (mutation) ที่ไม่ทราบผลจะไม่ถูกรีเพลย์ซ้ำ

`session.networkDiagnostics` และ `session.inspectNetwork()` เปิดเผยจังหวะเวลาของเส้นทางที่เลือกและเมทาดาทา `peerNetwork` เสริม (`RemoteIpVersion`, `RemoteIceProtocol` ฝั่งเครื่อง/ระยะไกล) โดยใช้เฉพาะคู่ candidate ที่เลือกอยู่ในปัจจุบัน ที่อยู่ที่ขาดหรือเป็น mDNS จะคงเป็น unknown และไม่มีการเก็บที่อยู่ IP, SDP, URL หรือข้อมูลรับรองใดๆ ไว้ในสแนปช็อตเหล่านี้ เมทาดาทา ICE ไม่ได้อธิบาย Control WebSocket หรือตระกูล IP ของโหนด Relay ส่วน origin HTTP ส่วนตัวแบบ IPv6 ยอมรับเฉพาะ loopback, ULA (`fc00::/7`) และ link-local (`fe80::/10`) แบบ literal ขณะที่ IPv6 สาธารณะยังบังคับ HTTPS การตรวจความถูกต้องของที่อยู่ไม่ได้รับประกันการเราต์ link-local หรือการรองรับ interface scope

### สถานะการเชื่อมต่อ

```dart
enum RemoteConnectionPhase { connecting, connected, reconnecting, failed, closed }
class RemoteConnectionState { phase; hostId; RemoteFailure? failure; String? transport /* 'lan' | 'p2p' | 'turn' | 'relay' */; DateTime? at; }
class RemoteFailure { code; message; retryable; }
```

อ่านสถานะนี้ได้จาก `onState`, `account.connectionStates`, `client.remoteStates` หรือ `client.remoteCarrier!.state` ตัว `DshClient` เองยังคงรายงาน `DshConnectionState` และ `watch()` ยังปล่อย `ConnectionStateEvent` ตามเดิม ความล้มเหลวระยะไกลแบบสิ้นสุดจะถูกแมปเป็น `DshConnectionState.unauthorized`

| `failure.code` | ชนิด | แนวทาง UI ที่แนะนำ |
|---|---|---|
| `HOST_OFFLINE` | กำลังลองใหม่ | "โฮสต์ออฟไลน์" |
| `CONNECTION_FAILED`, `SECURE_CHANNEL_FAILED`, `RPC_TIMEOUT`, `TOKEN_EXPIRED`, `RATE_LIMITED` | กำลังลองใหม่ | "กำลังเชื่อมต่อใหม่…" |
| `ACCOUNT_AUTH_REQUIRED` | สิ้นสุด | ล็อกอินใหม่ |
| `PEER_IDENTITY_MISMATCH` | สิ้นสุด | แจ้งเตือนว่าคีย์เปลี่ยน และเสนอ `forgetHost` เฉพาะหลังยืนยันชัดเจนเท่านั้น |
| `HOST_NOT_TRUSTED` | สิ้นสุด | ปฏิเสธการยืนยันการใช้งานครั้งแรก |
| `CONNECTION_REPLACED` | สิ้นสุด | "ถูกใช้งานบนอุปกรณ์อื่น" พร้อมตัวเลือกเข้าควบคุมแทน |
| `CONNECTION_REJECTED`, `MEMBERSHIP_REQUIRED`, `DEVICE_NOT_FOUND`, `DEVICE_REVOKED` | สิ้นสุด | โฮสต์ปฏิเสธมือถือเครื่องนี้ / ถูกลบออกจากบัญชีแล้ว |
| `HARNESS_VERSION_INCOMPATIBLE` | สิ้นสุด | อัปเดต DSH (0.2.x) หรือปลั๊กอินบนโฮสต์ |

ความล้มเหลวแบบสิ้นสุดจะ **ค้างสถานะไว้**: ไคลเอนต์จะหยุดเชื่อมใหม่เพื่อไม่ให้แย่งการเชื่อมต่อกับอุปกรณ์อื่น หลังผู้ใช้แก้ต้นเหตุแล้วให้เรียก `client.remoteCarrier!.reconnect()`

### ข้อแตกต่างจากเอนจินในเครื่อง (API ของ `DshClient` เดียวกัน)

| | `dsh web` ในเครื่อง | อุโมงค์ระยะไกล |
|---|---|---|
| เอนด์พอยต์ | ทั้งหมด | `harnessRemoteAllowlist` แยกระหว่างการเรียกแบบ unary กับสตรีม สิทธิ์ฝั่งเครื่องไม่ได้แปลว่าโฮสต์ที่ต่ออยู่จะรองรับ การสร้างโฟลเดอร์ต้องมี `canCreateDirectory: true` จากรายการปัจจุบันด้วย |
| รายการสตรีมขาขึ้น (Uplink) | มี | **ไม่มี**: `MuxStream.supportsUplink == false` และ `send()` จะโยน `UnsupportedError` |
| ขนาด | HTTP body 300 MiB | การเรียกที่เกิน 2 MiB จะเริ่มบน `harness.remote.transfer.*` (ชิ้นละ 512 KiB สูงสุด 288 MiB) เฉพาะการอ่านแบบระบุชัดเท่านั้นที่ลองซ้ำได้ 1 ครั้งเมื่อโฮสต์คืน `RESPONSE_TOO_LARGE` และรองรับ transfer การเขียนและการดำเนินการที่ไม่รู้จักจะไม่รีเพลย์เด็ดขาด |
| ผลลัพธ์ไบนารี | multipart (ถูกปฏิเสธ) | `workspaceFiles/readBytes`, `officeToPdf/render` คืน `data` เป็นสตริง base64 |
| ความล้มเหลวของอุโมงค์ | HTTP 401/403/404 | การปฏิเสธจากโฮสต์ (`RPC_TIMEOUT`, `RATE_LIMITED`, `TERMINAL_DISABLED`, ...) จะเป็น `DshRemoteException` ที่มี `details.remote = true` ส่วนการเชื่อมต่อหลุดหรือครบกำหนดเวลาฝั่งเครื่องจะเป็น `DshTransportException` ซึ่งหมายความว่าไม่ทราบผลลัพธ์ อย่าลองส่งการเปลี่ยนแปลงซ้ำแบบสุ่มสี่สุ่มห้า |
| สตรีม | ไม่จำกัด | 16 สตรีมต่อการเชื่อมต่อ (ขีดจำกัดของโฮสต์) |
| `client.connection` | `DshConnection` | โยน `StateError` ให้ใช้ `client.remoteCarrier` แทน |

### ฟีเจอร์เสริมของโฮสต์

`listSessions()` ยังคืนเซสชันทั้งหมดตามเดิม ส่วน `listSessionsFor` จะใช้ `archivedFilter` ระดับบนสุดเฉพาะบนโฮสต์ที่รองรับ รวมถึงตอนผ่าน transfer เมื่อไม่มี session event แอป Go จะรีเฟรชรายการที่มองเห็นอยู่เบื้องหน้าระหว่างเชื่อมต่อ คำสั่ง `/compact` ธรรมดาจะใช้ `remote.compaction.async.v1` เมื่อพร้อมใช้งาน ให้บันทึกคำขอลงดิสก์ก่อนส่ง และกู้คืนคำขอที่ตอบรับแล้วแต่ยังไม่มี operation ID ได้ไม่เกิน 120 วินาทีโดยใช้ ID เดิม เมื่อได้รับมอบหมายแล้วให้สังเกตการณ์หรือสั่งยกเลิกการดำเนินการอย่างชัดเจนเท่านั้น

`speech/transcribe` ตั้งค่าเริ่มต้นไว้ที่ 180 วินาทีบวกเวลาถ่ายโอนสำหรับคลิปเสียงยาว โดยกำหนดเวลาแบบระบุชัดจะคุมกรอบการถ่ายโอนเสียงทั้งหมด `speech/follow` เป็นสตรีมไม่ใช่การเรียกแบบ unary ในแอป Go ผู้ใช้ต้องเลือกโฮสต์ที่เชื่อมต่ออยู่ด้วยตัวเองในหน้าตั้งค่าเสียง การรู้จำเสียงอัตโนมัติบนมือถือและการสลับโฮสต์ไม่ได้ถือเป็นการอนุญาตให้ส่งเสียงไปยังตัวรู้จำตัวใหม่

### การถ่ายโอนไฟล์พื้นที่ทำงาน

สำหรับ prompt เมธอด `tryStagePromptFile` ขอรับใบเสร็จ `fileUploads/upload` ที่ผูกกับเซสชันปลายทางได้ และให้ใช้เฉพาะใบเสร็จที่ไม่ว่างในเซสชันนั้นเท่านั้น ให้เลือกอัปโหลดเข้าพื้นที่ทำงานตั้งแต่ก่อนยิงคำขอสำหรับไฟล์ที่เกิน 30 MiB หรือเมื่อซองข้อมูลต้องใช้ความสามารถ transfer ที่ไม่มีอยู่ หลังจากนั้นจะสลับเส้นทางได้ก็ต่อเมื่อมีหลักฐานยืนยันชัดว่าไม่มีเอนด์พอยต์เท่านั้น การที่คำตอบหายหรือไม่ได้ใบเสร็จไม่นับเป็นเหตุให้สลับเส้นทาง

`client.uploadWorkspaceFile(sessionId, bytes, name: 'notes.md')` ใช้ RPC ระดับบนสุดของต้นน้ำคือ `workspace.upload.open/chunk/commit/abort` โดยส่งชิ้นข้อมูลเรียงลำดับบนการเชื่อมต่อที่ยืนยันตัวตนแล้วชุดเดียวตามขนาด `chunkBytes` ที่โฮสต์ประกาศ (1–65536 ไบต์) จากนั้นแนบ `path` ที่คืนกลับมาในข้อความ prompt โดยไม่ต้องสร้าง `fileReceiptId` ขึ้นมาเอง `client.supportsWorkspaceUpload` อิงตามการเชื่อมต่อปัจจุบัน ส่วนสิทธิ์ใช้ใบเสร็จแยกต่างหาก

ไม่มีเพดาน 20 MiB เพิ่มเติมฝั่งไคลเอนต์ ตัว carrier บังคับเพดานสูงสุดของโปรโตคอลที่ **1 GiB** ส่วนแอปคงงบไฟล์แนบปกติไว้ที่ **200 MiB** ตัวโฮสต์ยังคงเป็นผู้ตัดสินขีดจำกัดตามเวอร์ชัน/เส้นทางของตัวเอง (ค่าเริ่มต้น 20 MiB, สูงสุด 100 MiB สำหรับการเชื่อมต่อ Relay/TURN ที่เข้าเงื่อนไข และ 1 GiB สำหรับ LAN/P2P ที่ยืนยันแล้ว), พื้นที่ทำงานของเซสชันที่เขียนได้, ชื่อไฟล์ที่ปลอดภัย และการเผยแพร่ที่ไม่ชนกัน การถ่ายโอนที่ล้มเหลวจะถูก abort แบบ best-effort และไม่มีการรีเพลย์การเปลี่ยนแปลงอัตโนมัติหลัง timeout หรือเชื่อมใหม่ การ commit ที่ติด timeout อาจเผยแพร่ไฟล์ไปแล้วก็ได้

`workspace.read.binary.v1` กับ `workspace.download.binary.v1` แยกอิสระจากกัน `readFile` สตรีมชิ้นข้อมูลดิบไปยังผู้บริโภคพร้อม backpressure และเปิดชิ้นดาวน์โหลดขนาด 1 MiB เฉพาะเมื่อมี `workspace.download.chunk.1m.v1` เท่านั้น โฮสต์รุ่นเก่าและการระบุช่วงแบบเจาะจงยังคงใช้ windowed read ตามเดิม

อ้างอิงโปรโตคอล: [ds-harness-remote `7487b22b`](https://github.com/liguobao/ds-harness-remote/blob/7487b22b1412ff49baa55489b19bf40c1897e850/docs/protocol.md) (MIT)

### สแนปช็อตบทสนทนา

`RemoteSessionTransfer(client.remoteCarrier!.session!)` ผูกการสำรองและกู้คืนเซสชันเข้ากับการเชื่อมต่อ Noise ที่เปิดอยู่หนึ่งเส้น ให้ตรวจ `canExport` กับ `canImport` แยกกัน (`session.transfer.export.v1` / `session.transfer.import.v1`) `openExport` รับขอบเขตระดับเซสชันหรือพื้นที่ทำงาน `readSession` คืนไบต์ gzip ทึบแสงที่ตรวจผ่านแล้ว และ `closeExport` คืนแฮนเดิล ระบบบัฟเฟอร์ทีละเซสชันเดียว (บีบอัดแล้วไม่เกิน 8 MiB) จึงไม่ต้องใช้ไฟล์ชั่วคราวแบบข้อความธรรมดา

`restore` ตรวจความยาวกับ SHA-256 ที่บันทึกไว้ อัปโหลดชิ้นข้อมูลเรียงลำดับ และรอ `beforeCommit` เพื่อให้ผู้เรียกบันทึก device เป้าหมาย, batch และ request ID ลงถาวรได้ การยกเลิกหรือความล้มเหลวก่อน commit จะ abort แฮนเดิลทันที ถ้าผลลัพธ์ของ commit ไม่ทราบแน่ชัดจะโยน `SessionImportOutcomeUnknownException`: ให้เก็บรายการที่ค้างไว้แล้วสอบถาม `status` ด้วยตัวตนอุปกรณ์เดิมหลังเชื่อมใหม่ ค่า `null` หมายถึงไม่ทราบหรือหมดอายุ ไม่ใช่ใบอนุญาตให้ลองใหม่ ถ้า `workspaceAttached` เป็น `false` ยังหมายความว่ากู้ประวัติสำเร็จแล้ว ให้แสดง conversation ID ที่คืนมาแทนการนำเข้าซ้ำ การเปลี่ยนแปลงจะไม่ถูกรีเพลย์อัตโนมัติ เมื่อ commit หรือ status รายงาน `SESSION_TRANSFER_WRITE_FAILED` พร้อม `details.sessionId` ให้เก็บแยกไว้เป็น `partialSessionId` คู่กับตัวตนที่ค้างอยู่ สถานะนี้ไม่ใช่การนำเข้าที่เสร็จสมบูรณ์และไม่ใช่สิทธิ์ให้เริ่มใหม่ตั้งแต่ต้น

แอปเข้ารหัสสแนปช็อตและแค็ตตาล็อกไว้ในพื้นที่เก็บส่วนตัวโดยเก็บคีย์ในที่เก็บความลับของแพลตฟอร์ม การคัดลอกข้ามเครื่องใช้วิธีสำรองลงมือถือแล้วสลับโฮสต์เพื่อกู้คืน เพราะอุปกรณ์ไคลเอนต์หนึ่งเครื่องต่อได้ทีละหนึ่งโฮสต์เท่านั้น ไฟล์แนบและซอร์สไฟล์ในพื้นที่ทำงานไม่ได้ถูกโอนย้ายไปด้วย ดูรายละเอียดใน [โปรโตคอลโอนย้ายเซสชันต้นน้ำ](https://github.com/liguobao/ds-harness-remote/blob/main/docs/protocol.md#跨机器会话传输)

### DSH Web ระยะไกล

`RemoteDshWeb(session)` ใช้ความสามารถ `dsh.web.v1` ของการเชื่อมต่อปัจจุบัน `open()` คืนรากอุโมงค์ HTTPS ที่ผ่านการตรวจพร้อมสิทธิ์ใช้งานเฉพาะการดำเนินการ (grant) จากนั้น `takeExchangePage()` จะใช้ grant นั้นครั้งเดียวแล้วสร้างฟอร์มที่ส่งตัวเองอัตโนมัติให้ WebView โหลดที่ `exchangeBase` (origin เดียวกับอุโมงค์) เพื่อให้คำขอ POST ไปยัง `/__remote/session` พก origin ของอุโมงค์ไปด้วย เพราะการยิง POST เนทีฟ (Android `postUrl`, iOS URLRequest) อาจส่ง `Origin: null` แบบทึบแสงซึ่ง Worker จะปฏิเสธ จากนั้น WebView เดียวกันจะรับคุกกี้เซสชันแล้วตาม 303 ไปที่ `/` ห้ามใส่ grant ลงใน URL ล็อก หรือพื้นที่เก็บถาวร การรีเฟรชใช้ GET ที่รากตามปกติ ไม่ใช่ POST เดิม

`close()` อยู่บนเซสชัน Noise เดิมและถูกเรียงคิวให้จบก่อนการ open รอบถัดไปแม้ข้ามอินสแตนซ์ API ถ้าการแลกเปลี่ยนล้มเหลวหรือไม่แน่ชัดจะไม่รีเพลย์ ให้ปิดแล้วขอ grant ใหม่ ยึดความเชื่อถือตามราก HTTPS (รวมพอร์ต) ที่ `dsh.web.open` มอบหมายบนเซสชัน Noise ที่ยืนยันตัวตนแล้วปัจจุบัน แยกอิสระจาก Control gateway และจำกัดขอบเขตให้แคบลงได้ด้วย `trustedTunnelDomains` แบบระบุชัด WebView จะคง scheme โฮสต์ และพอร์ตจริงชุดเดิม `dshWebClockSkew` ผ่อนผันให้นาฬิกามือถือเดินเร็วกว่าได้สูงสุด 60 วินาที โดย Worker เป็นผู้บังคับวันหมดอายุจริง ส่วนการแลกฟอร์ม คุกกี้ รีไดเรกต์ และสตรีมมิ่งยังต้องตรวจรับบนเครื่องจริง

### การจับคู่อุปกรณ์ (สแกนโค้ดจากคอมพิวเตอร์)

อิงตาม `docs/device-pairing-v1.md` และ `docs/dsh-go-pairing-integration.md` ของต้นน้ำในฝั่งมือถือ:

1. `parsePairingScan(text)` พาร์สโค้ดสั้น `https://<server>/pair#v1.<ticket>` (หรือโค้ด JSON รุ่นเก่า) แบบเคร่งครัดโดยไม่เปิดลิงก์ แสดง `scan.origin` ให้ผู้ใช้เห็นก่อนส่งข้อมูลใดๆ ไปที่นั่น
2. `resolvePairing(scan)` ตรวจการค้นพบล็อกอิน (`capabilities.devicePairing == dsh-pairing-v1` และเพิ่ม `devicePairingQr == fragment-ticket-v1` สำหรับโค้ดสั้น) แล้วถอดตั๋วแบบอ่านอย่างเดียวบนเซิร์ฟเวอร์ โค้ดของเซิร์ฟเวอร์อื่นจะล้มเหลวด้วย `PAIRING_SERVER_MISMATCH` พร้อม `origin` ของมัน
3. หลังผู้ใช้ยืนยันคอมพิวเตอร์แล้ว (ชื่อและ `PairingDevice.fingerprint` เต็ม) `claimPairing` จะเคลมด้วยตัวตนอุปกรณ์นี้และคืน `RemotePairing.verificationCode` (ตัวเลข 8 หลัก) ผู้ใช้ต้องพิมพ์รหัสนี้ลงบนคอมพิวเตอร์ มือถือจะไม่กดยืนยันแทน
4. `RemotePairing.result` จะจบสมบูรณ์เมื่อเก็บข้อมูลรับรองของมือถือเครื่องนี้และตรึงคีย์ของโฮสต์เรียบร้อยแล้ว จากนั้นเรียก `listHosts` / `connectHost` ได้ตามปกติ กรณีล้มเหลวจะคืน `PAIRING_CODE_REJECTED` (ให้ลองครั้งเดียว), `PAIRING_EXPIRED`, `PAIRING_CANCELLED`, `PAIRING_ACCOUNT_CONFLICT` (ล็อกอินบัญชีอื่นอยู่และคงข้อมูลรับรองเดิมไว้), `PAIRING_IDENTITY_MISMATCH` หรือโค้ดจากเซิร์ฟเวอร์

คำขอ POST ของการเคลม, `mobile/status` และ `mobile/cancel` จะแนบ `X-DSH-Pairing-Proof` ที่คำนวณบนข้อความ JSON เป๊ะๆ ที่ส่งออกไป ส่วน `resolve` ส่งเฉพาะตั๋วโดยไม่มี proof (`pairingProof` ตรวจเทียบกับเวกเตอร์คงที่ของต้นน้ำใน `test/fixtures/pairing/proof_v1.json`) ถ้าคำตอบการเคลมหายไปสามารถกู้คืนได้ด้วยการส่งไบต์เดิมซ้ำ การโพล (ทุก 2.5 วินาที) จะ backoff เมื่อเจอ 429/503 และหยุดชั่วคราวผ่าน `RemotePairing.paused` ฟิลด์ `deepseekUserId` เป็นเมทาดาทาเสริมที่ไม่ได้ยืนยัน ไม่ใช่ข้อมูลรับรอง

## โมเดลความปลอดภัย

- ตัวตนอุปกรณ์ (X25519) และ token อยู่ใน `SecretStore` เท่านั้น ภายใต้คีย์ `dsh_remote.v1.<sha256(origin)[:24]>.{identity,credentials,pins}` รหัสผ่านและ web token จะไม่ถูกเก็บหรือลงล็อก และตัว tracer จะปิดบัง token, ตั๋ว Relay และ ciphertext ส่วนตั๋ว Relay จะส่งเฉพาะบน data socket ของโหนด ห้ามส่งบน Control socket
- Noise IK ยืนยันตัวตนทั้งสองฝั่งเทียบกับคีย์ที่เซิร์ฟเวอร์แจกจ่าย **E2EE ไม่สามารถป้องกันเซิร์ฟเวอร์ที่ประสงค์ร้ายในการติดต่อครั้งแรกได้**: การตรึงครั้งแรกเชื่อถือ descriptor ของเซิร์ฟเวอร์ และ fingerprint มีเพียง 48 บิต แต่หลังจากนั้น pin จะ fail closed เสมอ โฮสต์ต้นน้ำเชื่อถือไคลเอนต์ทุกตัวของบัญชีเดียวกันโดยอัตโนมัติ การยึดบัญชีได้จึงเท่ากับเข้าถึงโฮสต์ได้ ปัจจุบันยังไม่มี rekey (อยู่ในแผนงานต้นน้ำ)
- การป้องกัน replay: `counter` ของ Relay ต้องเท่ากับ nonce รับถัดไปของ Noise ข้อมูลซ้ำ สลับลำดับ ปลอมแปลง ชิ้นส่วนเสีย หรือชนิดข้อความที่ไม่รู้จักจะปิดแชนเนลทันที

## สถาปัตยกรรม

```
RemoteAccount ─ RemoteServerApi (REST /api/v1)
      │ connectHost
      ▼
RemoteTunnelCarrier (DshCarrier) ── DshClient / DshRpc / DshMux (package:dsh_client)
      │ RemoteHostSession per connection
      ▼
RemoteRpcClient (rpc.request/response/error, events, 128 pending, deadlines)
      ▼
SecureChannel (Noise IK initiator, DSHF fragments, ordered sends, fail closed)
      ▼
SecureHandshakeTransport ◀── RelayTransport (Control WS: hello, connect, handshake, ping/pong, signaling;
                         │    relay on the Control WS, or on the Relay node data WS when assigned)
                         ◀── WebRtcTransport (LAN / P2P / TURN: ciphertext on the DataChannel "dsh",
                                              signaling and handshake on RelayTransport's Control WS)
                                  ▼
                              RemotePeerConnection (implemented by the app over flutter_webrtc)
```

ทุกชั้นที่อยู่เหนือ `SecureHandshakeTransport` ไม่จำเป็นต้องรู้ว่าการเชื่อมต่อใช้เส้นทางไหน

ประสิทธิภาพ: การเข้ารหัสเป็น Dart ล้วน (`cryptography` 2.9 ChaCha20-Poly1305 และ X25519, `crypto` SHA-256/HMAC) ทำงานแบบซิงโครนัสบน isolate ที่เรียก บนเดสก์ท็อป JIT ทำความเร็วได้ราว 55 MB/s ข้อความ 4 MiB เลยใช้เวลาราว 75 ms ต่อขา ทราฟฟิกแชตแทบไม่กระทบ แต่การส่งรูปขนาดใหญ่บนมือถือสเปกต่ำอาจคุ้มที่จะย้ายเข้า isolate แยกในภายหลัง

## การทดสอบ

```bash
dart test                      # เวกเตอร์ Noise, ความสอดคล้องโปรโตคอล, DSHF, RTCH, เทสต์ carrier กับ Server+Host(+WebRTC) จำลอง
tool/e2e/run_e2e.sh            # สแต็กจริง, HOME/DSH_HOME ชั่วคราวแบบแยกส่วน, loopback เท่านั้น, ไม่ส่ง prompt
```

`run_e2e.sh` บันเดิล `apps/server` ต้นน้ำจากเช็กเอาต์ (`UPSTREAM` ค่าเริ่มต้น `../../.refs/ds-harness-remote-upstream`) ด้วย esbuild แล้วติดตั้ง `ds-harness-remote@$PLUGIN_VERSION` (ค่าเริ่มต้น 0.5.23) จาก npm หรือ `PLUGIN_SPEC` ลงในโปรไฟล์ DSH ใหม่และชี้โปรไฟล์นั้นมาที่เซิร์ฟเวอร์ในเครื่องด้วย `cordis.patch.yml` ของโปรไฟล์ (ปิด Terminal, Codex และ ACP ไว้ เพราะแพตช์ที่ติดมาฮาร์ดโค้ด `https://dsh.r2049.cn` จึงต้อง override) จากนั้นเตรียมข้อมูลรับรองโฮสต์ล่วงหน้า (`tool/e2e/provision-host.mjs` เพราะ CLI ของปลั๊กอินทำได้แค่ล็อกอินด้วย QR หรือโค้ด), สตาร์ต `dsh web` (เลือกเวอร์ชันด้วย `DSH_BIN`) แล้วรัน `test/live_remote_test.dart` เทสต์นี้ครอบคลุมการเชื่อมต่อ ดูรายการ/สร้าง/เปลี่ยนชื่อ/เก็บถาวรเซสชัน, live follow events, โมเดล/สิทธิ์/คีย์, พื้นที่ทำงาน, อีเวนต์โฮสต์, เส้นทาง transfer, การเชื่อมใหม่/ซิงก์ซ้ำ และการหมุนเวียน token เนื่องจากเซิร์ฟเวอร์โอเพนซอร์สไม่มีโหนด Relay การตั้ง `RELAY_ATTACH=1` จะ mount `tool/e2e/relay-node.ts` เพิ่มให้ (`tool/e2e/patch-relay-attach.mjs`) ทำให้เซิร์ฟเวอร์เจรจา `transport.relay.attach` และเทสต์จะตกทันทีถ้าทั้งสองฝั่งไม่ได้ attach ตอบ ping ของโหนด และส่งเฟรมผ่านโหนดนั้น โหมดนี้ต้องใช้ปลั๊กอินโฮสต์เวอร์ชัน 0.6.0

ทั้งโฮสต์ 0.5.23 ที่เผยแพร่แล้วและซอร์ส 0.6.0 เปิดเส้นทางรับสาย WebRTC ทั้งคู่ โดยโหลดเนทีฟ `@roamhq/wrtc` แบบ lazy แล้ว fallback ไปที่ werift ที่บันเดิลมา คอนฟิก STUN/TURN มาจากคำตอบ `/api/v1/turn/credentials` ของการเชื่อมต่อที่ได้รับอนุญาต ไม่ได้ฮาร์ดโค้ดไว้ในแอป

เซิร์ฟเวอร์โอเพนซอร์สก็รองรับเฉพาะ Relay เช่นกัน การตั้ง `WEBRTC=1` จะแพตช์ให้เจรจา `transport.lan/p2p/turn`, ส่ง `webrtcEnabled: true` และส่งต่อ `signal.*` / `transport.selected` เหมือนเซิร์ฟเวอร์แบบโฮสต์ (`tool/e2e/patch-webrtc.mjs` โดยไม่มีเซิร์ฟเวอร์ STUN หรือ TURN) ตัว Dart VM ไม่มีสแต็ก WebRTC เทสต์สดจึงยังต่อผ่าน Relay อยู่ แต่ถ้าตั้ง `SERVE=1` จะเปิดสแต็กค้างไว้แทน แล้วใช้ `tool/e2e/p2p_emulator.sh` รันบิลด์โพรบของแอป (`lib/dev/remote_p2p_probe_main.dart` พร้อม flutter_webrtc จริง) บนอีมูเลเตอร์ยิงเข้ามา โดยจะตกทันทีถ้าอุโมงค์ไม่ได้วิ่งเส้นทางตรงและโฮสต์ไม่ได้ผูกแชนเนล Noise เข้ากับ WebRTC ส่วน `PLUGIN_OPTIONAL=1` จะติดตั้ง `@roamhq/wrtc` เสริมของปลั๊กอิน (libwebrtc เนทีฟบนโฮสต์) ถ้าไม่ตั้งโฮสต์จะใช้ werift ที่บันเดิลมาแทน

`bin/remote_probe.dart` คือ CLI แบบโต้ตอบ: `--server`, `--email` (รหัสผ่านใน `DSH_REMOTE_PASSWORD`) หรือล็อกอินด้วย QR, ไฟล์ `--state`, `--create-session --cwd`, `--watch-seconds`, `--reconnect-test`, `--trace` ตัวนี้ไม่ส่ง prompt เด็ดขาด

ส่วนที่ยังไม่ได้ทดสอบสด: TURN, การทะลุ WAN/NAT, การสลับกลับ Relay เมื่อเส้นทางตรงพัง, การอนุมัติและคำถามผ่าน `$events` (ต้องใช้ prompt ของโมเดล ซึ่งครอบคลุมแล้วในเทสต์โฮสต์จำลอง), โฟลว์ QR บน `dsh.r2049.cn` จริง (ต้องใช้บัญชีจริง โค้ดตรงตามต้นน้ำ Android กับปลั๊กอินและรันกับเซิร์ฟเวอร์จำลองแล้ว) และพฤติกรรมบนเครื่องจริง

## สัญญาอนุญาตและการให้เครดิต

โปรโตคอล การแบ่งเฟรม การตรวจสอบ และตรรกะการเชื่อมต่อพอร์ตมาจาก ds-harness-remote, Copyright (c) 2026 DSH Remote contributors (MIT) อ่านข้อความฉบับเต็มได้ที่ [LICENSE-ds-harness-remote](LICENSE-ds-harness-remote) และไฟล์ที่พอร์ตมาทุกไฟล์ระบุแหล่งต้นน้ำไว้ชัดเจน ส่วนสเตตแมชีน Noise เป็นการอิมพลีเมนต์ของเราเองโดยได้รับความยินยอมจากผู้แต่ง และผ่านการตรวจเทียบกับเวกเตอร์มาตรฐานต้นน้ำแล้ว ฟิกซ์เจอร์ภายใต้ `test/fixtures` คัดลอกมาจากต้นน้ำ

อะแดปเตอร์แอป Flutter เสริมจะบันเดิลไลบรารี WebRTC เนทีฟมาด้วยแม้ปิดตัวเลือกเส้นทางตรง การให้เครดิตและประกาศต้นน้ำที่บันเดิลมาด้วยติดตามไว้ใน [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md) และ `app/assets/licenses/webrtc-150.7871.04.md`
