# ตั้งฟอรัม dsh-go ใช้เอง (ทางเลือกเสริม)

> 2026-10-24 เทมเพลตตั้งฟอรัมเองด้วย Discourse ไฟล์คอนฟิกทั้งหมดอยู่ใน `infra/forum/` ถึงไม่ตั้งฟอรัมเอง แอปก็ยังใช้งานได้ตามปกติ
> ค่าทั้งหมดที่คุณต้องกรอกจะทำเครื่องหมายไว้เป็น `<<FILL: …>>` และมีตารางสรุปรวมไว้ท้ายเอกสาร

## 0. ภาพรวมไฟล์

| ไฟล์ | หน้าที่ |
|---|---|
| `infra/forum/containers/app.yml` | คอนฟิกคอนเทนเนอร์ · โหมดผูกขาด: Discourse ถือพอร์ต 80/443 และออกใบรับรองอัตโนมัติเอง (3A) |
| `infra/forum/containers/app.reverse-proxy.yml` | คอนฟิกคอนเทนเนอร์ · โหมด Reverse Proxy: บนเซิร์ฟเวอร์มี nginx / Caddy ฯลฯ ใช้พอร์ต 80/443 อยู่แล้ว (3B) |
| `infra/forum/settings/site_settings.yml` | ตั้งค่าไซต์: callback ล็อกอินของแอป, ระดับความน่าเชื่อถือ, กันสแปม, เอนด์พอยต์วิธีล็อกอิน, การสำรองข้อมูล |
| `infra/forum/settings/community.yml` | หมวดหมู่ (ประกาศ, ปลั๊กอิน, แชร์คอนฟิก, วิธีเล่น, ขอความช่วยเหลือ, ฟีดแบ็ก), แท็ก, ข้อความปุ่มล็อกอิน |
| `infra/forum/settings/secrets.example.yml` | เทมเพลตคีย์ OAuth / S3 ให้คัดลอกเป็น `secrets.yml` แล้วกรอกค่า (ไม่เข้าคลัง Git) |
| `infra/forum/scripts/apply.sh` | เขียนการตั้งค่าทั้ง 3 ไฟล์ข้างต้นเข้าฟอรัม รันซ้ำได้ |
| `infra/forum/scripts/install_theme.sh` | ติดตั้ง / อัปเดตคอมโพเนนต์ธีมการ์ดโค้ดแชร์ |
| `infra/forum/theme-dshgo/` | คอมโพเนนต์ธีม: แปลงลิงก์แชร์ dsh-go ในโพสต์ให้แสดงเป็นการ์ดติดตั้ง |

## 1. วางเซิร์ฟเวอร์ไว้ที่ไหนดี

> เนื้อหาด้านล่างเป็นความเข้าใจต่อข้อกำหนดที่เกี่ยวข้อง ณ เวลาที่เขียน ไม่ใช่คำแนะนำทางกฎหมาย กฎระเบียบและแนวปฏิบัติเปลี่ยนแปลงได้ โปรดตรวจสอบข้อกำหนดล่าสุดตามพื้นที่ ผู้ให้บริการเครือข่าย และหน่วยงานกำกับดูแลของคุณเอง

**เซิร์ฟเวอร์ในจีนแผ่นดินใหญ่**
- เว็บไซต์ต้องจดทะเบียน ICP ก่อน ฟอรัมถือเป็นบริการเชิงโต้ตอบ บัญชีบุคคลธรรมดามักขอไม่ได้ ต้องใช้นิติบุคคล (ขึ้นกับข้อกำหนดของผู้ให้บริการและสำนักงานสื่อสารระดับมณฑล)
- กฎระเบียบว่าด้วยการจัดการบริการฟอรัมและชุมชนอินเทอร์เน็ตกำหนดให้ผู้ใช้ที่โพสต์ต้อง "ยืนยันตัวตนจริงเบื้องหลัง เลือกชื่อแสดงหน้าบ้านได้" คือต้องยืนยันเบอร์โทรศัพท์หรือยืนยันตัวตนก่อนโพสต์ ซึ่ง Discourse ไม่มีฟีเจอร์นี้มาให้โดยค่าเริ่มต้น
- กฎระเบียบว่าด้วยการประเมินความปลอดภัยสำหรับบริการข้อมูลอินเทอร์เน็ตที่มีลักษณะสร้างกระแสความคิดเห็นหรือระดมมวลชนกำหนดให้ต้องทำแบบประเมินความปลอดภัยก่อนเปิดให้บริการจริง แจ้งต่อหน่วยงานไซเบอร์และตำรวจไซเบอร์ และต้องจดทะเบียนความปลอดภัยทางอินเทอร์เน็ตของตำรวจภายใน 30 วันหลังเปิดใช้

**เซิร์ฟเวอร์นอกจีนแผ่นดินใหญ่**
- ไม่ต้องจดทะเบียน ICP
- ความเร็วและความเสถียรเวลาเข้าจากในจีนไม่แน่นอน เครื่องในฮ่องกง ญี่ปุ่น หรือสิงคโปร์ที่มีเส้นทางปรับแต่งอย่าง CN2 GIA จะใช้งานได้ลื่นกว่า แต่ราคาก็สูงกว่าด้วย
- ผู้ดูแลระบบยังคงต้องรับผิดชอบทางกฎหมายต่อเนื้อหาในโพสต์อยู่ดี

ชุดคอนฟิกนี้ออกแบบไว้สำหรับเซิร์ฟเวอร์นอกจีนแผ่นดินใหญ่

## 2. การเตรียมพร้อม

- [ ] **VPS**: Ubuntu 22.04 / 24.04 LTS แบบ 64 บิต, แรมอย่างน้อย 2 GB (4 GB จะสบายกว่า), 2 คอร์, ดิสก์ 40 GB และเปิดพอร์ต 22, 80, 443
- [ ] **เลือกโหมด**: ถ้าพอร์ต 80/443 ว่างอยู่ → ใช้โหมดผูกขาด (3A) ถ้ามี Reverse Proxy กับเว็บอื่นรันอยู่แล้ว → ใช้โหมด Reverse Proxy (3B)
- [ ] **โดเมน**: ใช้ซับโดเมน เช่น `forum.example.com` (`<<FILL: โดเมนฟอรัม>>`)
- [ ] **DNS**: เพิ่ม A record `forum → <<FILL: IPv4 ของเซิร์ฟเวอร์>>` ถ้าเซิร์ฟเวอร์มี IPv6 ที่ใช้งานได้ค่อยเพิ่ม AAAA record ด้วย
  - ถ้าใช้ Cloudflare: ช่วงแรกให้ปิดพร็อกซีเป็นก้อนเมฆสีเทา (DNS only) ไปก่อน รอจนออกใบรับรองเสร็จแล้วค่อยพิจารณาเปิดพร็อกซี พอเปิดพร็อกซีแล้วต้องตั้งโหมด SSL เป็น Full (strict) และเอาคอมเมนต์บรรทัด `cloudflare.template.yml` ใน `app.yml` ออก
- [ ] **บริการส่งอีเมล** (ใช้ทั้งตอนยืนยันสมัครสมาชิกและแจ้งเตือน โดยทั่วไป VPS จะบล็อกพอร์ต 25 ให้ใช้พอร์ต 587 หรือ 465):

| บริการ | เหมาะกับ | หมายเหตุ |
|---|---|---|
| Amazon SES | เซิร์ฟเวอร์ต่างประเทศ ปริมาณเยอะและราคาถูก | บัญชีใหม่ต้องยื่นเรื่องขอออกจาก sandbox ก่อน |
| Brevo / Mailgun / Postmark / Resend | เซิร์ฟเวอร์ต่างประเทศ ตั้งค่าง่าย | มีโควตาฟรีหรือแพ็กเกจราคาประหยัด |
| Alibaba Cloud DirectMail / Tencent Cloud SES | ผู้รับส่วนใหญ่ใช้เมล QQ, 163 | ต้องใช้บัญชีคลาวด์ที่ยืนยันตัวตนแล้ว แต่ใช้กับเซิร์ฟเวอร์ต่างประเทศได้ |

  จัดการยืนยัน SPF และ DKIM ของโดเมนผู้ส่งกับผู้ให้บริการเมล (เพิ่ม DNS record ตามที่ผู้ให้บริการให้มา) แล้วเพิ่ม DMARC record อีก 1 รายการ
  ค่าที่ต้องเตรียม: `<<FILL: เซิร์ฟเวอร์ SMTP>>`, `<<FILL: พอร์ต SMTP>>`, `<<FILL: ชื่อผู้ใช้ SMTP>>`, `<<FILL: รหัสผ่าน SMTP>>`, `<<FILL: อีเมลผู้ส่ง>>`

## 3. การติดตั้ง

รันด้วยสิทธิ์ root บนเซิร์ฟเวอร์ ขั้นตอน 3.1–3.2 ใช้เหมือนกันทั้งสองโหมด

```bash
# 3.1 ถ้าแรม 2 GB ให้เพิ่ม swap 2 GB (ถ้า 4 GB ขึ้นไปข้ามได้)
fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile swap swap auto 0 0' >> /etc/fstab
sysctl -w vm.swappiness=10 && echo 'vm.swappiness = 10' > /etc/sysctl.d/30-discourse-swap.conf

# 3.2 Docker (ถ้าติดตั้งแล้วข้ามได้), ตัวเปิด Discourse ทางการ, และคอนฟิกฟอรัมจากคลังนี้
curl -fsSL https://get.docker.com | sh
git clone https://github.com/discourse/discourse_docker.git /var/discourse
git clone <<FILL: URL คลัง dsh-app>> /opt/dsh-app
```

ทั้งสองโหมดจะคัดลอกคอนฟิกไปวางที่ `/var/discourse/containers/app.yml` ชื่อไฟล์จะเป็นตัวกำหนดชื่อคอนเทนเนอร์ โดยสคริปต์ใน `scripts/` จะมองหาคอนเทนเนอร์ชื่อ `app` เป็นค่าเริ่มต้น ถ้าตั้งชื่ออื่น ก่อนรันสคริปต์ต้องกำหนด `DISCOURSE_CONTAINER=<ชื่อคอนเทนเนอร์>`

### 3A โหมดผูกขาด (Discourse ถือพอร์ต 80/443 เอง)

```bash
cp /opt/dsh-app/infra/forum/containers/app.yml /var/discourse/containers/app.yml
chmod 600 /var/discourse/containers/app.yml
nano /var/discourse/containers/app.yml    # แทนที่ <<FILL: …>> ให้ครบทุกจุด
cd /var/discourse && ./launcher rebuild app   # ใช้เวลาราว 10 นาที ใบรับรอง HTTPS จะออกอัตโนมัติในขั้นนี้
```

### 3B โหมด Reverse Proxy (เซิร์ฟเวอร์มีพร็อกซีใช้พอร์ต 80/443 อยู่แล้ว)

Discourse จะเปิดแค่ HTTP ภายในเครื่อง ส่วนใบรับรอง HTTPS และการรีไดเรกต์ 80→443 ให้พร็อกซีที่มีอยู่จัดการ ข้อแตกต่างจากโหมดผูกขาดมีดังนี้:

| รายการ | โหมดผูกขาด `app.yml` | โหมด Reverse Proxy `app.reverse-proxy.yml` |
|---|---|---|
| เทมเพลต | `web.ssl` + `web.letsencrypt.ssl` | เอาสองตัวนี้ออก แล้วเพิ่ม `web.socketed` (หรือสลับใช้พอร์ต) |
| `expose` | `80:80`, `443:443` | ไม่มี (socket) ถ้าใช้โหมดพอร์ตจะเป็น `127.0.0.1:8080:80` |
| แฟล็ก HTTPS | เทมเพลต letsencrypt ตั้งให้เอง | ต้องตั้ง `DISCOURSE_FORCE_HTTPS: true` ด้วยมือ |
| `volumes` | เหมือนกัน: `/var/discourse/shared/standalone` → `/shared` | เหมือนกัน |

`DISCOURSE_FORCE_HTTPS` ตรงกับการตั้งค่าไซต์ `force_https` (ค่าเริ่มต้นคือ `false`) ตัวนี้คุมว่าลิงก์ที่ Discourse สร้าง ลิงก์ในอีเมล และ URL callback ของ OAuth (`OmniAuth.config.full_host` อ่านจาก `Discourse.base_url`) จะใช้ https หรือไม่ รวมถึงการใส่แอตทริบิวต์ Secure ให้คุกกี้ล็อกอิน เมื่อถอดรหัส TLS ไว้ด้านนอกจึงต้องตั้งเป็น `true` เสมอ ไม่งั้นล็อกอินบุคคลที่สามจะ callback กลับมาเป็น http แล้วพัง

```bash
cp /opt/dsh-app/infra/forum/containers/app.reverse-proxy.yml /var/discourse/containers/app.yml
chmod 600 /var/discourse/containers/app.yml
nano /var/discourse/containers/app.yml    # แทนที่ <<FILL: …>> ให้ครบ และปรับ db_shared_buffers / UNICORN_WORKERS ตามแรม
cd /var/discourse && ./launcher rebuild app
ls -l /var/discourse/shared/standalone/nginx.http.sock   # โหมด socket: พอเห็นไฟล์นี้แสดงว่าพร้อมแล้ว
```

**วิธีเชื่อมต่อ 2 แบบ**

| วิธี | พร็อกซีเดิมส่งต่อไปที่ | เหมาะตอนไหน |
|---|---|---|
| unix socket (ค่าเริ่มต้น แนะนำโดยทางการ) | `/var/discourse/shared/standalone/nginx.http.sock` | พร็อกซีรันบนเครื่องโฮสต์โดยตรง (nginx, Caddy) |
| พอร์ตภายในเครื่อง | `http://127.0.0.1:8080` | พร็อกซีต่อ unix socket ไม่ได้ (เช่น Traefik) หรือพร็อกซีรันอยู่ในคอนเทนเนอร์อื่น |

วิธีเปลี่ยนไปใช้พอร์ต: ลบบรรทัดเทมเพลต `web.socketed` ใน `app.yml` ออก เอาคอมเมนต์ `expose` สองบรรทัดออก แล้วสั่ง rebuild ถ้าพร็อกซีรันอยู่ในคอนเทนเนอร์ `127.0.0.1` จะหมายถึงตัวคอนเทนเนอร์พร็อกซีเอง กรณีนั้นต้องเลือกอย่างใดอย่างหนึ่งระหว่าง mount `/var/discourse/shared/standalone` เข้าคอนเทนเนอร์พร็อกซีเพื่อใช้ socket หรือเปิดให้คอนเทนเนอร์พร็อกซีเข้าถึงพอร์ตโฮสต์ได้ (เช่น `host.docker.internal` / IP บริดจ์ของโฮสต์)

**สิ่งที่พร็อกซีเดิมต้องทำให้ครบ**
- ส่งต่อ `Host` พร้อมแนบ `X-Forwarded-For`, `X-Forwarded-Proto: https` และ `X-Real-IP: <IP ผู้เข้าชม>` ฝั่ง nginx ในคอนเทนเนอร์จะใช้ `X-Real-IP` กู้ IP จริงกลับมา (โหมด socket เชื่อถือ `unix:` ส่วนโหมดพอร์ตเชื่อถือวงเน็ตเวิร์กส่วนตัวของ Docker ดูตรง `run` ท้ายไฟล์ `app.reverse-proxy.yml`) ถ้าไม่ส่งเฮดเดอร์นี้ ผู้ใช้ทุกคนจะถูกมองเป็น IP เดียวกันแล้วติด rate limit พร้อมกันหมด
- เพดานขนาด request body ต้อง ≥ `upload_size` ในคอนเทนเนอร์ (ค่าเริ่มต้น 10m) ตัวอย่างด้านล่างตั้งไว้ 20m ถ้าอยากอัปโหลดไฟล์สำรองผ่านหน้าเว็บแอดมินเพื่อกู้คืน ก็ต้องขยายให้ใหญ่ขึ้นทั้งสองฝั่ง
- timeout ต้อง ≥ 60 วินาที การอัปเดตแบบเรียลไทม์ของ Discourse ใช้ HTTP long polling (ราว 25 วินาทีต่อรอบ) ไม่ได้ใช้ WebSocket ให้ปิด proxy buffering ด้วยเพื่อให้ข้อความมาถึงทันที
- รีไดเรกต์พอร์ต 80 ไป https และให้พร็อกซีจัดการออกกับต่ออายุใบรับรองเอง

**nginx (บนเครื่องโฮสต์)**: วางไว้ที่ `/etc/nginx/sites-available/forum.conf` จากนั้นทำ `ln -s` ไปยัง `sites-enabled` แล้วรัน `nginx -t && systemctl reload nginx`

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name <<FILL: 论坛域名>>;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;          # nginx ≥ 1.25.1 ปรับเป็น listen 443 ssl; + http2 on; ได้
    listen [::]:443 ssl http2;
    server_name <<FILL: 论坛域名>>;

    ssl_certificate     /etc/letsencrypt/live/<<FILL: 论坛域名>>/fullchain.pem;   # กรณีออกใบรับรองด้วย certbot --nginx
    ssl_certificate_key /etc/letsencrypt/live/<<FILL: 论坛域名>>/privkey.pem;

    client_max_body_size 20m;

    location / {
        proxy_pass http://unix:/var/discourse/shared/standalone/nginx.http.sock:;
        # โหมดพอร์ต: proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $http_host;
        proxy_http_version 1.1;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_buffering off;
        proxy_read_timeout 90s;
        proxy_send_timeout 90s;
    }
}
```

ตอนออกใบรับรอง เปิดแค่บล็อก `server` พอร์ต 80 ก่อนแล้วสั่ง `certbot --nginx -d <โดเมนฟอรัม>` จากนั้นค่อยเติมบล็อก 443 ทีหลังก็ได้

**Caddy (บนเครื่องโฮสต์)**: เพิ่มบล็อกนี้ใน Caddyfile แล้วสั่ง `systemctl reload caddy` Caddy จะออกใบรับรอง รีไดเรกต์ 80→443 แนบ `X-Forwarded-For` / `X-Forwarded-Proto` / `X-Forwarded-Host` และไม่จำกัดขนาด request body ให้โดยค่าเริ่มต้นอยู่แล้ว

```caddy
<<FILL: 论坛域名>> {
    reverse_proxy unix//var/discourse/shared/standalone/nginx.http.sock {
        # โหมดพอร์ต: reverse_proxy 127.0.0.1:8080 {
        header_up X-Real-IP {remote_host}
        flush_interval -1
    }
}
```

**Traefik และพร็อกซีอื่น**: ใช้โหมดพอร์ต (`127.0.0.1:8080` หรือเอาคอนเทนเนอร์ Discourse เข้าเครือข่าย Docker เดียวกับ Traefik) แล้วเราต์ไปยังบริการนั้น เปิดรีไดเรกต์ HTTP→HTTPS ที่ entrypoint ใช้ ACME ในตัวพร็อกซีออกใบรับรอง Traefik แนบ `X-Forwarded-*` กับ `X-Real-Ip` ให้อยู่แล้ว ส่วนพร็อกซีอื่นก็ตั้งค่าตามหัวข้อ「สิ่งที่พร็อกซีเดิมต้องทำให้ครบ」ได้เลย

ตัวอย่าง: โดเมนชั่วคราวใช้ `forum.<IP คั่นด้วยขีดกลาง>.sslip.io` ได้ (เช่น `forum.38-58-58-219.sslip.io`) ชี้มาที่ IP นั้นตรงๆ โดยไม่ต้องแก้ DNS ก่อนสลับเป็นโดเมนจริงให้อ่าน §10「การเปลี่ยนโดเมน」ด้วย

### ตรวจสอบหลังติดตั้งเสร็จ

- [ ] เปิดเบราว์เซอร์ไปที่ `https://<โดเมนฟอรัม>` ดูว่าหน้าเว็บขึ้น ใบรับรองถูกต้อง และ `http://` รีไดเรกต์ไป `https://`
- [ ] สำหรับโหมด Reverse Proxy ให้เช็กว่าแฟล็ก https มีผลแล้ว: `docker exec app rails runner 'puts SiteSetting.force_https'` ต้องพิมพ์ `true` (ค่าที่ถูกล็อกด้วยตัวแปรสภาพแวดล้อมจะไม่แสดงในหน้าตั้งค่าหลังบ้าน)
- [ ] ถ้าเปิดไม่ขึ้น ให้ดู `cd /var/discourse && ./launcher logs app` ส่วนโหมด Reverse Proxy ให้เช็ก error log ของพร็อกซีเองด้วย (เช่น `/var/log/nginx/error.log`) ถ้าเจอ 502 มักเกิดจาก socket ยังไม่ถูกสร้างหรือใส่พาธผิด

## 4. ผู้ดูแลระบบคนแรก

- [ ] ใช้อีเมลที่ใส่ไว้ใน `DISCOURSE_DEVELOPER_EMAILS` สมัครผ่านหน้าเว็บแล้วกดลิงก์ยืนยันในอีเมล บัญชีนั้นจะได้สิทธิ์ผู้ดูแลระบบอัตโนมัติ
- [ ] ถ้าไม่ได้รับอีเมล (ยังไม่ได้ตั้ง SMTP หรือตั้งผิด) ให้สร้างผ่านบรรทัดคำสั่งแทน คำสั่งนี้เป็นแบบโต้ตอบ ต้องมีคนคอยพิมพ์ใน Terminal:

```bash
cd /var/discourse && ./launcher enter app
rake admin:create     # กรอกอีเมลและรหัสผ่านตามที่ถาม สุดท้ายตอบ Y เพื่อมอบสิทธิ์ผู้ดูแลระบบ
exit
```

- [ ] ล็อกอินครั้งแรกจะมีวิซาร์ดตั้งค่าไซต์ขึ้นมา ข้ามไปได้เลย เพราะสคริปต์ในขั้นตอนที่ 5 (และ 6) จะเขียนค่าชุดเดียวกันลงไปให้

## 5. ล็อกอินบุคคลที่สาม: ลงทะเบียนแอป OAuth

ทั้งสามตัวเป็นทางเลือกเสริม ตัวไหนไม่กรอกก็จะไม่ขึ้นปุ่มล็อกอิน แทนที่ `<โดเมนฟอรัม>` ใน URL callback ด้วยโดเมนจริงของคุณ

**GitHub**
1. GitHub → Settings → Developer settings → OAuth Apps → New OAuth App
2. Homepage URL: `https://<โดเมนฟอรัม>`
3. Authorization callback URL: `https://<โดเมนฟอรัม>/auth/github/callback`
4. สร้างเสร็จแล้วกดสร้าง Client Secret เก็บค่า `<<FILL: GitHub Client ID>>`, `<<FILL: GitHub Client Secret>>` ไว้

**LINUX DO** (ผ่าน OpenID Connect)
1. ล็อกอิน `https://connect.linux.do` ด้วยบัญชี LINUX DO แล้วสร้างแอปเชื่อมต่อใหม่ (ชื่อปุ่มยึดตามหน้าเว็บจริง)
2. Callback URL: `https://<โดเมนฟอรัม>/auth/oidc/callback`
3. เก็บค่า `<<FILL: LINUX DO Client ID>>`, `<<FILL: LINUX DO Client Secret>>` ไว้

**Gitee**
1. Gitee → ตั้งค่า → แอปพลิเคชันบุคคลที่สาม (`https://gitee.com/oauth/applications`) → สร้างแอป
2. Application Callback URL: `https://<โดเมนฟอรัม>/auth/oauth2_basic/callback`
3. ติ๊กสิทธิ์เฉพาะ `user_info`
4. เก็บค่า `<<FILL: Gitee Client ID>>`, `<<FILL: Gitee Client Secret>>` ไว้

## 6. เขียนตั้งค่าไซต์ หมวดหมู่ และแท็ก

```bash
cd /opt/dsh-app/infra/forum/settings
cp secrets.example.yml secrets.yml && chmod 600 secrets.yml
nano secrets.yml          # กรอก Client ID / Secret จากขั้นตอนที่ 5
nano site_settings.yml    # แทนที่ <<FILL: …>> ของ title, site_description และฟิลด์อื่น
sudo /opt/dsh-app/infra/forum/scripts/apply.sh
```

ถึงจะยังไม่มี `secrets.yml` หรือยังมีตัวคั่นใน `site_settings.yml` อยู่ก็รันก่อนได้ รายการที่ยังเป็นตัวคั่นกับวิธีล็อกอินที่ยังไม่มีข้อมูลรับรองจะถูกข้ามพร้อมพิมพ์ `!` ส่วนที่เหลือจะถูกเขียนลงไปตามปกติ พอเติมข้อมูลครบค่อยรันซ้ำอีกรอบ

- [ ] ในเอาต์พุตต้องไม่มีบรรทัดที่ขึ้นต้นด้วย `!` (ถ้ามีให้แก้ไฟล์ตามข้อความแจ้งแล้วรันซ้ำ)
- [ ] หน้าล็อกอินแสดงปุ่ม GitHub / LINUX DO / Gitee ครบ ลองกดล็อกอินทดสอบทีละช่องทาง
- [ ] หน้าหมวดหมู่แสดงหมวด ประกาศ (`公告`), ปลั๊กอิน (`插件`), แชร์คอนฟิก (`配置分享`), วิธีเล่น (`玩法`), ขอความช่วยเหลือ (`求助`), ฟีดแบ็ก (`反馈`) โดยหมวดติดเว็บ「网站反馈」จะถูกเปลี่ยนชื่อเป็น「反馈」 ส่วนหมวด「常规」ถ้าไม่ใช้ให้เข้าไปลบในหลังบ้านได้
- [ ] ถ้าล็อกอินบุคคลที่สามไม่ผ่าน: หลังบ้าน → Logs → Error Logs สำหรับ LINUX DO ลองเปิด `openid_connect_verbose_logging` เป็น `true` ชั่วคราว ส่วน Gitee เปิด `oauth2_debug_auth` แล้วลองใหม่

การตั้งค่าชุดนี้จะเขียนสิ่งต่อไปนี้ลงฟอรัม:
- ล็อกอินผ่านแอป: เพิ่ม `dshgo://forum/auth` เข้า `allowed_user_api_auth_redirects` กำหนดขอบเขตสิทธิ์ `read,write,notifications,session_info` และให้ผู้ใช้ใหม่ระดับ 0 ล็อกอินจากในแอปได้ด้วย
- ให้ลิงก์ `dshgo://` ในโพสต์กดเปิดได้ (เพิ่ม `dshgo` เข้า `allowed_href_schemes`)
- ตั้งภาษาเริ่มต้นเป็นภาษาจีนพร้อมค้นหาแบบตัดคำจีน ค่าความยาวขั้นต่ำของหัวข้อ/เนื้อหา/คำค้นภาษาจีนต้องเขียนระบุไว้ชัดๆ เพราะเมื่อล็อกภาษาด้วยตัวแปรสภาพแวดล้อม Discourse ยังคำนวณค่าเริ่มต้นเหล่านี้ตามภาษา en อยู่ (ทดสอบจริง 2026.10) หมวด「中文默认值」ใน `site_settings.yml` ระบุไว้ครบทีละรายการแล้ว
- โพสต์「เกี่ยวกับ」ของหมวดใหม่จะสร้างตามภาษาของไซต์ และหลังเขียนหมวดหมู่เสร็จจะล้างแคชหมวดหมู่ทันที (ไม่งั้น `/site.json` สำหรับผู้เยี่ยมชมจะยังติดหมวดเก่าอยู่ราว 30 นาที)
- ตั้งค่าระดับความน่าเชื่อถือ ระบบกันสแปมสำหรับชุมชนเปิดใหม่ และการสำรองข้อมูลรายวัน แต่ละรายการมีคอมเมนต์อธิบายไว้ใน `site_settings.yml`

## 7. คอมโพเนนต์ธีมการ์ดโค้ดแชร์

```bash
sudo /opt/dsh-app/infra/forum/scripts/install_theme.sh
```

- [ ] หลังบ้าน → รูปลักษณ์ → ธีม → คอมโพเนนต์ →「dsh-go 分享码卡片」→ ตั้งค่า:
  - `download_url`: `<<FILL: หน้าดาวน์โหลด dsh-go ขึ้นต้นด้วย https>>` (ปล่อยว่างไว้จะไม่แสดงปุ่ม「ดาวน์โหลด dsh-go」)
  - `landing_urls`: URL หน้าแลนดิ้งโค้ดแชร์ ค่าเริ่มต้นคือ `https://go.chimneys.ai/share/|https://go.dshtui.com/share/|https://ccch1mneyyy.github.io/dsh-go/share/` (โดเมนใหม่อยู่หน้าและคงโดเมน github.io เดิมไว้ให้ลิงก์เก่ายังใช้งานได้) ต้องตรงกับ `shareLandingUrl` ใน `app/lib/share_code/share_link.dart` ฝั่งแอป ถ้าเปลี่ยนโดเมนต้องแก้ทั้งสองฝั่งพร้อมกัน
- [ ] ลองตั้งโพสต์ทดสอบที่มีลิงก์แชร์ ตรวจว่าแสดงผลเป็นการ์ดและปุ่ม「ติดตั้งด้วย dsh-go」เปิดแอปขึ้นมาได้
- [ ] ถ้าภายหลังแก้คอมโพเนนต์นี้ แค่รันสคริปต์ด้านบนซ้ำก็อัปเดตได้ทันที

## 8. ฝั่งแอป

- [ ] ค่าคงที่ URL ฟอรัมใน dsh-go คือ `https://<โดเมนฟอรัม>` (`forumDefaultBaseUrl` ใน `app/lib/forum/forum_config.dart` ปัจจุบันคือ `https://forum.chimneys.ai` และเปลี่ยนชั่วคราวในเมนู「ตั้งค่าฟอรัม」ของแอปได้)
- [ ] ทดสอบไหลงานในแอปครบวงจร: เรียกดู → ล็อกอิน (เปิดเบราว์เซอร์ไปหน้าอนุญาต พอยืนยันแล้วเด้งกลับแอป) → โพสต์ → ออกจากระบบ

## 9. การสำรองข้อมูล

- [ ] ค่าเริ่มต้นจะสำรองข้อมูลอัตโนมัติวันละครั้ง เก็บย้อนหลัง 7 ชุด อยู่ที่ `/var/discourse/shared/standalone/backups/default/`
- [ ] การสำรองข้อมูลต่างสถานที่ เลือกทำอย่างใดอย่างหนึ่ง:
  - Object Storage: กรอกค่า S3 ใน `secrets.yml` ตั้ง `backup_location: "s3"` ใน `site_settings.yml` แล้วรัน `apply.sh` ซ้ำ
  - ซิงก์ไดเรกทอรีด้านบนไปเก็บอีกเครื่องเป็นระยะ (เช่น cron + rsync)
- [ ] การกู้คืน (ติดตั้ง Discourse เวอร์ชันเดียวกันบนเซิร์ฟเวอร์ใหม่แล้วเอาไฟล์สำรองไปวางในไดเรกทอรีด้านบน):

```bash
cd /var/discourse && ./launcher enter app
discourse enable_restore
discourse restore <ชื่อไฟล์สำรอง>.tar.gz
exit
```

## 10. การอัปเกรดและการดูแลประจำวัน

- [ ] อัปเกรด Discourse: เปิดเบราว์เซอร์ไปที่ `https://<โดเมนฟอรัม>/admin/upgrade` แล้วกดอัปเกรด หรือรันผ่านบรรทัดคำสั่ง `cd /var/discourse && git pull && ./launcher rebuild app` (เว็บจะดาวน์ไม่กี่นาที)
- [ ] อัปเดตระบบปฏิบัติการ: `apt update && apt upgrade` และเปิดใช้ `unattended-upgrades`
- [ ] ถ้าแก้ `app.yml` ต้องรัน `./launcher rebuild app` แต่ถ้าแก้ไฟล์ใน `settings/` แค่รัน `apply.sh` ซ้ำก็พอ
- [ ] ถ้าเจอคลื่นสแปม: เปลี่ยน `approve_unless_allowed_groups` ใน `site_settings.yml` เป็น `"1|2|11"` (ให้โพสต์จากผู้ใช้ระดับ 0 รอตรวจอนุมัติก่อน) แล้วรัน `apply.sh`
- [ ] ถ้าผู้ใช้หลายคนแจ้งเจอ 429 (คำขอมากเกินไป): เครือข่ายมือถือในจีนมักมีผู้ใช้จำนวนมากแชร์ IP ขาออกเดียวกัน สามารถเพิ่ม `reqs_per_minute` / `burst_per_minute` ของเทมเพลต `web.ratelimited` ใน `params` ของ `app.yml` แล้ว rebuild สำหรับโหมด Reverse Proxy ให้ตรวจก่อนว่าพร็อกซีส่ง `X-Real-IP` มาแล้ว (§3B) ไม่งั้นทุกคนจะแชร์โควตาจำกัดอัตราก้อนเดียวกันหมด

### การเปลี่ยนโดเมน (เช่น ย้ายจาก sslip.io ชั่วคราวไปโดเมนจริง)

1. ชี้ DNS ของโดเมนใหม่มาที่เซิร์ฟเวอร์ สำหรับโหมด Reverse Proxy ให้เพิ่มโดเมนใหม่และออกใบรับรองบนพร็อกซีเดิมด้วย
2. แก้ `DISCOURSE_HOSTNAME` ใน `app.yml` (เปลี่ยนอีเมลผู้ส่งด้วยถ้าเปลี่ยนโดเมนเมล) แล้วรัน `cd /var/discourse && ./launcher rebuild app`
3. แทนที่โดเมนเก่าในเนื้อหาที่มีอยู่แล้วบนฟอรัม:

```bash
cd /var/discourse && ./launcher enter app
discourse remap <โดเมนเก่า> <โดเมนใหม่>
rake posts:rebake
exit
```

4. อัปเดต callback URL ในแอป OAuth ทั้ง 3 ตัว (GitHub / LINUX DO / Gitee) เป็นโดเมนใหม่
5. อัปเดตค่าคงที่ URL ฟอรัมในแอป (`forumDefaultBaseUrl` ใน `app/lib/forum/forum_config.dart`) เป็นโดเมนใหม่

## 11. ความเสี่ยงที่ทราบอยู่แล้ว

- **การล็อกอิน LINUX DO ยังไม่ได้ทดสอบจริง**: เอนด์พอยต์และขอบเขตสิทธิ์อ้างอิงจากเอกสาร OIDC discovery ของ `connect.linux.do` ตัวปลั๊กอิน OIDC ของ Discourse จะเทียบค่า `sub` จากอินเทอร์เฟซข้อมูลผู้ใช้ (`/api/user`) ให้ตรงกับใน ID Token ซึ่งตรวจสอบไม่ได้จนกว่าจะมีข้อมูลรับรองจริง ถ้าล็อกอินแล้วฟ้อง `sub mismatch` ให้สลับไปใช้แผนสำรองด้านล่าง
- **แผนสำรอง**: ต่อ LINUX DO ผ่าน `oauth2-basic` แทน วิธีนี้จะทำให้ไซต์เดียวกันต่อ Gitee พร้อมกันไม่ได้ เพราะ `oauth2-basic` ตั้งได้แค่หนึ่งบริการต่อไซต์ ให้แทนที่บล็อก Gitee ใน `site_settings.yml` ด้วยคอนฟิกนี้:

```yaml
oauth2_authorize_url: "https://connect.linux.do/oauth2/authorize"
oauth2_token_url: "https://connect.linux.do/oauth2/token"
oauth2_user_json_url: "https://connect.linux.do/api/user"
oauth2_json_user_id_path: "id"
oauth2_json_username_path: "username"
oauth2_json_name_path: "name"
oauth2_json_avatar_path: "avatar_url"   # ยังไม่ยืนยัน
oauth2_json_email_path: "email"         # ยังไม่ยืนยัน
oauth2_send_auth_header: true            # ใช้เฉพาะ Basic header ตามวิธีเชื่อมต่อที่ทราบว่าใช้งานได้
oauth2_send_auth_body: false
oauth2_scope: ""
oauth2_button_title: "LINUX DO"
```

  เปลี่ยน callback URL เป็น `/auth/oauth2_basic/callback` กรอกข้อมูลรับรอง LINUX DO ในฟิลด์ `oauth2_*` ของ `secrets.yml` แล้วปล่อย `openid_connect_*` ว่างไว้
- **อีเมลของ Gitee**: Gitee คืนค่าเฉพาะอีเมลที่ผู้ใช้เปิดเป็นสาธารณะ ซึ่งส่วนใหญ่จะว่าง พอว่าง Discourse จะให้ผู้ใช้กรอกอีเมลเองแล้วยืนยัน SMTP เลยต้องใช้งานได้จริง

## 12. ค่าที่คุณต้องเตรียมไว้ให้ครบ

| ค่า | จุดที่ต้องกรอก |
|---|---|
| โดเมนฟอรัม | `DISCOURSE_HOSTNAME` ใน `app.yml`; ค่าคงที่ URL ฟอรัมในแอป; callback URL ของ OAuth ทั้ง 3 ตัว |
| IP ของเซิร์ฟเวอร์ | DNS A record |
| อีเมลผู้ดูแลระบบ | `DISCOURSE_DEVELOPER_EMAILS` ใน `app.yml` (ใส่ `LETSENCRYPT_ACCOUNT_EMAIL` เหมือนกันได้) |
| เซิร์ฟเวอร์ / พอร์ต / ชื่อผู้ใช้ / รหัสผ่าน SMTP | `DISCOURSE_SMTP_*` ใน `app.yml` |
| อีเมลผู้ส่ง (ผ่าน SPF / DKIM แล้ว) | `DISCOURSE_NOTIFICATION_EMAIL` ใน `app.yml` |
| ชื่อฟอรัม, คำแนะนำบรรทัดเดียว, คำแนะนำสั้น, อีเมลติดต่อ | `title` / `site_description` / `short_site_description` / `contact_email` ใน `site_settings.yml` |
| GitHub Client ID / Secret | `secrets.yml` |
| LINUX DO Client ID / Secret | `secrets.yml` |
| Gitee Client ID / Secret | `secrets.yml` |
| URL คลัง dsh-app (สำหรับดึงคอนฟิกบนเซิร์ฟเวอร์) | ขั้นตอน 3.2 |
| URL หน้าดาวน์โหลด dsh-go | ตั้งค่า `download_url` ของคอมโพเนนต์ธีม |
| URL หน้าแลนดิ้งโค้ดแชร์ (ถ้าเปลี่ยน) | ตั้งค่า `landing_urls` ของคอมโพเนนต์ธีม โดยต้องตรงกับ `shareLandingUrl` ในแอป |
| ทางเลือกเสริม: คีย์เข้าถึง S3, region, bucket, endpoint | `secrets.yml` + `backup_location` ใน `site_settings.yml` |
| ทางเลือกเสริม: MaxMind Account ID / License Key | `app.yml` |
| ทางเลือกเสริม: ชื่อนิติบุคคล กฎหมายที่ใช้บังคับ และเขตอำนาจศาลในเงื่อนไขการให้บริการ | `company_name` / `governing_law` / `city_for_disputes` ใน `site_settings.yml` |

## 13. ขั้นตอนที่ต้องทำด้วยมือ

ส่วนที่สคริปต์ทำให้ได้รวมอยู่ใน `scripts/` หมดแล้ว แต่รายการด้านล่างต้องใช้บัญชีหรือการตัดสินใจของคน ตอนดีพลอยอัตโนมัติต้องส่งมอบให้ผู้ดูแลเว็บไซต์ดำเนินการ:

| ขั้นตอน | เหตุผล |
|---|---|
| สมัครบริการ SMTP และเพิ่ม SPF / DKIM / DMARC ใน DNS | ต้องใช้บัญชีและสิทธิ์คุมโดเมนของผู้ดูแลเว็บไซต์ ถ้าไม่มี SMTP จะส่งอีเมลยืนยันการสมัครไม่ได้ |
| ลงทะเบียนแอป OAuth บน GitHub, LINUX DO, Gitee (§5) แล้วกรอกลง `secrets.yml` | ต้องใช้บัญชีส่วนตัวของผู้ดูแลเว็บไซต์ |
| กรอกชื่อฟอรัม คำแนะนำ และอีเมลติดต่อใน `site_settings.yml` | ข้อความขึ้นกับการตัดสินใจของผู้ดูแลเว็บไซต์ |
| สร้างผู้ดูแลระบบคนแรก (§4) | ต้องรับอีเมลยืนยัน หรือรัน `rake admin:create` แบบโต้ตอบใน Terminal |
| ตั้งค่า `download_url` ของคอมโพเนนต์ธีม (§7) | หน้าดาวน์โหลดขึ้นกับผู้ดูแลเว็บไซต์ และกรอกผ่านหน้าตั้งค่าหลังบ้าน |
| โหมด Reverse Proxy: คอนฟิกไซต์และใบรับรองของพร็อกซีที่มีอยู่ (§3B) | ขึ้นอยู่กับชนิดและวิธีตั้งค่าพร็อกซีที่รันอยู่บนเซิร์ฟเวอร์นั้น |
| เปลี่ยนจากโดเมนชั่วคราวเป็นโดเมนจริง (§10) | ต้องมีโดเมนจริงพร้อมใช้งาน |
