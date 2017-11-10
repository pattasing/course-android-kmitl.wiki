# Basic Unit Testing with Android
* เป็นการทดสอบระดับ code code แต่บรรทัด เขียนถูกต้องรึเปล่า
* มีค่าเทสคลุม code บรรทัดใดบ้าง (ควรคลุมทุกบรรทัด)
* Q1 Automated ทดสอบอัตโนมัติ ทำงานซ้ำๆได้ตลอด ไม่มีคน (final project ควรมี) ทดสอบได้เลย ไม่ต้อง run app ขึ้นมา
* Q2 Automation & Manual พยายาม Auto แล้ว แต่บางอย่างก็ยังต้องใช้คน
* Q3 Manual เช่นทดสอบความสวยงาม ใช้ง่ายอะไรงี้
* Q4 Tools เช่นต้องทดสอบกับพวก network

## Mobile Testing (เป็นขี้ ขี้ปิรามิิด = ='')
1. UI Testing เรียนแล้ว (final project) เครื่องมือ Espresso/UI Automator (เป็นด้านของคนใช้งาน ด้าน flow success)
2. UI-less Testing คล้าย UI แต่ไม่เปิด UI ขึ้นมา เครื่องมือ Instrumentation test
3. Unit Testing เครื่องมือ JUnit + Mockito จำนวน Unit test ต้องมากกว่า UI test (check ทั้ง success และ ไม่ success logic)
* Android มีมาให้อยู่แล้ว ไม่ต้องติดตั้งเพิ่ม

Note เขียน code ใครก็เขียนได้ แต่เขียนให้ดี เขียนยาก
- Mockito จำลองการทำงานต่างๆได้
- JUnit ตอนนี้เราใช้ version 4

* Lab 10
- ถ้าเรา test ที่เดิมกับ Espresso จะต้องการ Immulator เดะไม่มีแล้วพัง
- ครั้งนี้ test อยู่ที่ folder app/src/test