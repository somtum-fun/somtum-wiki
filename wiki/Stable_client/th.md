# Somtum Client (osu!(stable))

**Somtum Client** คือ osu!(stable) บิลด์เฉพาะสำหรับ somtum.fun ที่มีระบบกันโกงฝังอยู่ในตัวเกมพร้อมเล่นได้ทันที คะแนนของคุณอยู่บนลีดเดอร์บอร์ดเดียวกับ lazer ([TumThai](/wiki/Lazer_private_server)) และ[ไคลเอนต์รุ่นเก่าปี 2008–2015](/wiki/Old_clients)

> **เลิกใช้ Somtum Patcher แล้ว** เมื่อก่อนการเล่น osu!(stable) ที่นี่ต้องเปิด osu! ปกติผ่านตัวฉีดโค้ด (injector) ซึ่งมักทำให้เกมค้างหรือเด้งตอนเปิดบนคอมหลายเครื่อง ตอนนี้ Somtum Client มาแทนที่ทั้งหมดแล้ว แค่กด **Play** ก็เข้าเกมได้เลย และเพราะสร้างมาสำหรับ somtum.fun โดยเฉพาะ จึงไม่แตะต้องโฟลเดอร์ osu! ทางการของคุณ และนำไปเชื่อมต่อกับ osu.ppy.sh หรือเซิร์ฟเวอร์อื่นไม่ได้

ตัวเกมรันบน Windows (ต้องมี **.NET Framework 4.7.2 ขึ้นไป** ซึ่งมีมาให้แล้วใน Windows 10 และ 11) และรันบน Linux ผ่าน Wine

## วิธีติดตั้ง {id=install}

ติดตั้งได้สองวิธี ได้ตัวเกมเดียวกันทั้งคู่:

- **Somtum Launcher (แนะนำ ทั้งบน Windows และ Linux):** ดาวน์โหลดได้จาก[หน้าดาวน์โหลด](/home/download) เปิดแท็บ **Stable** เลือกสายอัปเดต แล้วกด **Install** ตัว launcher จะคอยอัปเดตเกมให้ และยังใช้ติดตั้ง [TumThai](/wiki/Lazer_private_server), [TumThai!Next](/wiki/TumThai_and_TumThai!Next) และ[ไคลเอนต์รุ่นเก่าปี 2008–2015](/wiki/Old_clients) ได้ในหน้าต่างเดียว
- **ตัวติดตั้งแยกสำหรับ Windows:** ดาวน์โหลด `somtum-stable-setup-stable40.exe` (Stable) หรือ `somtum-stable-setup-cuttingedge.exe` (Cutting Edge) จาก[หน้าดาวน์โหลด](/home/download) เปิดไฟล์แล้วเลือกตัวเลือกหนึ่งข้อ:
  - **Yes, use my osu!**: อ่านเพลง สกิน และการตั้งค่าจากโฟลเดอร์ osu! เดิมของคุณมาใช้ทันที โดยอ่านอย่างเดียว ไม่แก้ไขไฟล์ในโฟลเดอร์ osu! เดิม
  - **No, start fresh**: สำหรับเครื่องที่ยังไม่มี osu! ตัวติดตั้งจะดึงไฟล์เสียงและกราฟิกพื้นฐานมาลงในโฟลเดอร์ใหม่ให้

ตามค่าเริ่มต้น ตัวเกมจะติดตั้งไว้ที่ `%LOCALAPPDATA%\somtum\<stream>` บน Windows (หรือเลือกโฟลเดอร์อื่นตอนติดตั้งได้)

<!-- TODO(owner-image): Screenshot of Somtum Launcher's Stable tab showing Stable and Cutting Edge cards -->

## เลือก Stable หรือ Cutting Edge ดี? {id=streams}

Somtum Client มีสองสายอัปเดตเหมือน osu!(stable):

- **Stable:** ตามเวอร์ชันปกติของ osu! ถ้าไม่แน่ใจให้เลือกตัวนี้
- **Cutting Edge:** ได้อัปเดตการเปลี่ยนแปลงใหม่ ๆ ของ osu!(stable) ก่อน

ทั้งสองสายติดตั้งแยกโฟลเดอร์กัน จะลงไว้ทั้งคู่ก็ได้ ถ้าอยากสลับสาย ให้เลือกอีกสายใน Somtum Launcher (หรือรันตัวติดตั้งของอีกสาย) เพราะตัวเกมรับอัปเดตจาก somtum.fun จึงสลับสายจากในเมนู Options ของเกมโดยตรงไม่ได้

## บน Linux (Wine และ osu-winello) {id=linux}

บน Linux ให้ติดตั้ง **Somtum Launcher** จาก[หน้าดาวน์โหลด](/home/download) ตัว launcher รัน Somtum Client ผ่าน **osu-winello** (`osu-wine`) หรือ **Somtum's Wine** ได้ และโหลดค่าจาก `~/.local/share/osuconfig/configs/*.cfg` (ตัวแปรสภาพแวดล้อมและพารามิเตอร์เปิดเกมของ `osu-winello`) ให้อัตโนมัติ พร้อมปุ่มเปิดแก้ไขไฟล์ตั้งค่า winello ได้จากแท็บ **Settings** ใน launcher ทันที

## สมัครบัญชี {id=account}

บัญชีสมัคร**ในตัวเกม** ไม่ใช่บนหน้าเว็บ: เปิด Somtum Client กดสร้างบัญชีที่หน้าล็อกอิน แล้วใช้ชื่อและรหัสผ่านเดียวกันล็อกอินบนเว็บไซต์นี้

ถ้าสมัครไม่ผ่าน (เช่น ติดจำกัด 1 บัญชีต่อเครือข่ายใน 24 ชั่วโมง เปิด VPN อยู่ หรืออีเมลไม่ผ่าน) ดูวิธีแก้ได้ที่[สมัครบัญชีไม่ได้?](/wiki/Help_centre#registration)

## เว็บไซต์แบบคลาสสิก และแท็ก `[TEAM]` บนลีดเดอร์บอร์ด {id=classic-and-teams}

- **เว็บไซต์แบบคลาสสิก (`old.somtum.fun`):** ชอบหน้าตาเว็บ osu! สมัยก่อน? เข้าไปใช้ **[old.somtum.fun](https://old.somtum.fun)** ได้เลย (พัฒนาต่อยอดจากหน้าเว็บคลาสสิกของ [Titanic!](https://osu.titanic.sh/) ให้เชื่อมต่อกับบัญชี คะแนน และบีทแมพของ somtum.fun โดยตรง) ออกแบบมาสำหรับผู้เล่น `osu!(stable)` และไคลเอนต์รุ่นเก่าโดยเฉพาะ และไคลเอนต์ปี 2008–2015 จะเปิดลิงก์ไปยัง `old.somtum.fun` เป็นค่าเริ่มต้น ส่วนฟีเจอร์เฉพาะของ lazer เช่น รูลเซ็ตเสริม จะอยู่บนเว็บหลัก `osu.somtum.fun`

![หน้าแรกของเว็บไซต์คลาสสิก old.somtum.fun แสดงข่าว กราฟผู้เล่นออนไลน์ แชท #osu และบีทแมพยอดนิยม](img/old-web.jpg "old.somtum.fun — หน้าเว็บไซต์ osu! แบบคลาสสิก")

- **แท็ก `[TEAM]` หน้าชื่อบนลีดเดอร์บอร์ดในเกม:** ถ้าอยากให้แสดงแท็กทีมแบบ `[TEAM] username` เหมือนเซิร์ฟเวอร์ส่วนตัวคลาสสิกบนลีดเดอร์บอร์ดในเกมของ `osu!(stable)` และไคลเอนต์รุ่นเก่า ให้เปิดหัวข้อ **show team tags before names on in-game leaderboards (osu!stable)** ใน[หน้าตั้งค่าบัญชี](/home/account/edit)บนเว็บไซต์

![ตัวเลือกในหน้าตั้งค่าบัญชี: show team tags before names on in-game leaderboards (osu!stable)](img/team-tag-setting.png "ตัวเลือกเปิดแสดงแท็กทีมในหน้าตั้งค่าบัญชีบนเว็บ")

![ลีดเดอร์บอร์ดในเกม osu!(stable) แสดงชื่อ [DEV] blueskychan_ ในอันดับที่ 6](img/team-tag-leaderboard.jpg "ตัวอย่างแท็กทีมหน้าชื่อบนลีดเดอร์บอร์ดในเกม osu!(stable)")

## Overlay สตรีมและเครื่องมือดูรีเพลย์ {id=tools}

ใช้บิลด์ **[tosu](/wiki/Tools#tosu)**, **[gosumemory](/wiki/Tools#gosumemory)** และ **[danser](/wiki/Tools#danser)** ของเรา เพื่อให้โปรแกรมมองเห็น Somtum Client และคำนวณ pp ทั้งโหมดปกติ Relax และ Autopilot ได้ตรงกับเซิร์ฟเวอร์ ดูรายละเอียดที่หน้า[เครื่องมือเสริม (Tools)](/wiki/Tools)

## ถอนการติดตั้ง {id=uninstall}

- กดปุ่ม **Uninstall** ข้างสายอัปเดตนั้นใน **Somtum Launcher** หรือถอนการติดตั้ง **Somtum stable client** จาก **Windows Settings → Apps**

เพลง สกิน รีเพลย์ และคะแนนในเครื่องจะยังเก็บไว้เว้นแต่คุณจะติ๊กเลือกให้ลบด้วย และถ้าชี้ไปใช้เพลงจากโฟลเดอร์ osu! เดิม โฟลเดอร์นั้นจะไม่ถูกแตะต้องเลย

## ปัญหาที่พบบ่อย {id=problems}

- **Windows Defender หรือแอนตี้ไวรัสบล็อกหรือลบไฟล์เกม (`osu!.exe` หรือตัวติดตั้ง):** เปิด **Windows Security → Virus & threat protection → Protection history** กดกู้คืนไฟล์ (Restore) เพิ่มโฟลเดอร์ `%LOCALAPPDATA%\somtum` เป็นข้อยกเว้น แล้วเปิดเกมใหม่ (ระบบกันโกงสตรีมเข้าหน่วยความจำโดยตรงตอนล็อกอิน จึงไม่มีไฟล์ `pkms.dll` บนดิสก์) ดู[การแก้แอนตี้ไวรัสบล็อกไฟล์](/wiki/Help_centre/Common_problems#antivirus)
- **ขึ้นว่า "Part of this app has been blocked" (Smart App Control):** ดูวิธีแก้ที่ [Smart App Control](/wiki/Help_centre/Common_problems#smart-app-control)
- **ถามหา .NET Framework 4.7.2:** ติดตั้ง .NET Framework 4.8 จาก Microsoft (มีลิงก์ใน launcher) แล้วเปิดเกมใหม่

## เพิ่มเติม {id=more}

- [เชื่อมต่อ osu!(stable) กับเซิร์ฟเวอร์ส่วนตัว](/wiki/Stable_private_server)
- [เครื่องมือเสริม (tosu, gosumemory, danser)](/wiki/Tools)
- [ไคลเอนต์รุ่นเก่า (2008–2015)](/wiki/Old_clients)
- [Relax และ Autopilot](/wiki/Relax_and_Autopilot)

somtum.fun เป็นเซิร์ฟเวอร์ที่แฟน ๆ ดูแลกันเอง ไม่มีส่วนเกี่ยวข้องกับ ppy Pty Ltd
