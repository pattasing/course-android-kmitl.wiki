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
- เปิดแอปขึ้นมาต้องไปต่อ api หลังบ้าน
- เข้า androidManifest เพิ่ม <uses-permission android:name="android.permission.INTERNET"/>
- เข้า build.gradle (Module:app) เพิ่ม code ใน dependencies

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2', {
        exclude group: 'com.android.support', module: 'support-annotations'
    })
    compile 'com.android.support:appcompat-v7:26.+'
    compile 'com.android.support.constraint:constraint-layout:1.0.2'
    compile 'com.squareup.retrofit2:retrofit:2.3.0'
    compile 'com.google.code.gson:gson:2.8.1'
    compile 'com.squareup.retrofit2:converter-scalars:2.3.0'
    compile 'com.squareup.retrofit2:converter-gson:2.3.0'
    testCompile 'junit:junit:4.12'
}

- สร้าง packet api
- สร้าง interface LazyInstagramApi เป็นตัวเอาไว้กำหนดว่าเราจะไปเชื่อมต่อ Api อย่างไร
- retrofit จะมี mapping 
- String BASE_URL = "https://us-central1-retrofit-course.cloudfunctions.net"; ใส่ชื่อ host ชื่อ domain IP
- all<String> getProfile(@Query("user") String userName); userName คือเราใส่เข้าไป user คือเอาไปหา
- จะตอบกลับเมื่อมันเสร็จ
- รวมๆนี่คือการ map
- เรียกใช้ สร้าง Method นึง ใน mainActivity
- รูปเข้า build.gradle ของ Project
- glide ใช้โหลดรูป
- สร้างช้างล่างที่เป็น Grid View ใช้ RecyelerView แนะนำให้ฝึกใช้บ่อยๆ (เป็น list เหมือนกัน) จารย์บอก list View ยากไป
## RecyelerView
- ประกอบด้วยสามส่วน
1. ตัวแสดงผล
2. ข้อมูลที่จะเอามาแสดงทั้งหมด จะจัดการที่ตรงนี้ Adapter คลุม Item ทั้งหมด
3. แต่ละรูป แต่ละ item เราจะให้มันอยู่ใน ItemView
- sync now ไม่ได้คือ build ไม่ได้ ก็ไม่ผ่านเลย เขียนโค้ดไปก็รันไม่ผ่าน
- public int getItemCount() {
        return data.length;
    } บอกจำนวนว่ามีเท่าไหร่

- การบ้านดึงรูปจริงจาก API
- มันดูง่ายเกินไป ขอกลุ่มนึงช่วยสลับเป็น จาก Grid มาเป็น list จาก list กลับ มาเป็น Grid
- ตอนที่เป็น list แสดง พวก comment มีเท่าไหร่ like เท่าไหร่ ด้วย
- เปลี่ยน user ได้ คิดเอง

*** retrofit2
*** recyelerView
*** Glide
*** Okhttp

- หาขนาดหน้าจอ จาก lab dot เอามาหาลองๆดู