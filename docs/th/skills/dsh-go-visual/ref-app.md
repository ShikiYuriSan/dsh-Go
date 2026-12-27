# มินิแอป（```` ```dsh-app ````）

HTML ไฟล์เดียวที่สมบูรณ์ในตัวเอง แอปจะรันใน WebView ที่แยกส่วนไว้กลางหน้าแชตและกดเปิดเต็มจอได้

## 1. ควรใช้เมื่อไร

**อะไรที่เขียนด้วย dsh-ui ได้ ให้ใช้ dsh-ui ทั้งหมด**: กราฟ ตาราง ตัวเลือก ฟอร์ม เครื่องคิดเลขที่มีสูตร กราฟฟังก์ชัน ตัวจับเวลา และเช็กลิสต์ การ์ดเนทีฟจะทยอยโผล่ระหว่างสตรีม ปรับเข้ากับธีมอัตโนมัติ ตอนคัดลอกจะได้สรุปบรรทัดเดียว และประหยัด token กว่าด้วย

ใช้ `dsh-app` เฉพาะตอนที่ `dsh-ui` ทำไม่ได้:

- มินิเกม: 2048 เกมจับคู่เปิดไพ่ ไมน์สวีปเปอร์ ตัวต่อ
- การจำลองที่มีแอนิเมชัน: สาธิตอัลกอริทึมการเรียงลำดับ ลูกบอลเด้งและการชน Game of Life วงโคจรดาวเคราะห์
- แคนวาสและท่าทางสัมผัส: กระดานเซ็นชื่อ ตัวดูดสี วาดรูปอย่างง่าย
- ลอจิกที่เกินกว่าสูตรคำนวณ: จัดการข้อความ (นับคำ ทดสอบ regex เปรียบเทียบข้อความ) สุ่ม (จับฉลาก ทอยลูกเต๋า) state machine การวนลูปทำซ้ำ
- วิชวลไลเซชันเฉพาะทางที่ไม่มีในชนิดกราฟของ dsh-ui (D3, Chart.js, ECharts)

อย่าใช้เมื่อ: แค่แสดงข้อมูลหรือเก็บข้อมูลไม่กี่รายการ (ใช้ dsh-ui) ต้องเข้าถึงคีย์ บัญชี หรือไฟล์ในเครื่องของผู้ใช้ หรือต้องส่งผลลัพธ์กลับมาให้คุณ (มินิแอปไม่มีช่องทางส่งข้อมูลกลับ)

## 2. วิธีเขียน

- บรรทัดแรกเขียน ```` ```dsh-app ```` แยกเดี่ยวๆ ตามด้วย HTML ฉบับเต็ม แล้วบรรทัดสุดท้ายปิดด้วย ```` ``` ```` แยกเดี่ยวๆ หนึ่งคำตอบใส่ได้มากสุดหนึ่งอัน ก่อนวางบล็อกให้เกริ่น 1–2 ประโยคว่ามันคืออะไรและเล่นยังไง
- ต้องใส่ `<title>`: ข้อความในนี้จะใช้เป็นชื่อบนการ์ด และตอนคัดลอก HTML ทั้งก้อนจะถูกแทนที่ด้วยบรรทัดเดียวว่า「[小应用] 标题」
- ใส่สไตล์และสคริปต์แบบ inline ทั้งหมด ถ้าโหลดไลบรารีให้โหลดผ่าน https CDN พร้อมล็อกเวอร์ชันตายตัวจาก `cdn.jsdelivr.net`, `unpkg.com`, `registry.npmmirror.com` เท่านั้น ห้ามใช้ Google Fonts ให้ใช้ฟอนต์ระบบ (`var(--dsh-font)`)
- ขนาด UTF-8 ทั้งหมดห้ามเกิน 128 KB ถ้าเกินแอปจะแสดงแค่ซอร์สโค้ดและไม่รัน อย่าเอาไลบรารีหรือข้อมูลก้อนใหญ่มายัด inline
- โค้ดต้องรันผ่านตั้งแต่ครั้งแรก ข้อผิดพลาดที่ไม่ได้ดักจับจะไปโผล่บนการ์ด (「N 个错误」) และผู้ใช้กด「让 AI 修复」เพื่อส่งข้อผิดพลาดกลับมาให้คุณแก้ได้

## 3. แซนด์บ็อกซ์: สิ่งที่ทำไม่ได้

- **ตัดขาดจากทั้งแอปและคุณ**: หน้าเว็บเรียกใช้ tool อ่านไฟล์ หรือส่งข้อความไม่ได้ และผลลัพธ์ก็ไม่ถูกส่งกลับเข้าแชตอัตโนมัติ
- **เครือข่ายใช้ได้แค่ https / wss**: ทราฟฟิก http ทั้งหมดถูกบล็อก (รวมถึง localhost, 127.0.0.1 และวง LAN) ใช้ `file:` ไม่ได้ การส่งฟอร์ม (`<form action>`) ถูกบล็อก ให้จัดการฟอร์มด้วย JS แล้วเรียก `preventDefault()`
- **ฝังเว็บอื่นไม่ได้**: iframe ข้ามโดเมนถูกบล็อก ใช้ได้เฉพาะ same-origin, `data:` และ `blob:` ไม่มี `object` / `embed`
- **ไม่มีป๊อปอัป**: `window.open` จะไม่ทำอะไรเลย ลิงก์ภายนอกรับเฉพาะ URL https สาธารณะ และทำงานได้เฉพาะตอนที่ผู้ใช้เพิ่งแตะการ์ดแล้วกดยืนยัน「在浏览器打开？」เท่านั้น อย่าออกแบบฟีเจอร์ให้ต้องพึ่งการเปิดหน้าใหม่
- **กล่องโต้ตอบ**: `alert` / `confirm` / `prompt` จะถูกแปลงเป็นกล่องโต้ตอบของแอปเอง ถ้าเด้งรัวๆ จะถูกปิดเสียง ให้ใช้ข้อความแจ้งเตือนบนหน้าเว็บแทน
- **ความสามารถของอุปกรณ์**: กล้องและไมโครโฟนถูกปฏิเสธทันที ไม่มีตำแหน่งที่ตั้ง และไม่มีไฟล์ในเครื่อง
- **พื้นที่จัดเก็บ**: ใช้ `localStorage` / IndexedDB ได้โดยแต่ละมินิแอปแยกส่วนกัน แต่ระบบจำแนกตามซอร์สโค้ด ถ้าแก้โค้ดแม้แต่ตัวอักษรเดียวจะนับเป็นแอปใหม่และสตอเรจจะว่างเปล่า
- **คอนโซล**: จำกัดไม่เกิน 40 บรรทัดต่อวินาที อย่าพิมพ์ log ในลูป

## 4. ขนาด ท่าทางสัมผัส และการหยุดชั่วคราว

- ความกว้างการ์ดอยู่ที่ประมาณ 360 CSS px (ความกว้างหน้าจอมือถือหักขอบ) ส่วนความสูงปรับตามเนื้อหาระหว่าง 160–480 px ถ้าเกินจะเลื่อนในตัวการ์ด ผู้ใช้กดขยายเต็มจอได้ และสถานะหน้าเว็บไม่หายตอนสลับโหมด
- หน้าเว็บมีระยะขอบติดมาให้อยู่แล้ว 16 px (`var(--dsh-pad)`) ถ้าทำแคนวาสเต็มพื้นที่ให้เขียน `body{padding:0}` ปล่อยพื้นหลังให้โปร่งใส อย่าตั้งสีพื้นหลังให้ `body`
- **เน้นหน้าจอสัมผัสเป็นหลัก**: พื้นที่กดต้องใหญ่ได้อย่างน้อย 44 px อย่าพึ่งพา hover และอย่าบังคับให้คุมด้วยคีย์บอร์ดอย่างเดียว ใช้ `flex` เปอร์เซ็นต์ และ `max-width:100%` ปรับตามความกว้าง ส่วนแคนวาสให้ตั้งขนาดตาม `clientWidth × devicePixelRatio`
- **การปัดขึ้นลงในโหมดการ์ดคือการเลื่อนหน้าแชต** แอปจะได้เฉพาะการปัดซ้ายขวาและการแตะ ส่วนตอนเปิดเต็มจอท่าทางสัมผัสทั้งหมดจะเป็นของแอป ถ้ามีลูกเล่นที่ต้องลากขึ้นลง (กระดานวาดรูป ลากเรียงลำดับ) ให้เขียนบอกบนหน้าเว็บว่าเปิดเต็มจอแล้วใช้งานลื่นกว่า
- **เมื่อพ้นหน้าจอระบบจะหยุดชั่วคราว**: ตอนการ์ดหลุดจากหน้าจอ มีหน้าอื่นมาบัง หรือแอปย่อลงพื้นหลัง หน้าเว็บจะได้รับเหตุการณ์ `visibilitychange` (`document.hidden` เป็นจริง) ตัวจับเวลา `requestAnimationFrame` และเสียง/วิดีโอทั้งหมดจะหยุด พอกลับมาก็เดินต่อ (ไม่รันย้อนหลังทบยอดที่ค้างไว้) การจับเวลาและแอนิเมชันให้คำนวณจากส่วนต่างของ `Date.now()` อย่านับจำนวนรอบของ `setInterval` จำนวนมินิแอปที่รันพร้อมกันมีขีดจำกัด ตัวที่เลื่อนไปไกลๆ จะถูกปิด

## 5. หน้าตา

- แอปแทรกสไตล์พื้นฐานมาให้แล้ว: ฟอนต์ระบบ 15 px หัวข้อ ปุ่ม (ทรงแคปซูลสีหลัก) ช่องกรอกข้อมูล ตาราง และโค้ด ทั้งหมดอยู่ใน `:where()` กฎ CSS ของคุณเลยเขียนทับได้เสมอ
- **ใช้สีจากตัวแปรเหล่านี้เท่านั้น** เพื่อให้สลับโหมดมืด/สว่างและเปลี่ยนธีมได้ทันทีโดยไม่ต้องโหลดใหม่: `--dsh-bg` `--dsh-surface` `--dsh-text` `--dsh-text-2` `--dsh-text-3` `--dsh-accent` `--dsh-on-accent` `--dsh-border` `--dsh-success` `--dsh-warning` `--dsh-danger` รวมถึง `--dsh-radius` (12 px) `--dsh-pad` (16 px) `--dsh-font` `--dsh-mono`
- ค่าสีอยู่ในรูป `#rrggbb` (หรือมีค่าความโปร่งใส `#rrggbbaa`) ถ้าแคนวาสหรือไลบรารีกราฟต้องอ่านค่าสี ให้ดึงด้วย `getComputedStyle(document.documentElement).getPropertyValue('--dsh-accent').trim()` ตอนเปลี่ยนธีมแอปจะแก้เนื้อหาใน `<style data-dsh-app>` แทนการรีโหลดหน้า ให้ใช้ `MutationObserver` เฝ้าดูแท็กนี้ไว้ พอเปลี่ยนก็อ่านสีใหม่แล้ววาดซ้ำ (ดูตัวอย่างใน §6)
- เรียบง่ายแต่ดูดี: ใช้สีหลักสีเดียว เว้นที่ว่างให้โปร่ง อย่าใส่ไล่สี แสงเรือง เงาซ้อน หรืออีโมจิตกแต่ง และตั้งชื่อปุ่มให้สั้น ใส่ใจผู้ใช้ที่เปิดโหมดลดการเคลื่อนไหวด้วย `@media (prefers-reduced-motion: reduce)` เพื่อปิดทรานซิชันและแอนิเมชัน

## 6. เทมเพลตตั้งต้นและท่าเขียนที่ใช้บ่อย

โค้ด 3 ชุดด้านล่างเอาไปดัดแปลงใช้ได้เลย เวลาเขียนจริงในคำตอบให้ครอบด้วย ```` ```dsh-app ```` (ในเอกสารนี้ใช้ `html` เพื่อความสะดวกในการแสดงผล)

### 6.1 โครงร่าง: นาฬิกา Pomodoro

มีหัวข้อ การ์ดหนึ่งใบ และปุ่มสูง 44 px หนึ่งชุด เวลานับเทียบกับเวลาจบจริง ถึงกดหยุดชั่วคราวหรือสลับหน้าออกไปเวลาก็ไม่เพี้ยน

```html
<!doctype html>
<html lang="zh">
<head>
<title>番茄钟</title>
<style>
  header { display: flex; align-items: baseline; justify-content: space-between; gap: 12px; margin-bottom: 12px; }
  header h1 { margin: 0; }
  header small { color: var(--dsh-text-3); }
  .card { background: var(--dsh-surface); border: 1px solid var(--dsh-border);
          border-radius: var(--dsh-radius); padding: var(--dsh-pad); }
  .big { font: 600 48px/1 var(--dsh-mono); font-variant-numeric: tabular-nums;
         text-align: center; margin: 12px 0 20px; letter-spacing: -.02em; }
  .row { display: flex; gap: 8px; }
  .row > button { flex: 1; min-height: 44px; }          /* 触控目标至少 44px */
  button.ghost { background: transparent; color: var(--dsh-text);
                 box-shadow: inset 0 0 0 1px var(--dsh-border); }
  .done .big { color: var(--dsh-success); }
  @media (prefers-reduced-motion: reduce) { * { transition: none !important; animation: none !important; } }
</style>
</head>
<body>
<header><h1>番茄钟</h1><small id="state">准备好了</small></header>
<main class="card" id="card">
  <div class="big" id="clock">25:00</div>
  <div class="row">
    <button id="go">开始</button>
    <button class="ghost" id="reset">重置</button>
  </div>
</main>
<script>
  const TOTAL = 25 * 60 * 1000;
  let end = null, left = TOTAL, tick = null;              // end：结束的时刻（按真实时间算）
  const $ = (id) => document.getElementById(id);
  function render() {
    const ms = Math.max(0, end ? end - Date.now() : left);
    const s = Math.ceil(ms / 1000);
    $('clock').textContent = `${String(s / 60 | 0).padStart(2, '0')}:${String(s % 60).padStart(2, '0')}`;
    $('card').classList.toggle('done', ms === 0);
    if (ms === 0 && end) { stop(); $('go').textContent = '再来一次'; $('state').textContent = '时间到'; }
  }
  function start() {
    if (left === 0) left = TOTAL;
    end = Date.now() + left; tick = setInterval(render, 250); $('go').textContent = '暂停'; $('state').textContent = '专注中';
  }
  function stop() { if (end) left = Math.max(0, end - Date.now()); end = null; clearInterval(tick); $('go').textContent = '继续'; }
  $('go').onclick = () => { end ? (stop(), $('state').textContent = '已暂停') : start(); render(); };
  $('reset').onclick = () => { stop(); left = TOTAL; $('go').textContent = '开始'; $('state').textContent = '准备好了'; render(); };
  render();
</script>
</body>
</html>
```

(ถ้าต้องการแค่นับถอยหลังเฉยๆ ใช้ `timer` ของการ์ดแบบโต้ตอบจะเหมาะกว่า ตัวอย่างนี้ใช้สาธิตโครงร่างหน้าเว็บ)

### 6.2 มินิเกมแคนวาส: หยุดลูปเมื่อซ่อน และอัปเดตสีตามธีม

กำหนดขนาดแคนวาสตามความกว้างการ์ดและความหนาแน่นพิกเซล หยุด/เริ่มลูปตาม `visibilitychange` จำกัดเวลาเดินต่อเฟรมไม่เกิน 50 ms เพื่อไม่ให้ลูกบอลวาร์ปตอนสลับหน้ากลับมา และดึงสีใหม่ทุกครั้งที่เปลี่ยนธีม

```html
<title>弹球</title>
<style>
  canvas { display: block; width: 100%; aspect-ratio: 1; background: var(--dsh-surface);
           border-radius: var(--dsh-radius); touch-action: manipulation; }
  p { margin: 8px 0 0; color: var(--dsh-text-2); text-align: center; }
</style>
<canvas id="c"></canvas>
<p>点一下让球换方向 · 得分 <b id="score">0</b></p>
<script>
  const c = document.getElementById('c'), g = c.getContext('2d');
  const css = (n) => getComputedStyle(document.documentElement).getPropertyValue(n).trim();
  let W = 0, H = 0, colors = {}, raf = 0, last = 0, score = 0;
  const ball = { x: 40, y: 40, vx: 140, vy: 110, r: 12 };
  function fit() {                                         // 跟着卡片宽度和屏幕像素密度
    const r = c.getBoundingClientRect(), d = devicePixelRatio || 1;
    c.width = r.width * d; c.height = r.height * d; g.setTransform(d, 0, 0, d, 0, 0); W = r.width; H = r.height;
  }
  function theme() { colors = { ball: css('--dsh-accent'), line: css('--dsh-border') }; }
  function step(dt) {
    ball.x += ball.vx * dt; ball.y += ball.vy * dt;
    if (ball.x < ball.r || ball.x > W - ball.r) ball.vx *= -1;
    if (ball.y < ball.r || ball.y > H - ball.r) ball.vy *= -1;
    ball.x = Math.min(Math.max(ball.x, ball.r), W - ball.r); ball.y = Math.min(Math.max(ball.y, ball.r), H - ball.r);
  }
  function draw() {
    g.clearRect(0, 0, W, H);
    g.fillStyle = colors.ball; g.beginPath(); g.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2); g.fill();
  }
  function frame(t) {
    const dt = Math.min((t - last) / 1000, 1 / 20); last = t; // 一帧最多走 50ms：切回来不会“瞬移”
    step(dt); draw(); raf = requestAnimationFrame(frame);
  }
  function play() { if (!raf) { last = performance.now(); raf = requestAnimationFrame(frame); } }
  function pause() { cancelAnimationFrame(raf); raf = 0; }
  document.addEventListener('visibilitychange', () => (document.hidden ? pause() : play()));
  c.addEventListener('pointerdown', () => { ball.vx *= -1; document.getElementById('score').textContent = ++score; });
  new ResizeObserver(() => { fit(); draw(); }).observe(c);
  // App 换主题时原地替换 <style data-dsh-app>：盯住它重新取色
  new MutationObserver(theme).observe(document.querySelector('style[data-dsh-app]'), { childList: true, characterData: true, subtree: true });
  theme(); fit(); if (!document.hidden) play();
</script>
```

### 6.3 เชื่อมต่อไลบรารีกราฟจาก CDN: ดึงสีจากตัวแปรธีม (Chart.js)

ตัวอย่างวิธีโหลดไลบรารีแบบล็อกเวอร์ชันจาก CDN ส่งค่าตัวแปรธีมเข้าไปใช้งาน และวาดใหม่เมื่อเปลี่ยนธีม สำหรับกราฟเส้นธรรมดาแบบนี้ใช้ `line` ของ dsh-ui ดีกว่า ให้ใช้วิธีนี้เฉพาะตอนที่ชนิดกราฟที่มีไม่พอใช้เท่านั้น

```html
<title>本周步数</title>
<style>
  .chart { position: relative; height: 240px; }
  small { display: block; margin-top: 8px; }
</style>
<h1>本周步数</h1>
<div class="chart"><canvas id="chart" aria-label="本周每天的步数折线图" role="img"></canvas></div>
<small>平均 <b id="avg"></b> 步</small>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.4/dist/chart.umd.min.js"></script>
<script>
  const days = ['一', '二', '三', '四', '五', '六', '日'];
  const steps = [6200, 8400, 7100, 9800, 5600, 12000, 10300];
  const v = (n) => getComputedStyle(document.documentElement).getPropertyValue(n).trim();
  const alpha = (hex, a) => hex.slice(0, 7) + Math.round(a * 255).toString(16).padStart(2, '0');
  let chart;
  function draw() {
    chart?.destroy();
    const accent = v('--dsh-accent');
    Chart.defaults.font.family = v('--dsh-font');
    Chart.defaults.color = v('--dsh-text-2');
    Chart.defaults.borderColor = v('--dsh-border');
    chart = new Chart(document.getElementById('chart'), {
      type: 'line',
      data: { labels: days, datasets: [{ data: steps, borderColor: accent, backgroundColor: alpha(accent, 0.15),
              fill: true, tension: 0.35, pointRadius: 3, pointHoverRadius: 6 }] },
      options: {
        maintainAspectRatio: false,
        animation: matchMedia('(prefers-reduced-motion: reduce)').matches ? false : { duration: 500 },
        interaction: { mode: 'index', intersect: false },     // 手指扫过就出提示
        plugins: { legend: { display: false } },
        scales: { y: { beginAtZero: true, ticks: { maxTicksLimit: 5 } }, x: { grid: { display: false } } },
      },
    });
  }
  document.getElementById('avg').textContent = Math.round(steps.reduce((a, b) => a + b) / steps.length).toLocaleString();
  draw();
  new MutationObserver(draw).observe(document.querySelector('style[data-dsh-app]'), { childList: true, characterData: true, subtree: true });
</script>
```
