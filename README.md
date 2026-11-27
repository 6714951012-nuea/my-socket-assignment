# รายงานแบบฝึกหัด Socket API & Docker (Assignment 1 & 2)

### ข้อมูลผู้จัดทำ
* ชื่อ-นามสกุล: นายสุดเขต วรรณโพธิ์
* รหัสนักศึกษา: 6714951012
* กลุ่ม/เซคชัน: 1

---

## 🛠️ แบบฝึกหัดที่ 1: ระบบ Chat ด้วย Docker (2 Clients & 1 Server)

### คำอธิบายการทำงาน
ระบบแชทนี้ประยุกต์ใช้ Socket API แบบ TCP ในการส่งข้อมูลระหว่าง Client 2 ตัว ผ่าน Server กลาง โดยรันอยู่ในรูปแบบของ Docker Multi-container และใช้ Docker Compose ในการจัดการ

#### รูปที่ 1 : ภาพหน้าจอการส่งข้อความระหว่าง Client
<img width="1919" height="1079" alt="Screenshot 2026-11-27 111822" src="https://github.com/user-attachments/assets/329bdd1f-698b-4c55-9f84-e476492d98f9" />

## 🌐 แบบฝึกหัดที่ 2: เว็บแอปพลิเคชัน Flask และ Socket Server
### คำอธิบายการทำงาน
แอปพลิเคชันหน้าเว็บพัฒนาด้วย Flask รับข้อความผ่านการกดส่งฟอร์ม (POST Method) จากนั้น Flask จะทำหน้าที่เป็น Client ส่งข้อความนั้นต่อไปยัง Socket Server เพื่อทำการสะท้อนข้อมูลกลับ (Echo) และแสดงผลบนหน้าเว็บ

#### รูปที่ 2 : ภาพหน้าจอทดสอบการทำงานผ่านเว็บเบราว์เซอร์
<img width="1919" height="1079" alt="Screenshot 2026-11-27 112212" src="https://github.com/user-attachments/assets/01aa4f1b-6c8b-4df2-8a42-93d5103b80e6" />
