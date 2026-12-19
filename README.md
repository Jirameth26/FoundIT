# FoundIt — ระบบแจ้งของหายและค้นหาสิ่งของที่พบ

> *"Lost something? Let's find it together."*

**FoundIt** เป็นเว็บแอปพลิเคชันศูนย์กลางสำหรับแจ้งของหายและค้นหาสิ่งของที่พบภายในมหาวิทยาลัย ช่วยให้นักศึกษา อาจารย์ และบุคลากรสามารถลงประกาศ ค้นหา ส่งเบาะแส ยืนยันความเป็นเจ้าของ และติดต่อรับของคืนได้อย่างรวดเร็วและปลอดภัย

🔗 **Live Demo:** [https://foundit-online.infinityfreeapp.com/?i=1](https://foundit-online.infinityfreeapp.com/?i=1)

---

## ✨ ฟีเจอร์หลัก (Features)

### 👤 สำหรับผู้ใช้งานทั่วไป (User)
1. **หน้าแรก (Home):** ช่องค้นหาด่วน (Quick Search) พร้อมแท็กหมวดหมู่ยอดนิยม (`กระเป๋า`, `อิเล็กทรอนิกส์`, `บัตร`, `กุญแจ`), แสดงสถิติแบบเรียลไทม์ (ประกาศของหาย / สิ่งของที่พบ / ส่งคืนเจ้าของแล้ว) และรายการประกาศล่าสุด
2. **สมัครสมาชิก (Register):** สร้างบัญชีด้วยชื่อ-นามสกุล อีเมล รหัสนักศึกษา (ไม่บังคับ) และรหัสผ่าน
3. **เข้าสู่ระบบ (Login):** ยืนยันตัวตนเพื่อจัดการประกาศ ส่งคำขอรับของ/เบาะแส และดูข้อมูลติดต่อของผู้โพสต์ (ซ่อนเบอร์โทรและโซเชียลมีเดียจากผู้ที่ยังไม่เข้าสู่ระบบเพื่อป้องกันสแปม)
4. **ค้นหาสิ่งของ (Search):** ค้นหาด้วยคำสำคัญ พร้อมตัวกรองหลายเงื่อนไข ได้แก่ ประเภทประกาศ (ของหาย / ของที่พบ), หมวดหมู่, สี และสถานที่ รองรับการสลับมุมมองแบบ Grid และ List
5. **แจ้งสิ่งของสูญหาย (Report Lost Item):** ลงประกาศของหายพร้อมระบุรายละเอียด สถานที่ วันที่ อัปโหลดรูปภาพ (รองรับ `JPG`, `PNG`, `WEBP` ขนาดไม่เกิน 5 MB) และช่องทางติดต่อ (เบอร์โทรศัพท์, LINE ID, Facebook, Instagram)
6. **แจ้งพบสิ่งของ (Report Found Item):** ลงประกาศเมื่อพบสิ่งของ พร้อมคำแนะนำด้านความปลอดภัยไม่ให้เปิดเผยรายละเอียดเฉพาะที่ใช้ยืนยันความเป็นเจ้าของ
7. **จัดการประกาศ (Manage Posts):** ดู แก้ไข เปลี่ยนสถานะประกาศ (`กำลังตามหา`, `มีผู้พบสิ่งของ`, `ส่งคืนแล้ว`), ลบประกาศ และตรวจสอบคำขอรับของ (Claims)
8. **การแจ้งเตือน (Notifications):** แจ้งเตือนเมื่อมีผู้ส่งคำขอรับของหรือส่งเบาะแส พร้อมแสดงข้อความและข้อมูลติดต่อ
9. **ตั้งค่าบัญชี (Account Settings):** แก้ไขข้อมูลส่วนตัว รวมถึงเบอร์โทรศัพท์และ LINE ID เพื่อใช้เป็นค่าเริ่มต้นในการลงประกาศ
10. **โหมดมืด (Dark Mode):** รองรับการสลับธีมสว่าง/มืดจากแถบนำทางด้านบน และจดจำค่าที่เลือกไว้ในเบราว์เซอร์

### 🛡️ สำหรับผู้ดูแลระบบ (Admin)
11. **แดชบอร์ดแอดมิน (Admin Dashboard):** แสดงภาพรวมสถิติทั้งหมด กราฟแท่งจำนวนประกาศแยกตามเดือนย้อนหลัง 6 เดือน กราฟโดนัทแสดงหมวดหมู่ที่พบมากที่สุด และสิทธิ์จัดการประกาศทั้งหมดในระบบ
12. **รายงานสถิติ (Reports):** กรองข้อมูลตามช่วงวันที่และประเภทประกาศ คำนวณอัตราการส่งคืนสำเร็จ (%) พร้อมฟังก์ชัน **พิมพ์รายงาน (Print)** และ **ส่งออกไฟล์ CSV (Export CSV)**

---

## 🛠️ เทคโนโลยีที่ใช้ (Tech Stack)

- **Frontend:** HTML5, CSS3 (Responsive Design + Dark Mode), Vanilla JavaScript, [Lucide Icons](https://lucide.dev/), Google Fonts (`Prompt`)
- **Backend:** PHP (JSON API ภายใต้โฟลเดอร์ `api/`)
- **Database:** MySQL / MariaDB (เชื่อมต่อผ่าน PHP PDO `utf8mb4` พร้อมระบบลบประกาศที่ส่งคืนแล้วเกิน 3 วันอัตโนมัติ)
- **Deployment:** [InfinityFree](https://www.infinityfree.com/) (รองรับการรันบน Localhost ด้วย XAMPP)

---

## 🗄️ โครงสร้างฐานข้อมูล (Database Schema)

ฐานข้อมูลประกอบด้วย 4 ตารางหลัก (ดูแผนภาพ ERD ได้ที่ [Figma ER Diagram](https://www.figma.com/design/Hwqa67Li0YdzYMPTvCcojP/Untitled?node-id=0-1&t=CbiCh4EATkcZdHJO-1)):

| ตาราง (Table) | คำอธิบาย | คอลัมน์สำคัญ |
|---|---|---|
| `users` | ข้อมูลผู้ใช้งานและสิทธิ์ | `id`, `student_id`, `fullname`, `email`, `password_hash`, `phone`, `line_id`, `role` (`user`/`admin`) |
| `items` | ประกาศของหายและของที่พบ | `id` (`FI-001`), `user_id`, `type` (`lost`/`found`), `title`, `category`, `color`, `location`, `event_date`, `status` (`searching`/`found`/`returned`), `returned_at`, `image`, `contact_*` |
| `claims` | คำขอรับของ / ยืนยันความเป็นเจ้าของ | `id`, `item_id`, `user_id`, `claim_text`, `contact_info`, `status` (`pending`/`approved`/`rejected`) |
| `clues` | เบาะแสที่ผู้ใช้ส่งให้เจ้าของประกาศ | `id`, `item_id`, `user_id`, `message`, `contact_info` |

---

## 🚀 การติดตั้งและรันบนเครื่อง (Local Setup)

1. **Clone โปรเจกต์** ไปไว้ในโฟลเดอร์ `htdocs` ของ XAMPP (เช่น `/Applications/XAMPP/htdocs/FoundIT` หรือ `C:\xampp\htdocs\FoundIT`):
   ```bash
   git clone https://github.com/<your-username>/FoundIT.git
   ```
2. **สร้างฐานข้อมูล MySQL:**
   - เปิด **phpMyAdmin** แล้วสร้างฐานข้อมูลชื่อ `foundit_db` (Collation: `utf8mb4_unicode_ci`)
   - นำเข้าไฟล์ `foundit_db.sql`
3. **ตั้งค่าการเชื่อมต่อฐานข้อมูล:**
   - สำหรับ Localhost (XAMPP): ค่าเริ่มต้นใน `api/db.php` คือ `host: 127.0.0.1`, `db: foundit_db`, `user: root`, `pass: ""`
   - สำหรับ Deploy บนโฮสติ้ง (เช่น InfinityFree): คัดลอก `api/db.local.example.php` เป็น `api/db.local.php` แล้วกรอกข้อมูลฐานข้อมูลจริง (ไฟล์ `db.local.php` ถูกตั้งค่าไว้ใน `.gitignore` เพื่อไม่ให้หลุดขึ้น GitHub)
4. **เปิดใช้งานเว็บแอป:**
   - สตาร์ท Apache และ MySQL ใน XAMPP
   - เข้าใช้งานผ่าน `http://localhost/FoundIT/`

---

## 📁 โครงสร้างโฟลเดอร์ (Project Structure)

```text
FoundIT/
├── index.php / index.html      # หน้าแรก (Home)
├── search.html                 # หน้าค้นหาและกรองสิ่งของ
├── report-lost.html            # หน้าแจ้งของหาย
├── report-found.html           # หน้าแจ้งพบของ
├── login.html / register.html  # หน้าเข้าสู่ระบบและสมัครสมาชิก
├── api/
│   ├── db.php                  # การเชื่อมต่อฐานข้อมูล PDO และ Helper
│   ├── auth.php                # API สมัครสมาชิก / เข้าสู่ระบบ / โปรไฟล์
│   ├── items.php               # API จัดการประกาศ (CRUD + สถานะ)
│   └── claims.php              # API คำขอรับของ (Claims) และเบาะแส (Clues)
├── assets/
│   ├── css/                    # สไตล์ชีต (style, components, responsive)
│   ├── js/                     # สคริปต์ฝั่ง Frontend (app, search, mock-data ฯลฯ)
│   └── images/                 # ไอคอนและภาพประกอบ
└── foundit_db.sql              # ไฟล์โครงสร้างและข้อมูลเริ่มต้นของฐานข้อมูล
```

---

## 👥 ผู้พัฒนา (Contributors)

- `นายสราวุฒิ พรมโคตร`
- `นายจิรเมธ จุ้ยกำจร`
- `นายปัญจพล สุวรรณรังษี`
