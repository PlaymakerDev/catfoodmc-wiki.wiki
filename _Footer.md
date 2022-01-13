คำสั่ง register & login (AuthMe) (มีการแก้ไข)
/register [รหัสผ่าน] [รหัสผ่าน] -> สมัครไอดี
/login [รหัสผ่าน] -> ล็อคอินเข้าเซิฟเวอร์
คำสั่งร้านค้า (EconomyShopGUI)
/shop -> เปิดร้านค้า
/sellall -> ขายของหมดตัว
/sellall <item> -> ขายของแบบเจาะจง ใส่ชื่ิไอเท็มที่ต้องการขายใน <item>
/sellall hand -> ขายไอเท็มที่ถืออยู่
คำสั่งโพรเท็ค (ProtectionStones)
/ps get [block] หรือ /ps get -> ซื้อโพรเท็ค
/ps info members|owners|flags -> ดูข้อมูลโพรเท็ค
/ps add|remove [playername] -> เพิ่ม/ลบ ผู้เล่นจากโพรเท็ค
/ps addowner|removeowner [playername] -> เพิ่ม/ลบ เจ้าของโพรเท็ค
/ps flag [flag] [value|null|default] -> ไม่แน่ใจ ถ้าใครเคยลองแล้วฝากบอกข้อมูลจะดีมาก (ฮา)
/ps rent [lease|rent|stopleasing|stoprenting] -> ตั้งค่าเช่าพื้นที่
/ps tax -> เก็บภาษีในพื้นที่
/ps buy -> ซื้อพื้นที่ (อารมณ์เหมือนซื้อที่ดิน)
/ps sell [price|stop] -> ขายพื้นที่ (ขายที่ดิน)
/ps hide -> ซ่อนบล็อกโพรเท็ค
/ps unhide -> แสดงบล็อกโพรเท็ค
/ps setparent [region|none]
/ps name [name|none] -> ตั้งชื่อพิ้นที่ของเรา
/ps home [name/id (optional)] -> วาร์ปกลับโพรเท็ค
/ps sethome -> sethome ในพื้นที่
/ps tp [id/player] [num (optional)] -> วาร์ปผู้เล่นในพื้นที่
/ps toggle|on|off -> เปิด/ปิด โพรเท็ค
/ps view
/ps unclaim
/ps priority [number|null]
/ps region [list|remove|disown] [player]
/ps list [playername (optional)]
/ps count [playername (optional)]
/ps merge
คำสั่งสัตว์เลี้ยง (MyPet)
/petinfo -> ข้อมูลสัตว์เลี้ยง
/petname -> ตั้งชื่อสัตว์เลี้ยง
/petrelease -> ปล่อยสัตว์เลี้ยง
/petcall -> เรียกสัตว์เลี้ยง
/petsendaway
/petrespawn -> ให้สตว์เลี้ยง respawn ใหม่
/petswitch -> สลับสัตว์เลี้ยง
/petstore -> เปิดคลังสัตว์เลี้ยง
/pettrade -> แลกเลปี่ยนสัตว์เลี้ยง
/petshop -> เปิดร้านค้า MyPet
/petskill -> แสดงสกิลสัตว์เลี้ยง
/petstop -> ให้สัตว์เลี้ยงหยุดโจมตีเป้าหมาย
/petchooseskilltree
/petcapturehelper
/petoptions
คำสั่งสัตว์เลี้ยง (MyPet - Skill Commands)
/petinventory
/petpickup
/petbehavior
/petbeacon
คำสั่งทั่วไป
/tpa [ชื่อผู้เล่น] -> ส่งคำขอ tp ผู้เล่น
/sethome -> เซ็ตบ้าน/ที่อยู่
/home -> วาร์ปไปที่ home ที่เซ็ตไว้
/delhome -> ลบบ้านที่เซ็ตไว้