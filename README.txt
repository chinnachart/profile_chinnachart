Chinnachart Ongartitthichai — personal site
===========================================

หน้าเดียวจบ deploy ได้เลย ไม่ต้อง build ไม่ต้อง npm install

  index.html         ทั้งเว็บอยู่ในไฟล์นี้
  styles.css         สไตล์
  portrait.webp      รูปพอร์เทรต (ตัดพื้นหลังแล้ว)
  hiclass-intro.mp4  วิดีโอแนะนำ 5 สาขา (H.264 · 4 MB · 33 วิ)
  video-poster.jpg   ภาพปกวิดีโอ

ตัวอักษรหัวเรื่องใช้ Source Serif 4 · เนื้อความใช้ IBM Plex Sans
ภาษาเริ่มต้นคือ English · สลับเป็น ไทย / 中文 ที่ปุ่มมุมซ้ายบน
(บนมือถือปุ่มจะลอยอยู่มุมขวาล่าง)

วิธี deploy (ประมาณ 1 นาที)
--------------------------
1. เข้า https://vercel.com/new
2. ลากโฟลเดอร์นี้ทั้งโฟลเดอร์ไปวางในช่อง drag and drop
3. ตั้งชื่อโปรเจกต์ chinnachart แล้วกด Deploy
   -> https://chinnachart.vercel.app
   (ถ้าชื่อถูกใช้แล้ว ลอง chinnacharto หรือ titlechinnachart)

ถ้าจะใช้โดเมนของตัวเอง
----------------------
Vercel > Settings > Domains > ใส่ chinnachart.rubtamweb.com
Vercel จะให้ค่า CNAME เฉพาะโปรเจกต์คุณมา (DNS ของ rubtamweb.com อยู่บน Vercel แล้ว)

การแก้ข้อความ
-------------
ไม่มี app.jsx ไม่มี React — ข้อความอยู่ใน index.html ตรงๆ
แต่ละประโยคมี 3 บรรทัด แยกตามภาษา:

  <span class="l en">English text</span>
  <span class="l th">ข้อความไทย</span>
  <span class="l zh">中文</span>

แก้บรรทัดไหนก็แก้เฉพาะภาษานั้น แล้วลากโฟลเดอร์ไป deploy ทับได้เลย

วิดีโอ
------
ต้นฉบับเป็น .mov / HEVC 40 MB ซึ่ง Chrome เล่นไม่ได้
แปลงเป็น H.264 720x1280 แล้ว เหลือ 4 MB เล่นได้ทุกเบราว์เซอร์
ถ้าจะเปลี่ยนวิดีโอ ให้แทนที่ hiclass-intro.mp4 กับ video-poster.jpg ในชื่อเดิม
