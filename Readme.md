# EMG-Based Slide Controller (RTOS Project)

ระบบควบคุมการเปลี่ยนสไลด์ด้วยสัญญาณกล้ามเนื้อแบบ Real-time โดยใช้ ESP32 และ FreeRTOS

## 1. หลักการ (Principle)

ระบบใช้ EMG Sensor ตรวจจับสัญญาณไฟฟ้าที่เกิดจากการทำงานของกล้ามเนื้อบริเวณมือและนิ้ว จากนั้น ESP32 จะนำสัญญาณมาประมวลผลและจำแนกรูปแบบการเคลื่อนไหว เพื่อควบคุมการเปลี่ยนสไลด์ เช่น การขยับนิ้วชี้เพื่อย้อนกลับสไลด์ และการขยับนิ้วกลางเพื่อไปยังสไลด์ถัดไป โดยใช้ FreeRTOS ในการจัดการการทำงานหลาย Tasks พร้อมกัน

## 2. ขอบเขตของระบบ (Scope)

1. ตรวจจับสัญญาณกล้ามเนื้อแบบ Real-time
2. ประมวลผลและจำแนกรูปแบบการขยับนิ้ว
3. รองรับคำสั่ง Previous Slide และ Next Slide
4. แสดงค่าสัญญาณและสถานะบนหน้าจอ OLED
5. ส่งคำสั่งไปยังคอมพิวเตอร์เพื่อควบคุมการเปลี่ยนสไลด์
6. ใช้ FreeRTOS แบ่งการทำงานเป็น Sensor, Processing, Control, Display และ Communication Tasks

## 3. ภาพรวมการทำงานของระบบ (System Overview)

1. EMG Sensor ตรวจจับสัญญาณไฟฟ้าจากกล้ามเนื้อ
2. Sensor Task อ่านค่าสัญญาณผ่าน ADC
3. Processing Task กรองสัญญาณและจำแนกรูปแบบการขยับนิ้ว
4. ส่งข้อมูลระหว่าง Tasks ผ่าน FreeRTOS Queue
5. Control Task ส่งคำสั่งเปลี่ยนสไลด์ไปยังคอมพิวเตอร์
6. Display Task แสดงค่าสัญญาณและสถานะผ่าน OLED
7. Communication Task ส่งข้อมูลไปยังคอมพิวเตอร์ผ่าน Bluetooth / Wi-Fi

## 4. อุปกรณ์ที่ใช้ (Components)

| อุปกรณ์ | หน้าที่ |
|---|---|
| ESP32 | Microcontroller สำหรับประมวลผลและควบคุมระบบ |
| EMG Sensor (MyoWare 2.0) | ตรวจจับสัญญาณไฟฟ้าจากกล้ามเนื้อ |
| Electrode Pads | รับสัญญาณจากกล้ามเนื้อผ่านผิวหนัง |
| OLED SSD1306 | แสดงค่าสัญญาณและสถานะ |
| Breadboard | ใช้ประกอบวงจร |
| Jumper Wires | ใช้เชื่อมต่ออุปกรณ์ |
| USB Cable | จ่ายไฟและอัปโหลดโปรแกรม |

## 5. Software และ Communication

- **Programming Language:** C++
- **RTOS:** FreeRTOS
- **Frontend:** OLED Display
- **Backend:** ESP32
- **ADC:** อ่านสัญญาณจาก EMG Sensor
- **I2C:** เชื่อมต่อ OLED กับ ESP32
- **Queue:** ส่งข้อมูลระหว่าง Sensor, Processing และ Control Tasks
- **Mutex:** ป้องกันการเข้าถึง I2C Bus พร้อมกัน
- **Task Notification:** แจ้งเตือน Tasks เมื่อมีข้อมูลใหม่
- **Bluetooth / Wi-Fi:** ส่งคำสั่งไปยังคอมพิวเตอร์เพื่อควบคุมสไลด์

## 6. รูปแบบการควบคุม (Control Commands)

| การเคลื่อนไหว | คำสั่ง | ผลลัพธ์ |
|---|---|---|
| ขยับนิ้วชี้ | Previous Slide | ย้อนกลับสไลด์ก่อนหน้า |
| ขยับนิ้วกลาง | Next Slide | เปลี่ยนไปสไลด์ถัดไป |
| ไม่พบสัญญาณ | Waiting | รอคำสั่งใหม่ |
