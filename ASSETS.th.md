# สื่อแบรนด์และมาสคอต

[中文](ASSETS.md)

ซอร์สโค้ดของ DSH Go เผยแพร่ภายใต้สัญญาอนุญาต AGPL-3.0 (ดูใน [LICENSE](LICENSE)) แต่สื่อแบรนด์และงานศิลป์ด้านล่างนี้**ไม่ได้อยู่ในขอบเขตสัญญาอนุญาต AGPL-3.0** ลิขสิทธิ์เป็นของ ccch1mneyyy (DSH-TUI) และสงวนลิขสิทธิ์ทั้งหมด

คุณนำสื่อเหล่านี้ไปใช้เพื่อบิลด์ ทดสอบ และรันรีโพนี้ได้ แต่ถ้าจะนำไปเผยแพร่ต่อในฐานะรุ่นดัดแปลงหรืองานต่อยอด ให้เปลี่ยนไปใช้ชื่อและสื่อของคุณเอง

| สื่อ | ตำแหน่งไฟล์ | ที่มา |
|---|---|---|
| สัญลักษณ์แบรนด์ DSH Go (หางวาฬกับฟองอากาศ) | `app/assets/brand/` รวมถึงไฟล์ที่สร้างจากชุดนี้ ได้แก่ `app/lib/ui/shell/brand_glyph.g.dart`, ไอคอนเปิดแอป `app/android/app/src/main/res/mipmap-*/`, `drawable/ic_launcher_*` และฝั่ง HarmonyOS ที่ `app/ohos/AppScope/resources/base/media/`, `app/ohos/entry/src/main/resources/base/media/` (`tooling/ohos/make-launcher-icons.py`) | กราฟิกแบรนด์ของ DSH Go เอง |
| Deepy วาฬน้อย (สัตว์เลี้ยงพิกเซล) | ไฟล์ต้นฉบับ `app/tool/pet_src/deepy-whale/` และแพ็กสัตว์เลี้ยง `app/assets/pets/deepy-whale/` | มาสคอตของ DSH-TUI ไฟล์ต้นฉบับทำตามรูปแบบชุดธีมของ [Clawd on Desk](https://github.com/rullerzhou-afk/clawd-on-desk) โดยอิงแค่รูปแบบโครงสร้างเท่านั้น |
| ปลาชมพู (สัตว์เลี้ยงครึ่งตัว) | ภาพต้นฉบับและสคริปต์สร้าง `app/tool/pet_src/pink-fish/` และแพ็กสัตว์เลี้ยง `app/assets/pets/pink-fish/` | คาแรกเตอร์ออริจินัลที่ ccch1mneyyy สร้างด้วย AI โดยเฟรมแอนิเมชันวาดทีละเฟรมทับบนภาพต้นฉบับด้วย GPT image generation |
| สาวน้อยวาฬ (สติกเกอร์พิกเซลสาวน้อยวาฬ) | ไฟล์ต้นฉบับ `app/tool/pet_src/whale-girl/` (`index.html` คือหน้าต้นฉบับจาก https://dshtui.com/pets/whale-girl-emoji/ ที่มีตารางผูกอีเวนต์และเวลาต่อเฟรม) แพ็กสัตว์เลี้ยง `app/assets/pets/whale-girl/` สติกเกอร์ป๊อปอัปขอดาว `app/assets/star/star_whale.webp` และสติกเกอร์ครบรอบหนึ่งเดือน `app/assets/star/star_month1.webp` | มาสคอตของ DSH-TUI เผยแพร่ครั้งแรกที่ dshtui.com |

กราฟิกหางวาฬ (`app/assets/whale/` ไฟล์ต้นฉบับ `app/tool/whale_src/`): หนึ่งในนั้นคือไอคอนทางการของ DeepSeek ซึ่งลิขสิทธิ์และเครื่องหมายการค้าเป็นของ DeepSeek โดยนำมาใช้เพื่อระบุว่าแอปนี้เชื่อมต่อบริการ DeepSeek เท่านั้น ส่วนภาพที่เหลือเป็นงานดัดแปลงต่อยอดจากไอคอนดังกล่าว ทั้งหมดนี้ไม่ได้อยู่ภายใต้ AGPL-3.0 เช่นกัน หากเจ้าของสิทธิ์ร้องขอ ทางโปรเจกต์จะเปลี่ยนออกให้

คาแรกเตอร์วาฬเหล่านี้เป็นภาพประกอบอย่างไม่เป็นทางการของ DSH-TUI เอง ไม่มีความเกี่ยวข้องและไม่ได้เป็นตัวแทนของ DeepSeek

หน้าแรก go.chimneys.ai (`site/home/`) จัดทำโดยนักพัฒนาในชุมชน ClayGao233 / 采云师烧饼 ดูที่มาและเงื่อนไขการใช้งานของตัวหน้าเว็บได้ใน [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) ส่วน `dist/assets/dsh-go.svg` (สำเนาของ `app/assets/brand/tile.svg`), `dist/assets/dsh-go-pop.svg` (รุ่นมีมิติที่ดัดแปลงจากกราฟิกแบรนด์), `dist/assets/author/share.png` (สำเนาของ `docs/assets/social-preview.png`) รวมถึงกราฟิกแบรนด์และภาพสาวน้อยวาฬในภาพแนะนำฟีเจอร์ ล้วนอยู่ภายใต้เงื่อนไขของหน้านี้ทั้งหมด

สื่อประกอบที่ใช้บนหน้าแรก README ของรีโพใน `docs/assets/` (ภาพหัวเรื่อง ภาพพรีวิวโซเชียล ภาพเคลื่อนไหวสัตว์เลี้ยง คิวอาร์โค้ดชุมชน) อยู่ภายใต้เงื่อนไขเดียวกันนี้ด้วย: ดูและแชร์ต่อพร้อมการแนะนำรีโพนี้ได้ แต่อย่านำไปใช้กับผลิตภัณฑ์ที่คุณเผยแพร่เอง

แพ็กสัตว์เลี้ยงสร้างจาก `app/tool/pet_src/` ด้วย `app/tool/make_pet_pack.py` ส่วนโค้ดกราฟิกแบรนด์สร้างจาก `app/assets/brand/` ด้วย `app/tool/make_brand_mark.py` ตัวสคริปต์เครื่องมือเองเผยแพร่ภายใต้ AGPL-3.0 เหมือนซอร์สโค้ดส่วนอื่น

ชุดสื่อ Live2D ของห้องเพื่อนคู่ใจไม่ได้อยู่ในรีโพนี้และไม่ได้รวมอยู่ใน APK: ทั้ง Cubism Core (สัญญาอนุญาตเฉพาะของ Live2D), Cubism Web Framework (Live2D Open Software License) และโมเดลตัวละคร จะแยกแพ็กเป็นชุดสื่อต่างหากแล้วค่อยนำเข้ามือถือเมื่อใช้งาน ดูรายละเอียดใน [docs/design/companion.md](docs/design/companion.md) ชื่อผู้สร้างและสัญญาอนุญาตของโมเดลระบุอยู่ใน `character.json` ของชุดสื่อ และแอปจะแสดงไว้ที่ด้านล่างเมนูตามเดิม

โค้ด ฟอนต์ ไอคอน และคอมโพเนนต์รันไทม์จากบุคคลที่สามดูได้ใน [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

## โมเดลเสียงบนเครื่อง

โมเดลตรวจจับจังหวะหยุดพูดสำหรับการโทรด้วยเสียงเก็บอยู่ใน `app/android/app/src/main/assets/speech/` และแพ็กไปพร้อม APK ใช้งานตามสัญญาอนุญาตของแต่ละโมเดลโดยไม่ติดข้อจำกัดของสื่อแบรนด์ด้านบน
ถ้าต้องการดาวน์โหลดใหม่และตรวจความถูกต้อง ให้รัน `python3 app/tool/fetch_speech_models.py`

| ไฟล์ / เวอร์ชัน | แหล่งที่มาที่ปักหมุด | SHA256 | สัญญาอนุญาต |
|---|---|---|---|
| `silero_vad.onnx` / Silero VAD v6.2 | [snakers4/silero-vad, be95df9](https://raw.githubusercontent.com/snakers4/silero-vad/be95df9152c0d7618fa1edfeb296fc3dae32376f/src/silero_vad/data/silero_vad.onnx) | `1a153a22f4509e292a94e67d6f9b85e8deb25b4988682b7e174c65279d8788e3` | MIT; ไฟล์ `silero-LICENSE.txt` ในโฟลเดอร์เดียวกัน |
| `smart-turn-v3.2-cpu.onnx` / smart-turn v3.2 int8 | [pipecat-ai/smart-turn-v3, f766f81](https://huggingface.co/pipecat-ai/smart-turn-v3/resolve/f766f81d3cfdf7737ac64aad813d91bbfd56bf93/smart-turn-v3.2-cpu.onnx) | `2bb026316b14a660486a75b1733cd3fbab8c2fd0314dc9af7be49f8cca967e4f` | BSD-2-Clause; ไฟล์ `smart-turn-LICENSE.txt` ในโฟลเดอร์เดียวกัน |

ฝั่ง frontend ใช้ฟีเจอร์ Whisper ความยาว 8 วินาทีตาม[ตัวอย่าง inference ทางการของ smart-turn](https://github.com/pipecat-ai/smart-turn/blob/main/inference.py) พร้อมการทำ waveform normalization หลัง padding ด้วย `do_normalize=True`
ONNX Runtime ทั้งบน Android และ JVM ปักหมุดอยู่ที่เวอร์ชัน 1.27.0 (MIT)
