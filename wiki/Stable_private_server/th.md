# เชื่อมต่อ osu!(stable) กับเซิร์ฟเวอร์ส่วนตัว

คุณเล่น osu!(stable) บน somtum.fun ได้ด้วย **Somtum Client** ซึ่งเป็น osu!(stable) บิลด์แยกของเรา คะแนนจาก stable อยู่บนลีดเดอร์บอร์ดเดียวกับ lazer ([TumThai](/wiki/Lazer_private_server)) และ[ไคลเอนต์รุ่นเก่าปี 2008–2015](/wiki/Old_clients)

## Somtum Launcher และ Somtum Client {id=launcher}

ดาวน์โหลด **Somtum Launcher** จาก[หน้าดาวน์โหลด](/home/download) (Windows และ Linux) เปิดแท็บ **Stable** แล้วกดติดตั้ง **Somtum Client** (`Stable` หรือ `Cutting Edge`) ตัวเกมมีระบบกันโกงในตัว ใช้เพลงและสกินจากโฟลเดอร์ osu! เดิมของคุณได้โดยไม่แก้ไฟล์ต้นฉบับ และรันบน Linux ผ่าน `osu-winello` หรือ Somtum's Wine ได้ด้วย

ไม่อยากใช้ launcher บน Windows? ดาวน์โหลดไฟล์ติดตั้ง `.exe` ของ **Somtum Client** โดยตรงจาก[หน้าดาวน์โหลด](/home/download) ได้เหมือนกัน ดูรายละเอียดทั้งหมดได้ที่หน้า [Somtum Client](/wiki/Stable_client)

## Somtum Patcher หายไปไหน? {id=patcher}

**เราเลิกใช้ Somtum Patcher แล้ว** การฉีดโค้ดเข้าไปใน `osu!.exe` ขณะรันทำให้เกมค้างหรือเด้งตอนเปิดบนคอมหลายเครื่อง เราจึงเปลี่ยนมาใช้ [Somtum Client](/wiki/Stable_client) แทน ถ้าคุณยังมีทางลัดของ Somtum Patcher ตัวเก่าอยู่ ให้เปลี่ยนมาใช้ Somtum Launcher หรือตัวติดตั้ง Somtum Client แทน

## สมัครบัญชี {id=account}

สมัครบัญชี**ในตัวเกม** ไม่ใช่บนเว็บไซต์: เปิด Somtum Client สมัครที่หน้าล็อกอิน จากนั้นล็อกอินเว็บไซต์นี้ด้วยชื่อและรหัสผ่านเดียวกัน ถ้าสมัครไม่ผ่าน ดูวิธีแก้ที่[สมัครบัญชีไม่ได้?](/wiki/Help_centre#registration)

## เว็บไซต์แบบคลาสสิก และแท็ก `[TEAM]` บนลีดเดอร์บอร์ด {id=classic-and-teams}

- **เว็บไซต์แบบคลาสสิก (`old.somtum.fun`):** **[old.somtum.fun](https://old.somtum.fun)** เป็นหน้าเว็บสไตล์ osu! ยุคคลาสสิกที่ทำมาสำหรับ `osu!(stable)` และไคลเอนต์รุ่นเก่า (ไคลเอนต์ปี 2008–2015 จะเปิด `old.somtum.fun` เป็นค่าเริ่มต้น ส่วน `TumThai` และฟีเจอร์เฉพาะ lazer เช่น รูลเซ็ตเสริม จะใช้เว็บหลัก `osu.somtum.fun`)
- **แท็ก `[TEAM]` หน้าชื่อบนลีดเดอร์บอร์ดในเกม:** อยากให้ขึ้น `[TEAM] username` บนลีดเดอร์บอร์ดในเกมของ `osu!(stable)` และไคลเอนต์รุ่นเก่า? เปิดตัวเลือก **show team tags before names on in-game leaderboards (osu!stable)** ได้ใน[หน้าตั้งค่าบัญชี](/home/account/edit)บนเว็บไซต์

## แล้ว `-devserver` ล่ะ? {id=devserver}

การเปิด osu! ปกติด้วย `-devserver somtum.fun` ยังเชื่อมต่อเข้ามาแชท เข้ามัลติเพลเยอร์ หรือใช้สมัครบัญชีใหม่ได้ แต่**คะแนนจะไม่ถูกส่ง** เพราะมีเฉพาะ Somtum Client, TumThai, TumThai!Next และไคลเอนต์รุ่นเก่าของเราเท่านั้นที่ส่งคะแนนได้ ดู[เชื่อมต่ออย่างไร?](/wiki/FAQ#how-do-i-connect)

## กลับไปเล่น osu! เซิร์ฟเวอร์หลัก {id=going-back}

Somtum Client ติดตั้งแยกอยู่ในโฟลเดอร์ของตัวเองและไม่แตะต้อง osu! ปกติของคุณ อยากกลับไปเล่นบน osu.ppy.sh เมื่อไหร่ก็เปิด osu! ตัวเดิมตามปกติได้เลย

## เพิ่มเติม {id=more}

- [Somtum Client](/wiki/Stable_client)
- [เครื่องมือเสริม (tosu, gosumemory, danser)](/wiki/Tools)
- [Relax และ Autopilot](/wiki/Relax_and_Autopilot)
- [ปัญหาที่พบบ่อย](/wiki/Help_centre/Common_problems)
- [FAQ](/wiki/FAQ)

somtum.fun เป็นเซิร์ฟเวอร์ที่แฟน ๆ ดูแลกันเอง ไม่มีส่วนเกี่ยวข้องกับ ppy Pty Ltd
