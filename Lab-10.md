# Basic Unit Testing with Android
* เป็นการทดสอบระดับ code code แต่บรรทัด เขียนถูกต้องรึเปล่า
* มีค่าเทสคลุม code บรรทัดใดบ้าง (ควรคลุมทุกบรรทัด)

![](http://69.164.212.71/wp-content/uploads/2015/03/Agile-Testing-Quadrants.png)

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
- config เพิ่ม ที่ gradle ด้วย
- code coverage คือ มี test มาครอบคลุมมันเยอะหรือน้อย กี่ % เครื่องที่ใช้เลยคือ Jacoco
-  debug {
            testCoverageEnabled true //บอกว่าให้เปิด การบันทึกผลของ Coverage (เก็บผลอ่ะแหละ ตอนแรกมันปิด)
        } บรรทัด 16 ใน Gradle 
- jacoco {
    toolVersion = "0.7.4+" //บอกว่าใช้ version ไหน ถ้าไม่บอกมันจะให้ใช้ ล่าสุด อาจจะทำให้พังได้
}
- android studio มี bug มันไม่เก็บผลให้อ่ะ ตั้งแต่บรรทัดที่ 42 ลง เป็นการ custom gradle ละ เขียน fullCoverageReport สั่งอันนี้จะสร้าง coverage report ให้ ตรง fileFilter คือไม่เอาไฟล์ใน [] นั้นๆ

- Monkey testing adb