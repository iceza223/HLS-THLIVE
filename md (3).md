# คู่มือติดตั้ง X2 HLS บน VPS ใหม่

แพ็กเกจนี้มีหน้าเว็บหลัก หน้าแสดงคิว HLS แดชบอร์ด Admin, API สำหรับ Admin, โปรแกรมจัดการ HLS, Nginx template และ systemd services ตัวติดตั้งจะตั้งโดเมนหลักพร้อม `www` และสร้าง Basic Auth ใหม่ให้

## สิ่งที่ต้องเตรียม

- VPS ใหม่ที่ใช้ Ubuntu 22.04 หรือ 24.04 LTS พร้อมสิทธิ์ `root` หรือ `sudo`
- Public IPv4 ของ VPS
- โดเมนที่แก้ DNS ได้
- เปิด inbound TCP พอร์ต 22, 80 และ 443 ใน firewall ของผู้ให้บริการ; หากเปิด UFW ต้องอนุญาต SSH ก่อนเพื่อไม่ให้ล็อกตัวเองออก
- อินเทอร์เน็ตขาออกสำหรับติดตั้งแพ็กเกจ, ดึง API และรับสตรีม

แพ็กเกจนี้ไม่รวมใบรับรอง TLS, รหัสผ่าน Admin, ข้อมูล cache/history หรือ HLS segment จาก VPS เดิม ข้อมูลเหล่านี้จะเริ่มใหม่บน VPS ใหม่

## 1. ตั้ง DNS ให้ชี้ไปยัง VPS ใหม่

ที่ผู้ให้บริการ DNS สร้างระเบียนดังนี้ โดยแทน `NEW_VPS_IP` ด้วย Public IPv4 ของ VPS ใหม่:

| ชื่อ | ชนิด | ค่า |
|---|---|---|
| `@` | A | `NEW_VPS_IP` |
| `www` | CNAME | โดเมนหลัก เช่น `example.com` |

จะใช้ระเบียน A สำหรับ `www` ที่ชี้ไป IP เดียวกันแทน CNAME ก็ได้ รอให้ DNS เผยแพร่ แล้วตรวจสอบ:

```bash
dig +short A example.com
dig +short A www.example.com
```

ทั้งสองชื่อควรชี้ไปยัง VPS ใหม่ หากใช้ DNS proxy ให้ตั้งเป็น DNS-only ชั่วคราวระหว่างขอใบรับรอง TLS หรือยืนยันว่า HTTP challenge ผ่านพอร์ต 80 ได้

## 2. อัปโหลดและแตกไฟล์

อัปโหลดไฟล์ `x2-project-vps-new.tar.gz` ไปยัง VPS ใหม่ จากเครื่องของคุณตัวอย่างเช่น:

```bash
scp x2-project-vps-new.tar.gz root@NEW_VPS_IP:/root/
```

จากนั้น SSH เข้า VPS แล้วแตกไฟล์:

```bash
ssh root@NEW_VPS_IP
cd /root
tar -xzf x2-project-vps-new.tar.gz
cd x2-project-vps-new
```

## 3. ติดตั้งเว็บและบริการ

เรียกตัวติดตั้งโดยใส่โดเมนหลัก ไม่ต้องใส่ `www`:

```bash
sudo bash install.sh example.com
```

ติดตั้งจะแจ้งให้กำหนดผู้ใช้ Admin โดยค่าเริ่มต้นคือ `admin` จากนั้นให้กรอกรหัสผ่านอย่างน้อย 8 ตัวอักษร ช่องรหัสผ่านจะไม่แสดงตัวอักษรขณะพิมพ์ รหัสผ่านจะถูกเก็บเป็น bcrypt hash ในไฟล์ Nginx ไม่ได้ฝังไว้ใน source package

หากป้อน `www.example.com` ตัวติดตั้งจะตัด `www.` ออก แล้วกำหนดให้โดเมนหลักและ `www` ใช้เว็บชุดเดียวกัน

ตัวติดตั้งจะติดตั้ง Nginx, FFmpeg, Python, Certbot, คัดลอกหน้าเว็บและสคริปต์, สร้างรหัสผ่าน Admin ใหม่ และเปิดบริการอัตโนมัติ โดยสำรองไฟล์เดิมที่พบไว้ใต้ `/root/x2-backup-*`

## 4. เปิด HTTPS สำหรับทั้งสองชื่อ

หลัง DNS ของโดเมนหลักและ `www` ชี้มายัง VPS แล้ว และพอร์ต 80/443 เปิดใช้งาน ให้รัน:

```bash
sudo certbot --nginx --redirect -d example.com -d www.example.com
```

เปลี่ยน `example.com` ให้เป็นโดเมนจริงของคุณ Certbot จะตั้งค่า HTTPS และ redirect จาก HTTP ให้

## 5. ตรวจสอบการติดตั้ง

```bash
sudo nginx -t
sudo systemctl status nginx --no-pager
sudo systemctl status x2-admin-api.service --no-pager
sudo systemctl status x2-hls-manager.service --no-pager
sudo journalctl -u x2-hls-manager.service -n 80 --no-pager
```

เว็บทุกหน้าจะอยู่บนโดเมนหลักและ `www`:

- หน้าเว็บ: `https://example.com/` และ `https://www.example.com/`
- Admin: `https://example.com/admin/` และ `https://www.example.com/admin/`
- คิว HLS: `https://example.com/hls-queue.html`
- Playlist: `https://example.com/live-playlist.m3u`

หน้า Admin และ Admin API มี Basic Auth เพิ่มอีกชั้น ใช้ชื่อผู้ใช้และรหัสผ่านที่กรอกตอนติดตั้ง รหัสผู้ใช้เริ่มต้นคือ `admin`

## ไฟล์และบริการในแพ็กเกจ

- `var/www/html/index.html` — หน้าเว็บหลัก
- `var/www/html/hls-queue.html` — หน้าคิว HLS
- `var/www/html/admin/index.html` — แดชบอร์ด Admin พร้อมธีมที่ปรับแล้วและเรียงข้อมูล API ใหม่ล่าสุดขึ้นก่อน
- `usr/local/bin/hls-manager.py` — ดึงข้อมูลและจัดการ HLS
- `usr/local/bin/x2-admin-api.py` — API สำหรับแดชบอร์ด Admin
- `etc/nginx/sites-available/x2-template.conf` — Nginx template สำหรับโดเมนหลักและ `www`
- `etc/systemd/system/` — services ที่เริ่มอัตโนมัติเมื่อบูต
- `install.sh` — ตัวติดตั้งสำหรับ VPS ใหม่

ข้อมูลเริ่มต้นเป็นค่าว่าง ระบบจะดึง API ต้นทางทุกประมาณ 20 วินาที กรองรายการซ้ำกับ playlist ที่ตั้งไว้ และรองรับสูงสุด 30 ห้อง

## แก้ปัญหาเบื้องต้น

หาก Certbot แจ้งว่าโดเมนไม่ชี้มายังเครื่อง ให้ตรวจ `dig +short A example.com` และ `dig +short A www.example.com` แล้วตรวจ firewall พอร์ต 80/443 ก่อนลองใหม่

หากหน้า Admin ตอบ `401 Authorization Required` ให้เข้าสู่ระบบด้วย Basic Auth ที่ตั้งไว้ระหว่างติดตั้ง ตรวจสถานะบริการด้วย `systemctl status` และดู log ของ `x2-hls-manager.service` หาก API หรือ HLS ยังไม่เริ่มทำงาน
