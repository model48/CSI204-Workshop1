# System Architecture

## Overview

KruyMo เป็นเว็บไซต์ต้นแบบ (Prototype) สำหรับระบบเช่าชุดครุยออนไลน์ พัฒนาด้วย HTML, CSS และ JavaScript โดยทำงานบน localhost และใช้ Mock Data สำหรับจำลองข้อมูลของระบบ ยังไม่มีการเชื่อมต่อฐานข้อมูลจริง

---

# System Architecture Diagram

```mermaid
flowchart LR

    A[Customer]
    B[Administrator]

    A --> C[Web Browser]
    B --> C

    C --> D[HTML]
    C --> E[CSS]
    C --> F[JavaScript]

    F --> G[Mock Data]

    G --> H[Search Graduation Gown]
    G --> I[Booking Information]
    G --> J[Rental Status]
    G --> K[Member Information]
```

---

# Component Description

| Component              | Description                    |
| ---------------------- | ------------------------------ |
| Customer               | ผู้ใช้งานที่ค้นหาและจองชุดครุย |
| Administrator          | ผู้ดูแลระบบ                    |
| Web Browser            | เว็บเบราว์เซอร์ที่ใช้เปิดระบบ  |
| HTML                   | โครงสร้างของเว็บไซต์           |
| CSS                    | การออกแบบและตกแต่งหน้าเว็บไซต์ |
| JavaScript             | จัดการการทำงานของระบบ          |
| Mock Data              | ข้อมูลจำลองสำหรับการทดสอบ      |
| Search Graduation Gown | ข้อมูลชุดครุย                  |
| Booking Information    | ข้อมูลการจอง                   |
| Rental Status          | สถานะการเช่า                   |
| Member Information     | ข้อมูลสมาชิก                   |

---

# System Architecture Description

การทำงานของระบบเริ่มจากผู้ใช้งานหรือผู้ดูแลระบบเข้าสู่เว็บไซต์ผ่าน Web Browser จากนั้นเว็บไซต์จะโหลดโครงสร้างด้วย HTML ตกแต่งด้วย CSS และใช้ JavaScript ในการควบคุมการทำงานของระบบ

JavaScript จะดึงข้อมูลจาก Mock Data ซึ่งเป็นข้อมูลจำลองภายในโปรเจกต์ เพื่อแสดงข้อมูลชุดครุย รายการจอง สถานะการเช่า และข้อมูลสมาชิก โดยในเวอร์ชันปัจจุบันยังไม่มีการเชื่อมต่อฐานข้อมูลจริง

---

# Advantages

- โครงสร้างระบบเรียบง่าย
- เหมาะสำหรับการพัฒนา Prototype
- สามารถต่อยอดเชื่อมต่อ Database ได้ในอนาคต
- ง่ายต่อการพัฒนาและทดสอบบน localhost
