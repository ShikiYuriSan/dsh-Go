# ค่าคงตัวข้ามเลเยอร์ของเอนจินและรันไทม์

สรุปค่าคงตัวของรันไทม์ระยะยาวที่พาดผ่าน App, Bridge, แพตช์เอนจิน หรือชั้นคอนเทนเนอร์ ก่อนแก้โมดูลที่เกี่ยวข้องต้องตรวจสัญญาทั้งสองฝั่งไปพร้อมกัน

## 1. ขอบเขตรอบสนทนาเมื่อบทพูดดูหน้าจอของเพื่อนคู่ใจเข้าสู่เซสชันบนโฮสต์

แพตช์ที่เกี่ยวข้อง: `companion-screen-lines.diff`, `companion-screen-lines-rpc.diff` บริการบริดจ์ร่วม: `dshGoCompanionScreenLines` (ใช้ร่วมกันทั้ง HTTP และ Relay RPC)

- **บทบาทและทางเข้าโปรโตคอล**:
  - ใช้เฉพาะโหมดเต็มเพื่อบันทึกบทพูดดูหน้าจอที่พูดออกไปแล้วลงในประวัติ assistant อย่างเป็นทางการของ Session ที่ผูกไว้ ไม่นับเป็นอินพุตผู้ใช้ ไม่รันเครื่องมือ และไม่ยิงคำขอโมเดลใหม่ โหมดเบาไม่ผ่านเส้นทางนี้
  - HTTP/SSH วิ่งผ่านเส้นทาง HTTP ของบริดจ์ ส่วน Relay วิ่งผ่านสาขาใหม่ของ discriminated union `SessionPromptRequest` คือ `kind: "companion-screen-line"` (ส่งเฉพาะ `sessionId/id/text/saidAtUtc/source`) ฝั่ง Gateway บังคับตรวจว่า `Peer` จริงคือ owner (ห้ามใช้ `principalOf(...) === undefined` แทน)
- **ลำดับการส่งและการตัดซ้ำฝั่ง App**:
  - ภายในรุ่น visit / โฮสต์ / client / Session ที่ผูกไว้ชุดเดียวกัน จะต่อคิวส่งเรียงลำดับต่อจาก Future ของข้อความก่อนหน้า แต่ละประโยคจะลงบันทึกในเครื่องมือถือก่อน ถ้าเกิดข้อยกเว้นให้กลืนไว้โดยไม่ลองใหม่ และพอสลับโฮสต์/ตัวละคร/การผูก ประโยคเก่าที่ยังไม่ได้ส่งจะทิ้งทันที
  - ก่อนผูกโหมดเต็มครั้งแรก จะสแนปช็อตเฉพาะรายการ `screen::UUID` ที่ยังไม่ผูกแบบต่อเนื่อง สูงสุดไม่เกิน 8 ประโยค และย้อนหลังได้ไม่เกิน 30 นาทีก่อนอินพุตจริงข้อความแรกของผู้ใช้ ต้องให้ `beforeDeliver` ของคำขอจริงทำ `preparePhone` ให้เสร็จก่อน แล้วค่อยเติมบทพูดทีละประโยค จากนั้นถึงปล่อยข้อความผู้ใช้ (ถ้าเติมก่อนจะติด `memory-context-stale` 409)
  - ตอนกด「เริ่มใหม่」หรือสร้าง Session ใหม่ ก่อนเผยแพร่จะลองยิง `POST /dsh-go/v1/companion/phone-memory/bind` (`sessionId/archiveId/controlRevision/historyAfterSeq`) และเก็บหมายเลขลำดับตัดยอดของฝั่งมือถือไว้ใน binding เพื่อกัน `screen::` ที่ยังไม่ผูกจากห้องเก่าไหลปนเข้าห้องใหม่ การเริ่มใหม่จะสร้างและบันทึก binding ใหม่ก่อน แล้วค่อยเก็บถาวร Session เดิม
- **ขอบเขตการเขียนและสถานะตอบกลับฝั่งเอนจิน**:
  - `dshGoAppendScreenLine(line)` คืนค่า `{ok: true, status}`: `appended` (ตอน idle เขียนลงดิสก์แบบซิงโครนัสผ่าน `runMaintenance`), `queued` (ตอนกำลังทำงานจะเข้า Map ในโพรเซส ยังไม่ใช่ใบเสร็จว่าลงดิสก์แล้ว), `duplicate` (ตัดซ้ำตาม id `screen:`), `dropped` (พรีเซ็ต/สิทธิ์ความเป็นเจ้าของ/วงจรชีวิต/เงื่อนไขการเขียนไม่ผ่านหรือล้มเหลว ไม่ลองใหม่)
  - `dshGoDrainScreenLines()` ต้องเติมล็อกให้จบแบบซิงโครนัสแล้วเริ่ม `sessions.flush()` (ฮุกขอบเขตของ driver ไม่ await flush เพื่อกันการแทรกคิวระหว่างการระบายข้อมูลกับการ claim inbox รอบถัดไป) เขียนได้เฉพาะตอนที่ `turnBoundaryOf(session).openTurnStartSeq === null`, `inbox.claimed` ว่าง และพรีเซ็ตยังคงเป็น `dsh-go-companion-full`
  - แต่ละประโยคเรียงตาม `saidAtUtc` จากน้อยไปมากแล้วเขียนเป็นซอง JSONL ครบชุด: `turn/start` → `step/start(1)` → (ถ้า surface ว่างให้เติม `createSystemMessage('')`) → `assistant/message(surfaceOp: 'append')` → `step/end` → `turn/end`
- **การตรวจสอบ**: `DSH_PREFIX=<prefix> node --test runtime/tests/companion-screen-lines.test.mjs runtime/tests/companion-prompt-context.test.mjs`, `packages/dsh_remote/test/remote_client_test.dart`, `app/test/companion/companion_agent_visit_test.dart`

## 2. ขอบเขตการยืนยันงานตั้งเวลา (เครื่องมือผู้ช่วย vs Remote บน UI)

- **กติกา** (ตรงตาม DSH ทางการ `0.2.2-rc.1`):
  - **มี `actor` (เครื่องมือผู้ช่วย `schedule_create` / แก้ไข)**: ต้องให้ผู้ใช้ยืนยันรายละเอียดงานครบถ้วนก่อนค่อยเข้าคิวบันทึกแบบเรียงลำดับ (ระหว่างรอยืนยันไม่ถือล็อกคิวเขียน) ถ้าปฏิเสธ ยกเลิก หมดเวลา บริการหยุด หรือไม่มีหน้าจอยืนยัน ก็จะไม่บันทึก การอนุมัติมีผลเฉพาะการเปลี่ยนแปลงครั้งนั้น ส่วน subagent จะถูกปฏิเสธตั้งแต่ `runForCaller`
  - **ไม่มี `actor` (ผู้ใช้สั่งผ่าน UI ทาง Remote `schedule.create` / `edit` / `run`)**: ไม่เด้งหน้าต่างยืนยัน ส่งบันทึกตรงเลย แต่ยังใช้การตรวจสิทธิ์การลบ เป้าหมาย เวลาในอนาคต และการเช็กชนกันด้วย `expectedUpdatedAt` ร่วมกับเส้นทางผู้ช่วย
- **เหตุผล**: ข้อมูลยืนยันตัวตนของหน้าเว็บเก็บเป็นข้อความธรรมดาอยู่ที่ `~/.dsh/.credentials.yaml` โพรเซสในเครื่องที่เรียก Remote ได้โดยตรงก็สามารถตอบยืนยันผ่าน `$events/result` ได้เหมือนกัน การใส่หน้าต่างยืนยันในเส้นทางที่ไม่มี actor จึงกันผู้ถือข้อมูลลับไม่ได้ แถมยังทำให้การกดบันทึกตรงจากหน้าเว็บทางการพังไปด้วย
- **การตรวจสอบ**: `DSH_PREFIX=<prefix> node --test runtime/tests/schedule-authorization.test.mjs`, `runtime/tests/schedule-remote-origin-live.mjs`, `runtime/tests/schedule-tool-web-live.mjs`

## 3. ขอบเขตการผูกที่เก็บข้อมูลมือถือใน tawcroot (`runtime/tawcroot/bind-aware-oracle.diff`)

- **เงื่อนไขที่ทริกเกอร์**: เมื่ออนุญาตให้ผูกที่เก็บข้อมูลมือถือไว้ที่ `/sdcard` โดยมี `/root/手机存储` เป็นซิมลิงก์ชี้ไปยังตำแหน่งนั้น แต่ใน rootfs มีไดเรกทอรีตัวคั่นชื่อซ้ำ `/sdcard` ที่ค้นไม่ได้ค้างอยู่ (เช่น ไดเรกทอรี glue โหมด `000` ที่หลงเหลือจากตอน PRoot ปิดตัวผิดปกติ) การแตกเส้นทางล่วงหน้าของ `prod_readlink` เดิมจะคืน `EACCES`
- **ค่าคงตัว**: เมื่อ `prod_readlink` เจอเป้าหมาย bind ที่เปิดใช้งานอยู่หรือซับพาธของมัน จะหยุดค้นใน rootfs shadow แล้วใช้สาขาหยุดแบบ ENOENT เดิมเพื่อเก็บ suffix ไว้ ให้ชั้นเราต์ bind ขั้นสุดท้ายเป็นคนเลือก fd และตรวจสิทธิ์อ่านอย่างเดียว ไม่สร้าง bind เพิ่ม และไม่เปลี่ยนความหมายของ `NOFOLLOW/lstat/readlink` หรือสิทธิ์ไฟล์
- **การบิลด์และตรวจสอบ**: ทุกครั้งที่อัปเดต tawc pin ต้นน้ำต้องเช็กความไม่ซ้ำของฮังก์เก่าทั้งหมด manifest `sourcePatches` จะบันทึกพาธ diff ในเครื่องและ SHA256 ตามลำดับ
  - `python3 -m unittest discover -s runtime/tests -p test_tawcroot_build.py`
  - `python3 runtime/tawcroot/build.py --archive <pinned-tawc.zip> --offline --ndk <ndk-path>`
