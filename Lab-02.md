# การจัดการ Layout สร้างปุ่มกดแสดงข้อความ และ Shortcut Android Studio
## การจัดการ Layout
        1.LinearLayout
            Linear Layout คือ View Group ตัวหนึ่ง เปรียบเสมือนตัว Container 
            (เอาไว้รวม View หรือ Widget ต่างๆเข้าด้วยกัน) 
            โดย Linear Layout เป็น Layout ที่เอาไว้จัดเรียง View ภายใน 
            ซึ่งสามารถเรียงกันไปเรื่อยๆ เป็นเส้นตรง 
            จากบนลงล่าง (Vertical) หรือ จากซ้ายไปขวา (Horizontal) เท่านั้น
            **** คำสั่ง ****
            - android:orientation : กำหนดว่า linear layout นั้นจะให้แบ่งเป็นแนวตั้งหรือแนวนอน
                                    กำหนด "vertical" แบ่งในแนวตั้ง และ
	                                "horizontal" แบ่งในแนวนอน
            - android:weightSum : กำหนดน้ำหนักของการแบ่งทั้งหมดใน layout นั้นๆ
            - android:gravity : กำหนดตำแหน่งของเนื้อหาภายใน object นั้นๆ
            - android:layout_gravity : กำหนดตำแหน่งของ object นั้นๆ
            - android:layout_weight : กำหนดค่าน้ำหนักของแต่ละ object มีค่าพื้นฐานเป็น 1 ส่วน
        
        2.RelativeLayout
            RelativeLayout คือ View Group ตัวหนึ่งที่เอาไว้สำหรับแสดง Child View 
            โดยที่การจัดเรียงกันจะมีความสัมพันธ์หรือเกี่ยวข้องกัน
            **** คำสั่ง ****
            - android:layout_alignParentTop : จัดให้อยู่ด้านบนของขอบ
            - android:layout_alignParentBottom : จัดให้อยู่ด้านล่างของขอบ
            - android:layout_alignParentLeft : จัดให้อยู่ด้านซ้ายของขอบ
            - android:layout_alignParentRight : จัดให้อยู่ด้านขวาของขอบ
            - android:layout_centerHorizontal : จัดให้อยู่ตรงกลางในแนวนอน
            - android:layout_centerInParent : จัดให้อยู่ตรงกลางของทั้งหมด
            - android:layout_centerVertical : จัดให้อยู่ตรงกลางในแนวตั้ง
            - android:layout_below : จัดให้อยู่ด้านล่างของ parent ที่กำหนด
            - android:layout_above : จัดให้อยู่ด้านบนของ parent ที่กำหนด
            - android:layout_toRightOf : จัดให้อยู่ด้านขวาของ parent ที่กำหนด
            - android:layout_toLeftOf : จัดให้อยู่ด้านซ้ายของ parent ที่กำหนด
            - android:layout_marginTop : กำหนดให้ห่างจาก parent ด้านบน
            - android:layout_marginLeft : กำหนดให้ห่างจาก parent ด้านซ้าย
            - android:layout_marginBottom : กำหนดให้ห่างจาก parent ด้านล่าง
        
        3.Constraint Layout 
               View ที่อยู่ใน Constrain Layout จะคล้ายๆกับ Relative Layout 
               ที่จะต้องไปอ้างอิง (Reference) กับตำแหน่งของ View ตัวอื่นๆ  
               หรือ Constrain Layout ที่เป็น Parent ของ View มันเอง 
               ซึ่งจะมี Top, Bottom, Left และ Right งานด้วยการลากเส้นไปชนขอบ
               หรือจุดด้านใดด้านหนึ่งของ parent ที่จะไปอ้างอิง
## Shortcut Android Studio
    Project quick fix (show intention actions and quick fixes) : Alt + Enter
    Basic code completion	                                   : Control + Space
    Show parameters for selected method	                   : Control + P
    Rename Variable                                            : Shift + F6
    Smart code completion 	                                   : Control + Shift + Space
    (filters the list of methods and variables by expected type)
    Reformat code	                                           : Control + Alt + L
    Generate code                                              : Alt + Insert
    (getters, setters, constructors, hashCode/equals, toString, new file, new class)	
 