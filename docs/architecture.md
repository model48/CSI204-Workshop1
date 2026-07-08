# System Architecture

## Overview

KruyMo เป็นเว็บไซต์ต้นแบบ (Prototype) สำหรับระบบเช่าชุดครุยออนไลน์ พัฒนาด้วย HTML, CSS และ JavaScript โดยทำงานบน localhost และใช้ Mock Data สำหรับจำลองข้อมูลของระบบ ยังไม่มีการเชื่อมต่อฐานข้อมูลจริง ระบบถูกออกแบบให้แยกส่วนการทำงานระหว่างผู้ใช้งาน ส่วนติดต่อผู้ใช้ (Frontend) และข้อมูลจำลอง เพื่อให้ง่ายต่อการพัฒนาและสามารถต่อยอดเชื่อมต่อฐานข้อมูลจริงในอนาคต

---

# System Architecture Diagram

```mermaid
flowchart TB

    Customer([Customer])
    Admin([Administrator])

    Browser[Web Browser]

    subgraph Frontend
        HTML[HTML]
        CSS[CSS]
        JS[JavaScript]
    end

    Mock[(Mock Data)]

    Customer --> Browser
    Admin --> Browser

    Browser --> HTML
    Browser --> CSS
    Browser --> JS

    JS <--> Mock
```

---

# Component Description

| Component     | Description                                 |
| ------------- | ------------------------------------------- |
| Customer      | ผู้ใช้งานที่ค้นหาและจองชุดครุย              |
| Administrator | ผู้ดูแลระบบที่จัดการข้อมูลภายในระบบ         |
| Web Browser   | โปรแกรมเว็บเบราว์เซอร์ที่ใช้เข้าถึงเว็บไซต์ |
| HTML          | ใช้สร้างโครงสร้างของหน้าเว็บไซต์            |
| CSS           | ใช้ออกแบบและตกแต่งส่วนติดต่อผู้ใช้งาน       |
| JavaScript    | ควบคุมการทำงานและการโต้ตอบของระบบ           |
| Mock Data     | ข้อมูลจำลองที่ใช้ทดสอบการทำงานของระบบ       |

---

# System Architecture Description

ระบบ KruyMo แบ่งการทำงานออกเป็น 3 ส่วนหลัก ได้แก่ ผู้ใช้งาน (Customer และ Administrator) ส่วนติดต่อผู้ใช้ (Frontend) และข้อมูลจำลอง (Mock Data)

ผู้ใช้งานเข้าถึงระบบผ่าน Web Browser ซึ่งทำหน้าที่แสดงผลเว็บไซต์ที่พัฒนาด้วย HTML และ CSS ส่วน JavaScript ทำหน้าที่ควบคุมการทำงานของระบบและเรียกใช้ข้อมูลจาก Mock Data เพื่อแสดงข้อมูลชุดครุย รายการจอง และสถานะการเช่า

เนื่องจากโครงงานอยู่ในขั้น Prototype ระบบจึงยังไม่ได้เชื่อมต่อฐานข้อมูลจริง โดยใช้ Mock Data สำหรับการพัฒนาและทดสอบการทำงานบน localhost

---

# Advantages

- โครงสร้างระบบเรียบง่ายและเข้าใจได้ง่าย
- เหมาะสำหรับการพัฒนาเว็บไซต์ต้นแบบ (Prototype)
- ง่ายต่อการทดสอบและแก้ไขระบบบน localhost
- สามารถต่อยอดเชื่อมต่อฐานข้อมูลและ Backend ได้ในอนาคต
- แยกหน้าที่ของแต่ละองค์ประกอบอย่างชัดเจน ทำให้ง่ายต่อการพัฒนาระบบในระยะต่อไป
