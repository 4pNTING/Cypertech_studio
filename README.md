# Cypertech & Auto Video Studio Hub (GitHub Pages Ready)

ชุดเว็บแอปสร้างวิดีโอและคอนเทนต์อัตโนมัติ พร้อมหน้าหลัก **`index.html`** สำหรับกดสลับใช้งานระหว่างทั้ง 2 สตูดิโอในลิงก์เดียวโดยไม่รีเซ็ตงานที่ทำค้างไว้

## ไฟล์ในชุดนี้
1. **`index.html`** — **Studio Hub Switcher**
   - แถบสลับใช้งานทันทีระหว่าง **Cypertech Tech Studio v2** และ **Auto Studio // หลอนบอกเล่า v2** (งานในอีกสตูดิโอไม่หายขณะสลับ)
   - ปุ่ม **🔑 API Keys** สำหรับบันทึก Gemini API Key และ ElevenLabs API Key ไว้ใน `localStorage` เฉพาะเบราว์เซอร์เครื่องของคุณ แล้วซิงก์อัตโนมัติให้ทั้ง 2 สตูดิโอ
   - ปุ่ม **↗ เปิดแยกแท็บ** กรณีต้องการเปิดสตูดิโอแบบเต็มจอ
2. **`cypertech_tech_studio.html`** — **Cypertech Tech Studio v2** (อัปเดตตัวแก้บั๊ก Gemini API + กรองโมเดล TTS ออกแล้ว)
3. **`auto_video_studio.html`** — **Auto Studio // หลอนบอกเล่า v2** (อัปเดตตัวแก้บั๊ก Gemini API + ซิงก์คีย์แล้ว)

## วิธีเอาขึ้น GitHub Pages เพื่อรันออนไลน์
1. สร้าง Repository ใหม่บน GitHub (ตั้งเป็น **Public** หากใช้ GitHub Pages ฟรี หรือใช้ **Private + Vercel/Cloudflare Pages**)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (`index.html`, `cypertech_tech_studio.html`, `auto_video_studio.html`, `README.md`) ขึ้นไปยัง Branch `main`
3. ไปที่ **Settings → Pages → Build and deployment** เลือก **Deploy from a branch** → Branch: `main` / `/ (root)` → กด **Save**
4. รอ 1–2 นาที แล้วเปิดลิงก์ `https://<username>.github.io/<repo-name>/` ใช้งานได้ทันที (รองรับ HTTPS อัดเสียงผ่านไมโครโฟนได้ในตัว)

## การรันทดสอบในเครื่อง (Windows / macOS)
- เปิดไฟล์ `index.html` ด้วย Google Chrome โดยตรง หรือรันผ่าน Local Server:
  ```bash
  npx serve -l 8080
  ```
  แล้วเข้า `http://localhost:8080`
