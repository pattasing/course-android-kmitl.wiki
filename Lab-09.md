# Android storage
## Preference
อยากเก็บข้อมูลมากกว่าข้อมูลพื้นฐานก็ควรจะเอา DB มาใช้ (SQLite)
สร้าง class ขึ้นมา แล้วก็ extend SQLiteOpenHelper (เปลี่ยนจาก Database System มาเป็น file แทน)
* Querying เป็นแบบ cursor ก็ดูว่าที่เราอยากได้ อยู่ใน  column ไหน
* พี่แนะนำให้ไปเปิดดู SQLite Cheat sheet
* ORMLite เล่าให้ฟังเฉยๆ การที่เราเขียน Sql ลงไปเลยทำให้ code อ่านยาก เลยมีคนคิดเจ้านี้ขึ้นมา แทน lib นี้จะจัดการ sql แทนให้ realm ก็เหมือนกัน Room ก็แบบเดียวกัน แต่เป็นของ google ปล่อยออกมา มีแพทเทิร์นมาให้
## Room
* Room Database มันจะจัดการ sql ให้
* Data Access Object ที่ๆเก็บว่า เราจะทำไรกับ data หรือ entity บ้าง เช่น insert, select
* Entities ก็ data แหละ