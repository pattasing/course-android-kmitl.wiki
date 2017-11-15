# Introduction to Testing for Android app (User Interface Testing)
## ESPRESSO ANDROID TEST
อันนี้เป็น android test lib ทำงานคู่กับ android unit test
ใช้ test จำลองการใช้งานผ่านทาง UI ของ Application เช่น กดปุ่มนี้แล้วจะมีข้อความอะไรขึ้นมา เวลาเขียนเทสคือเขียนให้กดปุ่มที่ต้องการ แล้วได้ข้อความตรงกันกับที่คาดหวังไว้
###  ESPRESSO
run ได้ทั้งเครื่องจำลอง เครื่องจริง มีความน่าเชื่อถือระดับนึงเลยนะ มันเหมือน tester ทำเลย
* end-to-end tests คือตั้งแต่ต้นจนจบ
* Integration, UI test
* unit test
* เดี๋ยวนี้ไม่ต้อง set up ละมันมีมาให้
* แต่ต้อง set INSTRUMENT RUNNER นะ
* ใช้กับอะไรก็ได้ที่เรามองเห็น เช่น ที่วิวนี้เจอคำว่า Hello world และแสดงบนหน้าจอจริงๆ