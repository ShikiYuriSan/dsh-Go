# แพตช์ความเข้ากันได้และขอบเขตสำหรับ Model Provider ต้นน้ำ

สรุปสัญญาความเข้ากันได้ระยะยาวในเอนจิน DSH สำหรับบริการโมเดลและ SDK ต้นน้ำ (`@earendil-works/pi-ai`, `@deepseek-ai/dsh-llm-deepseek`) แพตช์แต่ละตัวผูกกับสายกลางใน `runtime/patches/` (ลงทะเบียนตำแหน่งเดียวกันทั้ง Android และ OHOS) คู่กับไฟล์เทสต์ชื่อเดียวกัน ถ้าไม่มี `DSH_TEST_PREFIX` / `DSH_PREFIX` จริง unit test จะ skip และห้ามนับว่าผ่าน

## 1. หลักฐานการใช้แคชของ Bedrock Converse (`piai-bedrock-usage-evidence.diff`)

- **สัญญา**: `metadata.usage.inputTokens` ของ AWS Bedrock Converse ไม่รวมการอ่าน/เขียนแคช จำนวนอินพุตรวมคือ `inputTokens + cacheReadInputTokens + cacheWriteInputTokens`
- **พฤติกรรม**: ใน `observedPiUsage` จะส่งผ่าน `inputTokens`, `outputTokens`, `cacheReadInputTokens`, `cacheWriteInputTokens` จาก `metadata.usage` ผ่าน `field()` เข้าไปใน `reported` ค่า `0` ที่ระบุชัดจะคงไว้ ฟิลด์เสริมที่ไม่ได้ส่งมาก็ปล่อยว่างไว้ตามเดิม ไม่นับซ้ำจาก `totalTokens` หรือ `cacheDetails`
- **การตรวจสอบ**: `DSH_TEST_PREFIX=<prefix> node --test runtime/tests/piai-bedrock-usage-evidence.test.mjs`

## 2. บทบาทข้อความระบบของ Bailian / Qwen Chat (`piai-dashscope-system-role.diff`)

- **สัญญา**: เอนด์พอยต์ OpenAI Chat Completions ของ Bailian (百炼) และ Qwen (千问) กำหนดให้บทบาทข้อความระบบเป็น `system` (ปฏิเสธ `developer`) สำหรับโมเดลที่ประกาศความสามารถการคิด (`reasoningEfforts`) จึงต้องปิด `supportsDeveloperRole` อัตโนมัติ
- **ขอบเขตที่จับคู่** (พอร์ตเริ่มต้นของ HTTPS ตัวพิมพ์เล็ก/ใหญ่และ `:443` แบบระบุชัดถือว่าเท่ากัน):
  - `/compatible-mode/v1` (มี `/` ปิดท้ายหรือไม่ก็ได้): `dashscope.aliyuncs.com`, `dashscope-intl.aliyuncs.com`, `cn-hongkong.dashscope.aliyuncs.com`, `maas.qianwenaiapi.com`, `cn-beijing.maas.qianwenaiapi.com`, `{workspace}.{region}.maas.aliyuncs.com`
  - `/v1` (มี `/` ปิดท้ายหรือไม่ก็ได้): `coding.dashscope.aliyuncs.com`, `coding-intl.dashscope.aliyuncs.com` (Coding Plan)
- **ขอบเขตจำกัด**: ค่า `model.compat.supportsDeveloperRole` ที่ระบุชัดจะทับการตัดสินอัตโนมัติเสมอ โปรโตคอล Responses พอร์ตที่ไม่ใช่ค่าเริ่มต้น HTTP รวมถึงโดเมนและพาธอื่นๆ ไม่ได้รับผลกระทบ
- **การตรวจสอบ**: `DSH_TEST_PREFIX=<prefix> node --test runtime/tests/piai-dashscope-system-role.test.mjs`

## 3. ลายเซ็นการเรียกเครื่องมือของเอนด์พอยต์ Gemini ที่เข้ากันได้กับ OpenAI (`piai-google-tool-signature.diff`)

- **สัญญา**: ตอนรับสตรีมการเรียกเครื่องมือจากเอนด์พอยต์ Google ที่เข้ากันได้กับ OpenAI จะนำสตริงที่ไม่ว่างตัวแรกใน `extra_content.google.thought_signature` มาเก็บตามเดิมไว้ใน `thoughtSignature` (บันทึกถาวรผ่าน `replayState` ของ DSH)
- **ขอบเขตการรีเพลย์**: เมื่อรีเพลย์กลับไปยังเอนด์พอยต์ Google เดิม ระบบจะคืนลายเซ็นตามแต่ละการเรียก การเรียกแบบขนานที่ไม่มีลายเซ็นจะคงรูปเดิม และยังคงใช้ตรรกะเดิมของ pi-ai ในการแยกแยะ encrypted reasoning detail ของ OpenAI เพื่อกันการเติมข้ามเอนด์พอยต์ ประวัติเก่าที่ลายเซ็นหายไปแล้วจะไม่เติมย้อนหลัง
- **การตรวจสอบ**: `DSH_TEST_PREFIX=<prefix> node --test runtime/tests/piai-google-tool-signature.test.mjs`

## 4. ฟิลด์ `store` แบบทางเลือกของเอนด์พอยต์ Mistral เนทีฟ (`piai-mistral-openai-store.diff`)

- **สัญญา**: เฉพาะคำขอ OpenAI Chat Completions แบบกำหนดเองที่ยิงไปยัง `https://api.mistral.ai/v1` (มี `/` ปิดท้ายได้ พอร์ตเริ่มต้น) จะตั้ง `supportsStore` อัตโนมัติเป็น `false` เพื่อกันฝั่งเซิร์ฟเวอร์ปฏิเสธ `body.store: false` ด้วย 422
- **ขอบเขตจำกัด**: ค่า `model.compat.supportsStore` ที่ระบุชัดมาก่อนเสมอ ไม่ขยายขอบเขตไปถึง `/openai/v1/chat/completions` หรือพร็อกซีอื่น และไม่แก้ฟิลด์หรือที่อยู่อื่น
- **การตรวจสอบ**: `DSH_TEST_PREFIX=<prefix> node --test runtime/tests/piai-mistral-openai-store.test.mjs`

## 5. การเติม ID ที่หายไปของการเรียกเครื่องมือ (`piai-tool-call-id.diff`)

- **สัญญา**: ถ้าบริการที่เข้ากันได้กับ OpenAI แบบกำหนดเองส่งจนจบสตรีมแล้วยังไม่ให้ `id` ของการเรียกเครื่องมือ ตรงทางออก `toolcall_end` ของอะแดปเตอร์ pi-ai กลางอย่าง `toStreamChunks()` จะเติม `call_<epochMs>_<contentIndex>` ให้ เพื่อให้ `toolCallId` ของ `tool/call` และ `tool/result` ใน JSONL V4 ไม่ว่างและจับคู่กันได้
- **ขอบเขตจำกัด**: ID ปกติที่ส่งตามมาในสตรีมจะไม่ได้รับผลกระทบ และไม่ซ่อมล็อกเก่าที่เขียนเสียไปแล้ว
- **การตรวจสอบ**: `DSH_PREFIX=<prefix> node --test runtime/tests/piai-tool-call-id.test.mjs`

## 6. การโปรเจกต์คำขอสำหรับประวัติที่ชื่อเครื่องมือว่าง (`empty-tool-name-replay.diff`)

- **สัญญา**: เมื่อในประวัติมีการเรียกเครื่องมือที่ชื่อเป็น `""` พอดีคู่กับผลลัพธ์ error จะโปรเจกต์ `name` / `toolName` ที่ว่างเป็น `"unknown"` เฉพาะที่ทางออกส่งคำขอ 2 จุดเท่านั้น:
  - คอนเทกซ์การส่งของ pi-ai เมื่อ `model.api === "openai-completions"`
  - การโปรเจกต์ `assistant -> tool_use` ของ DeepSeek Messages
- **ขอบเขตจำกัด**: ชื่อที่ไม่ว่างจะไม่ถูก trim หรือเขียนใหม่ ID การเรียก อาร์กิวเมนต์ ข้อความ error ล็อกถาวร และ `replayState` คงเดิมทั้งหมด ไม่มีการลงทะเบียนหรือรันเครื่องมือใหม่
- **การตรวจสอบ**: `DSH_TEST_PREFIX=<prefix> node --test runtime/tests/empty-tool-name-replay.test.mjs`

## 7. การปฏิเสธคำตอบอย่างถูกต้องและเฟรมข้อผิดพลาดไร้ชื่อของ DeepSeek Messages

- **`deepseek-refusal.diff`**: จัดหมวด `message_delta.stop_reason === "refusal"` เป็น `kind: "error"` + `LlmError(code: "REFUSAL")` โดยส่ง `usage` สุดท้ายก่อนแล้วค่อย `finish` ไม่แนบ `replayState` แบบสำเร็จ ไม่ทริกเกอร์ `auth.onRequestError` และไม่ retry โดยค่าเริ่มต้น ส่วน reason อื่นที่ไม่รู้จักยังคงโยน `MALFORMED_RESPONSE` ตามเดิม
  - การตรวจสอบ: `DSH_PREFIX=<prefix> node --test runtime/tests/deepseek-refusal.test.mjs`
- **`deepseek-unnamed-stream-error.diff`**: เฟรม data ที่ไม่มีชื่อ SSE `event` และ JSON ไม่มี `type` ระดับบนสุด แต่มีสตริง `error.message` จะถูกส่งต่อไปยัง `providerError` ก่อนขั้นตอนตรวจ `type` ของ `parseSse` (หมวดเริ่มต้นเป็น `SERVER` แต่ `AUTH`/`QUOTA`/`RATE_LIMIT` ยังมีลำดับความสำคัญสูงกว่า) พร้อมเก็บข้อความ error จากเซิร์ฟเวอร์ไว้
  - การตรวจสอบ: `DSH_PREFIX=<prefix> node --test runtime/tests/deepseek-unnamed-error.test.mjs`

## 8. เกตตรวจด้วย CLI แบบแมนนวลสำหรับเส้นทาง OpenAI Responses กำหนดเอง

- **ทางเข้า**: `DSH_PREFIX=<prefix> [DSH_EVIDENCE_DIR=<empty-dir>] node runtime/tests/piai-responses-cli-live.mjs`
- **สิ่งที่ตรวจ**: จำลอง Responses SSE ผ่าน loopback ในเครื่อง ครอบคลุมตั้งแต่ function call arguments ที่แบ่งชิ้น → รันเครื่องมือ `todo_write` จริง → จับคู่ `call_id` ระหว่าง `function_call` กับ `function_call_output` ในรอบถัดไปอย่างเคร่งครัด → จบงานปกติ (มี watchdog 60 วินาทีคอยเก็บกวาด ไม่รวมอยู่ใน CI ค่าเริ่มต้น)
