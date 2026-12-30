# Allianz Client Summary (สรุปข้อมูลลูกค้าประกัน อลิอันซ์ อยุธยา)

ระบบฐานข้อมูลลูกค้าประกันภัยและ LINE Bot แจ้งเตือนวันครบรอบชำระเบี้ยสำหรับตัวแทน **อลิอันซ์ อยุธยา ประกันชีวิต**  
ออกแบบสถาปัตยกรรมแบบ **GitHub Pages (Frontend) + Supabase (PostgreSQL + Edge Function `api` + `pg_cron`)**

## สถาปัตยกรรมระบบ

- **Frontend (React + Vite + Tailwind CSS)**:
  - โฮสต์บน GitHub Pages (`vite.config.ts` ใช้ `base: './'` และ build ผ่าน `.github/workflows/deploy-pages.yml`)
  - เชื่อมต่อ Backend ผ่าน `VITE_API_BASE` ใน `.env.production` (`https://wiaridqqggingcsuolae.supabase.co/functions/v1/api`)
  - ระบบล็อกอินหน้าเว็บด้วยรหัสผ่าน (เก็บแบบ Salted SHA-256 hash ในตาราง `app_settings` และสามารถเปลี่ยนได้ในหน้า **ตั้งค่าระบบ & LINE API**)
  - เมนู **นำเข้า PDF / รูปแคปแอป / CSV** อยู่ในหน้า **ตั้งค่าระบบ & LINE API** เพื่อความเป็นระเบียบของหน้า Dashboard, ฐานข้อมูลลูกค้า และกรมธรรม์
- **Backend (Supabase Edge Function `api` + PostgreSQL)**:
  - ฐานข้อมูล PostgreSQL (`customers`, `policies`, `payment_records`, `notification_logs`, `app_settings`, `bot_chat_logs`)
  - ระบบแจ้งเตือนอัตโนมัติผ่าน `pg_cron` (`*/15 * * * *`) เรียก `POST /cron/daily` เพื่อส่งแจ้งเตือนตามเวลาที่ตั้งค่าไว้ (เขตเวลา `Asia/Bangkok`)
  - **LINE Bot (Messaging API)**: เน้น 3 งานหลัก ได้แก่
    1. แจ้งเตือนวันครบรอบชำระเบี้ยอัตโนมัติ (Flex Message)
    2. พิมพ์เช็คข้อมูลลูกค้า / กรมธรรม์ / ความคุ้มครอง (`สรุปภาพรวม`, `ค้างจ่าย`, `วันนี้`, `ครบกำหนด 7 วัน`, `ครบกำหนด 30 วัน`, `เดือนนี้`, `ความคุ้มครอง <ชื่อ/เลข>`, `รายละเอียด <เลข>`, `myid`, `ช่วยเหลือ`)
    3. บันทึกการชำระเงินผ่าน LINE (`ชำระแล้ว <เลขกรมธรรม์>`)

## คำสั่งพัฒนาและทดสอบ (Local)

```bash
npm install
npm run typecheck
npm run build
npm test
```

## การตั้งค่าใช้งานจริง (หน้าตั้งค่า & LINE Bot เวอร์ชันล่าสุด)

1. เข้าสู่ระบบหน้าเว็บด้วยรหัสผ่านที่ตั้งค่าไว้ แล้วไปที่เมนู **ตั้งค่า**
2. สร้างบัญชี LINE Official Account ที่ [manager.line.biz](https://manager.line.biz) → **Settings (ตั้งค่า)** → **Messaging API** → กด **Enable Messaging API** (เลือกหรือสร้าง Provider)
3. ใน [manager.line.biz](https://manager.line.biz) ไปที่ **Settings** → **Response settings (ตั้งค่าการตอบกลับ)** → เปิด **Webhooks = ON** และปิด **Auto-response messages = OFF**
4. เข้า [developers.line.biz/console](https://developers.line.biz/console/) เลือก Channel ที่ตรงกับบัญชี OA ข้อ 2:
   - คัดลอก **Channel secret** (แท็บ Basic settings) และ **Channel access token (long-lived)** (แท็บ Messaging API) มาวางในหน้าตั้งค่าเว็บ แล้วกด **ทดสอบการเชื่อมต่อ LINE**
   - ในแท็บ **Messaging API** → **Webhook settings** วาง Webhook URL (`https://wiaridqqggingcsuolae.supabase.co/functions/v1/api/line/webhook`) → กด **Update** → เปิด **Use webhook** → กด **Verify**
5. สแกน QR Code แอดบอทเป็นเพื่อน (หรือเชิญเข้ากลุ่ม) พิมพ์ `myid` แล้วนำ User ID / Group ID มาเพิ่มในรายชื่อผู้รับแจ้งเตือน
6. (ตัวเลือก) ใส่ **Gemini API Key** จาก Google AI Studio หากต้องการอัปโหลดรูปแคปหน้าจอแอป Allianz Ayudhya ในหน้าตั้งค่า (ส่วนไฟล์ PDF อ่านได้ฟรีโดยไม่ต้องใช้ Key)
