# Retrofit + OKHttp
- แอปเราเวลาเราเรียก facebook ไรงี้ก็ต้องต่อ internet
- มี lib ช่วยเยอะแยะ เช่น HttpsURLConnection (Official),Volley,Retrofit + OKHttp,Fast Android Networking
- พี่ทำตารางเปรียบเทียบมาให้ดู ในชีท แต่ละตัวความสามารถคล้ายๆกัน 
- แต่ทำไมแนะนำให้ใช้ Retrofit + OKHttp เพราะความสามารถพื้นฐานมากกว่าตัวอื่นๆ เพิ่ม  Run in Background Thread
- ฺbackground process คือ บางทีเปิดทิ้งไว้แล้วมีแจ้งเตือนไรงี้ android มันมีมาให้ มีการส่งคำสั่งต่างๆ แบบ run ทิ้งไว้ทำงานต่อ แม้เราไม่ได้เปิดมันทิิ้งไว้
ข้อเสียคือเปลืองแบต ตัวอย่างง่ายๆ เช่นต่อเน็ตกับไม่ต่อเน็ต ถ้าไม่ต่อเน็ตแบตจะอยู่นานมากกว่าต่อเน็ต เพราะมี backgroud process แต่ android o เปลี่ยนแล้ว
- ใน android ไม่อณุญาติให้ต่อเน็ตในหน้า main เลยต้องมีอีก tread ปะวะ?
- แอปเวลาเชื่อมต่อจะได้ Json กับ xml แนะนำให้ใช้ Json เพราะอ่านง่ายกว่า เก็บข้อมูลแบบ key-value
## WORKSHOP