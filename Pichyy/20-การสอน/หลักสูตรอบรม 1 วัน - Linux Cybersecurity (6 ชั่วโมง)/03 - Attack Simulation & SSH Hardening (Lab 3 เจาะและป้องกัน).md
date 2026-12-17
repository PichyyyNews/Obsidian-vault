---
title: "03 — Attack Simulation & SSH Hardening (Lab 3: จำลองการเจาะและป้องกัน)"
aliases:
  - Module 3 Attack Simulation & SSH Hardening
  - Lab 3 จำลองการเจาะและป้องกัน
  - Brute-force Hydra และ fail2ban
tags:
  - การสอน
  - cybersecurity
  - ssh
  - hardening
  - brute-force
  - hydra
  - fail2ban
module: 3
duration: 1.5 ชั่วโมง
created: 2026-12-02
updated: 2026-12-02
status: พร้อมใช้งาน
---

# Module 3: Attack Simulation & SSH Hardening

*(เวลาเรียนรวม: 1 ชั่วโมง 30 นาที — ทฤษฎี 45 นาที + ปฏิบัติ Lab 3: 45 นาที)*

> [!INFO] เป้าหมายการเรียนรู้ประจำ Module 3
> 1. อธิบายความแตกต่างระหว่าง **Brute-force Attack** และ **Dictionary Attack** ได้
> 2. ใช้เครื่องมือ **`hydra`** เพื่อจำลองการโจมตีรหัสผ่าน SSH และเห็นอันตรายของการใช้รหัสผ่านอ่อนได้
> 3. ตั้งค่า **SSH Hardening** (`/etc/ssh/sshd_config`) โดยปิด Root Login และย้ายพอร์ตเริ่มต้นได้
> 4. ติดตั้งและตั้งค่า **`fail2ban`** เพื่อแบน IP ผู้บุกรุกแบบอัตโนมัติได้

---

## ส่วนที่ 1: ทฤษฎี (Theory)

### 1.1 การทำงานของ Brute-force Attack และ Dictionary Attack

เมื่อแฮกเกอร์สแกนเจอว่าพอร์ต `22` (SSH) เปิดอยู่ เป้าหมายต่อไปคือการเดารหัสผ่านเพื่อล็อกอินเข้าควบคุมเครื่อง:

- **Brute-force Attack (ถึกตรงตัว):** ลองสุ่มตัวอักษรทุกตัวที่เป็นไปได้ (`aaaa`, `aaab`, `aaac`...) ใช้เวลานานมากหากรหัสผ่านยาว
- **Dictionary Attack (ใช้พจนานุกรมคำศัพท์):** นำรายการรหัสผ่านยอดฮิตที่หลุดออกมาจากฐานข้อมูลทั่วโลก (เรียกว่า **Wordlist** เช่น `123456`, `password`, `admin123`) มายิงทดสอบทีละบรรทัดด้วยความเร็วสูงหลายร้อยครั้งต่อวินาที

---

### 1.2 หลักการ SSH Hardening (เสริมเกราะให้ประตู SSH)

เพื่อไม่ให้บอทหรือแฮกเกอร์เจาะเข้าประตู SSH ได้ง่าย ๆ มี 4 มาตรการมาตรฐานที่ผู้ดูแลระบบต้องทำเสมอ:

1. **ปิดการล็อกอินด้วย `root` โดยตรง (`PermitRootLogin no`):**
   - บอททุกตัวบนโลกนี้รู้ว่าเครื่อง Linux ทุกเครื่องมีบัญชีชื่อ `root` จึงยิงเดารหัสมาที่ชื่อนี้ก่อนเสมอ
   - หากปิดไว้ แฮกเกอร์ต้องเดาให้ถูกทั้ง **ชื่อ User** และ **รหัสผ่าน** จึงจะเข้าได้
2. **เปลี่ยนพอร์ตเริ่มต้นจาก `22` เป็นพอร์ตอื่น (เช่น `2222`):**
   - ช่วยลดปริมาณการถูกบอทอัตโนมัติสแกนเจอลงได้มากกว่า 90% และทำให้ไฟล์ Log สะอาดขึ้น
3. **ใช้ SSH Key-based Authentication แทนรหัสผ่าน (`PasswordAuthentication no`):**
   - ในระบบ Production จริง จะใช้กุญแจคู่ Public/Private Key แทนการพิมพ์รหัสผ่าน ทำให้การยิง Brute-force ไร้ผล 100%
4. **ติดตั้ง `fail2ban` (ระบบยามเฝ้า Log และแบน IP อัตโนมัติ):**
   - คอยเฝ้าดูไฟล์ `/var/log/auth.log` หากพบ IP ใดกรอกรหัสผิดเกินจำนวนที่กำหนด จะสั่ง Firewall บล็อก IP นั้นทันที

#### แผนภาพการทำงานของ `fail2ban`

```mermaid
flowchart LR
    H["ผู้โจมตี (Hydra)<br>IP: 192.168.1.99"] -->|"เดารหัสผ่านผิด 3 ครั้ง"| SSH["SSH Server<br>บันทึก Error ลง /var/log/auth.log"]
    SSH --> F2B{"fail2ban<br>ตรวจจับ: ผิด >= maxretry ?"}
    F2B -->|"ใช่ (เกิน 3 ครั้งใน 10 นาที)"| BAN["สั่ง Firewall (iptables/ufw)<br>แบน IP 192.168.1.99 ทันที!"]
    BAN -->|"เวลาผ่านไป (bantime)"| UNBAN["ปลดแบนอัตโนมัติ"]
```

---

## ส่วนที่ 2: ปฏิบัติการ Lab 3 — จำลองการเจาะและป้องกัน

> [!CAUTION] ข้อตกลงจริยธรรม (Rules of Engagement)
> การใช้ `hydra` ยิงทดสอบรหัสผ่าน อนุญาตให้ทำได้ **เฉพาะกับเครื่อง Lab ที่ได้รับอนุญาตในห้องเรียนเท่านั้น** ห้ามนำไปยิงใส่เครื่องอื่นภายนอกโดยเด็ดขาด

### ขั้นตอนที่ 1: ฝ่ายรุก — จำลองยิง Brute-force เข้า SSH ด้วย `hydra`

1. *(เตรียมการบน Target)* สร้างผู้ใช้ทดสอบที่มีรหัสผ่านอ่อนแอ (เช่น `student1` รหัสผ่าน `123456` — ลบออกหลังจบแล็บ):
   ```bash
   sudo adduser student1
   ```
2. *(ฝั่งผู้โจมตี)* สร้างไฟล์ Wordlist ตัวอย่างชื่อ `pass.txt`:
   ```bash
   cat << 'EOF' > pass.txt
   admin
   password
   qwerty
   123456
   letmein
   root123
   EOF
   ```
3. รันคำสั่ง `hydra` เพื่อโจมตีบัญชี `student1` บนพอร์ต `22`:
   ```bash
   hydra -l student1 -P pass.txt ssh://<IP_เป้าหมาย> -t 4 -V
   ```
   - `-l`: ระบุชื่อผู้ใช้ที่ต้องการเจาะ
   - `-P`: ระบุไฟล์ Wordlist รหัสผ่าน
   - `-t 4`: จำนวน Thread ที่ยิงพร้อมกัน (4 ช่องทาง)
   - `-V`: แสดงผลลัพธ์ทุกครั้งที่ลอง (Verbose)

   **สังเกตผลลัพธ์:** `hydra` จะเจอรหัสผ่าน `123456` ภายในเวลาไม่กี่วินาที!

---

### ขั้นตอนที่ 2: ฝ่ายรับ — ตั้งค่า SSH Hardening

แก้ไขไฟล์ตั้งค่า SSH Server:
```bash
sudo nano /etc/ssh/sshd_config
```
ค้นหาและแก้ไขค่า 2 จุดนี้ (ลบเครื่องหมาย `#` ด้านหน้าออกหากมี):
```text
Port 2222
PermitRootLogin no
```
บันทึกไฟล์ (`Ctrl + O`, `Enter`, `Ctrl + X`) แล้วอัปเดต Firewall ก่อนรีสตาร์ต SSH:
```bash
# 1. เปิดพอร์ต 2222 ใน UFW ก่อน และลบพอร์ต 22 ออก
sudo ufw allow 2222/tcp
sudo ufw delete allow 22/tcp

# 2. ตรวจสอบความถูกต้องของ config ก่อนรีสตาร์ต (ถ้าไม่ขึ้นอะไรแปลว่าผ่าน)
sudo sshd -t

# 3. รีสตาร์ต SSH Service
sudo systemctl restart ssh
```

**ทดสอบเข้า SSH พอร์ตใหม่:** `ssh -p 2222 student1@<IP_เป้าหมาย>`

---

### ขั้นตอนที่ 3: ติดตั้งและเปิดใช้งาน `fail2ban`

1. คัดลอกไฟล์ตั้งค่ามาตรฐานมาเป็น `jail.local` (ห้ามแก้ไฟล์ `jail.conf` โดยตรงเพราะจะโดนทับเวลาอัปเดต):
   ```bash
   sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
   sudo nano /etc/fail2ban/jail.local
   ```
2. เลื่อนลงไปหาหมวด `[sshd]` แล้วเพิ่ม/แก้ไขค่าให้เป็นดังนี้:
   ```ini
   [sshd]
   enabled = true
   port = 2222
   maxretry = 3
   findtime = 10m
   bantime = 10m
   ```
   *(ความหมาย: หากกรอกผิด 3 ครั้ง ภายใน 10 นาที ให้แบน IP ทันทีเป็นเวลา 10 นาที)*
3. รีสตาร์ตและตรวจสอบสถานะ `fail2ban`:
   ```bash
   sudo systemctl enable --now fail2ban
   sudo fail2ban-client status sshd
   ```

---

### ขั้นตอนที่ 4: ทดสอบยิง `hydra` ซ้ำเพื่อดูการป้องกัน

ลองยิง `hydra` ไปที่พอร์ตใหม่ (`-s 2222`):
```bash
hydra -l student1 -P pass.txt -s 2222 ssh://<IP_เป้าหมาย> -t 4 -V
```
*(หากฝั่ง Target เช็กด้วย `sudo fail2ban-client status sshd` จะเห็น IP ของผู้โจมตีถูกขึ้นบัญชี **`Banned IP list`** ทันที และการเชื่อมต่อจะถูกตัดขาด)*

> [!TIP] วิธีปลดแบน IP ตัวเอง (กรณีเผลอทดสอบแล้วโดนแบน)
> ```bash
> sudo fail2ban-client set sshd unbanip <IP_ที่ถูกแบน>
> ```
