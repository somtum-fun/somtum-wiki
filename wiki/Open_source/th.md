# โอเพนซอร์สของ somtum.fun

ซอฟต์แวร์เกือบทุกส่วนที่ขับเคลื่อน somtum.fun ตั้งแต่ไคลเอนต์ osu!lazer เฟรมเวิร์กแสดงผล ตัวคำนวณ pp สำหรับรูลเซ็ตเสริม เครื่องมือทำสตรีม ไปจนถึงระบบหลังบ้านของเซิร์ฟเวอร์ เปิดซอร์สโค้ดไว้ที่ **[github.com/somtum-fun](https://github.com/somtum-fun)**

ถ้าอยากดูวิธีคิดสูตร pp เขียนปลั๊กอินเสริม ช่วยแก้บั๊ก หรือทดลองรันระบบด้วยตัวเอง เริ่มดูได้จากรายการด้านล่างนี้เลย

## ไคลเอนต์ เฟรมเวิร์ก และวิกิ {id=clients}

- **[TumThai](https://github.com/somtum-fun/TumThai)** — `osu!lazer` เวอร์ชันของ somtum.fun มาพร้อมธีมหน้าตาแบบ osu!(stable), หน้าสรุปผล Spotlight และ Rev 11, โหมด [osu!droid](/wiki/osu!droid) แบบคิดอันดับ, [รูลเซ็ตเสริม](/wiki/Custom_rulesets), ระบบซิงก์บีทแมพและสกินกับ `osu!lazer` และ fork อื่น รวมถึงการดูคนเล่นข้ามไคลเอนต์
- **[tumthai-framework](https://github.com/somtum-fun/tumthai-framework)** — `osu-framework` เวอร์ชันปรับแต่งที่อยู่เบื้องหลัง [TumThai!Next](/wiki/TumThai_and_TumThai!Next) รองรับ `.NET 11`, แยกล็อกเฟรมเรตหน้าเมนูกับตอนเล่น, ข้ามภาระ FBO เมื่อใช้สเกล 100%, ปรับแต่ง Veldrid และการอัปโหลดเท็กซ์เจอร์ รวมถึงระบบจัดการความร้อนบน Android
- **[somtum-wiki](https://github.com/somtum-fun/somtum-wiki)** — ไฟล์เนื้อหาทั้งหมดของวิกินี้และหน้ากฎของเรา เจอคำผิดหรือข้อมูลไม่อัปเดต ส่ง Pull Request เข้ามาช่วยแก้ได้เลย

## ระบบคำนวณ Performance points และรูลเซ็ต {id=pp}

- **[plara](https://github.com/somtum-fun/plara)** — ไลบรารีคำนวณระดับดาวและ pp สำหรับรูลเซ็ตเสริมของ osu!lazer (`sentakki`, `Rush!`, `Tau`, `Hishigata` และอื่น ๆ) โค้ดชุดเดียวกันนี้รันทั้งในตัวเกม TumThai (แสดงดาว ตัวนับ pp สด และหน้าสรุปผล) และบนเซิร์ฟเวอร์
- **[somtum-pp](https://github.com/somtum-fun/somtum-pp)** — ตัวคำนวณ pp ของ somtum.fun สำหรับโหมดหลัก รวมถึง Relax และ Autopilot เขียนด้วยภาษา Rust และคอมไพล์ใช้กับ C ABI, Go และ WebAssembly ได้ ทำให้ overlay บอต และเครื่องมือบนเว็บแสดงค่า pp ตรงกับที่เซิร์ฟเวอร์จ่ายให้จริง

## เครื่องมือสำหรับสตรีมเมอร์และรีเพลย์ {id=tools}

- **[tosu](https://github.com/somtum-fun/tosu)** — ตัวอ่านหน่วยความจำและเซิร์ฟเวอร์ overlay สำหรับสตรีมและในเกม ปรับปรุงให้รองรับทั้ง [Somtum Client](/wiki/Stable_client) (`osu!(stable)`) และ TumThai / TumThai!Next พร้อมคำนวณ pp ด้วย `somtum-pp`
- **[gosumemory](https://github.com/somtum-fun/gosumemory)** — ตัวอ่านหน่วยความจำน้ำหนักเบาสำหรับ `osu!(stable)` ที่ปรับให้รองรับ Somtum Client และ `somtum-pp`
- **[danser-go](https://github.com/somtum-fun/danser-go)** — โปรแกรมดูและเรนเดอร์วิดีโอรีเพลย์โหมด osu! ที่ตั้งค่าให้ดึงลีดเดอร์บอร์ดและคำนวณ pp ตามแบบ somtum.fun

ดูวิธีใช้งานสำหรับผู้เล่นได้ที่หน้า[เครื่องมือเสริม (Tools)](/wiki/Tools)

## ระบบเซิร์ฟเวอร์ เว็บไซต์ และปลั๊กอิน {id=server}

- **[TomYum-OSS](https://github.com/somtum-fun/TomYum-OSS)** และ **[tomyum-docs](https://github.com/somtum-fun/tomyum-docs)** — เซิร์ฟเวอร์หลังบ้านภาษา C# ที่รองรับทั้งไคลเอนต์ `osu!(stable)` และ `osu!lazer` พร้อมเอกสารสำหรับนักพัฒนา
- **[tomyum-spectator](https://github.com/somtum-fun/tomyum-spectator)** — เซิร์ฟเวอร์ SignalR แบบเรียลไทม์สำหรับระบบ spectate มัลติเพลเยอร์ และข้อมูลบีทแมพของฝั่ง lazer
- **[osu-web](https://github.com/somtum-fun/osu-web)** และ **[osu-web-tomyum](https://github.com/somtum-fun/osu-web-tomyum)** — ระบบหน้าเว็บหลักของ `osu.somtum.fun` ส่วนหน้าเว็บสไตล์คลาสสิกที่ **[old.somtum.fun](https://old.somtum.fun)** (สำหรับผู้เล่น `osu!(stable)` และไคลเอนต์รุ่นเก่า) พัฒนาต่อยอดจากโครงสร้างเว็บ `stern` ของโปรเจกต์ **[Titanic!](https://github.com/osuTitanic/titanic)** โดยดัดแปลงให้ทำงานร่วมกับบัญชี คะแนน และบีทแมพของ somtum.fun
- **[tomyum-bpy-api](https://github.com/somtum-fun/tomyum-bpy-api)** — ปลั๊กอินที่ทำให้ TomYum ตอบ API รูปแบบเดียวกับ `bancho.py` v1 ได้ สำหรับบอต Discord และเครื่องมือภายนอก
- **[tomyum-votes-plugins](https://github.com/somtum-fun/tomyum-votes-plugins)**, **[tomyum-example-plugins](https://github.com/somtum-fun/tomyum-example-plugins)** และ **[tomyum-plugin-template](https://github.com/somtum-fun/tomyum-plugin-template)** — ปลั๊กอินรับผลโหวตเซิร์ฟเวอร์ ตัวอย่างปลั๊กอินตรวจรีเพลย์/เพดาน pp และเทมเพลตเริ่มต้นสำหรับเขียนปลั๊กอินให้ TomYum

## โปรเจกต์เก่าและโค้ดอ้างอิงเชิงประวัติศาสตร์ {id=archived}

ระหว่างที่ somtum.fun พัฒนามาเรื่อย ๆ เราได้เลิกใช้วิธีฉีดโค้ดเข้าเกมขณะรันแล้วเปลี่ยนมาใช้ตัวเกมแยกเต็มรูปแบบแทน แต่ยังเปิดซอร์สโค้ดรุ่นเก่าไว้ให้ศึกษาเป็นตัวอย่างได้:

- **[hook](https://github.com/somtum-fun/hook)** — ตัวแพตช์ไคลเอนต์แบบไดนามิกที่เราเลิกใช้งานแล้ว (ต่อยอดจาก hook ของ Titanic!) แม้ปัจจุบัน [Somtum Client](/wiki/Stable_client) จะมาแทนที่แล้ว แต่เรายังเปิด `hook` ทิ้งไว้เป็นตัวอย่างโค้ดที่ชัดเจนว่าไคลเอนต์รุ่นเก่าของ Somtum จัดการการแปลงบีทแมพ พฤติกรรมของม็อด Relax/Autopilot และการฮุกตัวเกมอย่างไร
- **[somtum-patcher](https://github.com/somtum-fun/somtum-patcher)** และ **[osu-patcher](https://github.com/somtum-fun/osu-patcher)** — ตัวแพตช์ `osu!(stable)` ยุคก่อนเปลี่ยนมาเป็น Somtum Client
- **[Somtum-bot](https://github.com/somtum-fun/Somtum-bot)** — บอต Discord ยุคแรกของเราที่เขียนด้วย Node.js

## มีส่วนไหนที่ไม่เปิดซอร์สโค้ดบ้าง? {id=private}

มีเฉพาะโมดูลระบบกันโกงและโค้ดตรวจจับการโกง/การปั๊มบนเซิร์ฟเวอร์เท่านั้นที่เก็บเป็นส่วนตัว ด้วยเหตุผลตรงไปตรงมาคือการเปิดโค้ดส่วนนี้จะช่วยให้คนทำโปรโกงหาทางหลบได้ง่ายขึ้น ส่วนอื่น ๆ ทั้งหมดดูได้ที่ [GitHub](https://github.com/somtum-fun)

## ดูเพิ่มเติม {id=see-also}

- [API (v2 และ bancho.py)](/wiki/API)
- [บัญชีบอต](/wiki/Bot_account)
- [เครื่องมือเสริม (Tools)](/wiki/Tools)
