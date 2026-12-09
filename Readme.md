# Smart Heart Rate Monitor (RTOS Project)

ระบบตรวจวัดอัตราการเต้นของหัวใจแบบ Real-time
และแจ้งเตือนเมื่ออัตราการเต้นของหัวใจต่ำหรือสูงกว่าค่าที่กำหนด โดยใช้ ESP32 และ
FreeRTOS

## 1. หลักการ (Principle)

ระบบใช้เซนเซอร์ MAX30102 ตรวจจับการเปลี่ยนแปลงของปริมาณเลือดผ่านแสง จากนั้น ESP32
จะนำข้อมูลมาคำนวณเป็นค่า BPM (Beats Per Minute) และเปรียบเทียบกับช่วงค่าที่กำหนด
หากพบว่าอัตราการเต้นของหัวใจต่ำหรือสูงกว่าค่าที่กำหนด ระบบจะส่งสัญญาณแจ้งเตือนผ่าน
Buzzer และแสดงผลบนหน้าจอ OLED โดยใช้ FreeRTOS ในการจัดการการทำงานหลาย Tasks
พร้อมกัน

## 2. ขอบเขตของระบบ (Scope)

1.  ตรวจวัดอัตราการเต้นของหัวใจ (Heart Rate) แบบ Real-time
2.  แสดงค่า BPM และสถานะบนหน้าจอ OLED
3.  ตรวจสอบค่า BPM และแบ่งสถานะเป็น LOW, NORMAL และ HIGH
4.  แจ้งเตือนด้วยเสียงเมื่ออัตราการเต้นของหัวใจต่ำหรือสูงกว่าค่าที่กำหนด
5.  ส่งข้อมูลไปยัง Web Dashboard ผ่าน Wi-Fi และ MQTT
6.  ใช้ FreeRTOS แบ่งการทำงานเป็น Sensor, Processing, Alert, Display และ
    Communication Tasks

## 3. ภาพรวมการทำงานของระบบ (System Overview)

1.  MAX30102 ตรวจวัดอัตราการเต้นของหัวใจจากปลายนิ้ว
2.  Sensor Task อ่านข้อมูลจากเซนเซอร์
3.  Processing Task คำนวณค่า BPM และตรวจสอบช่วงอัตราการเต้นของหัวใจ
4.  ส่งข้อมูลระหว่าง Tasks ผ่าน FreeRTOS Queue
5.  Alert Task สั่งงาน Buzzer เมื่อพบค่าผิดปกติ
6.  Display Task แสดงค่า BPM และสถานะผ่าน OLED
7.  Communication Task ส่งข้อมูลผ่าน Wi-Fi และ MQTT ไปยัง Web Dashboard

## 4. อุปกรณ์ที่ใช้ (Components)

  อุปกรณ์                        หน้าที่
  ---------------------------- -------------------------------------------
  ESP32                        Microcontroller สำหรับประมวลผลและควบคุมระบบ
  MAX30102                     Sensor สำหรับตรวจวัดอัตราการเต้นของหัวใจ
  OLED SSD1306                 แสดงค่า BPM และสถานะ
  Buzzer                       ส่งเสียงแจ้งเตือน
  Vibration Motor (Optional)   สั่นเพื่อแจ้งเตือน
  Breadboard                   ใช้สำหรับประกอบวงจร
  Jumper Wires                 ใช้เชื่อมต่ออุปกรณ์

## 5. Software และ Communication

-   **Programming Language:** C++
-   **RTOS:** FreeRTOS
-   **Frontend:** OLED Display, Web Dashboard (HTML, CSS, JavaScript)
-   **Backend:** ESP32
-   **I2C:** เชื่อมต่อ Sensor และ OLED
-   **Queue:** ส่งข้อมูลระหว่าง Tasks
-   **Mutex:** ป้องกันการเข้าถึงทรัพยากรร่วมกัน
-   **Wi-Fi + MQTT:** ส่งข้อมูลไปยัง Dashboard

## 6. เกณฑ์การแจ้งเตือนเบื้องต้น (Alert Thresholds)

  สถานะ          ค่า BPM
  -------- ------------
  LOW          ต่ำกว่า 60
  NORMAL        60--100
  HIGH       มากกว่า 100

> หมายเหตุ: เกณฑ์ดังกล่าวเป็นค่าตัวอย่างสำหรับการทดสอบในผู้ใหญ่ขณะพัก
> ไม่ใช่เกณฑ์วินิจฉัยทางการแพทย์
