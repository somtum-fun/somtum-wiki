# เครื่องมือเสริม (Tools)

somtum.fun ดูแลบิลด์ของเครื่องมือยอดนิยมสำหรับ osu! เอง และเผยแพร่โดยตรงบน **GitHub Releases** ของเรา เพื่อให้มองเห็นไคลเอนต์ของเราได้ และแสดง **pp ตรงกับที่ได้รับบน somtum.fun จริง ๆ** ทั้งโหมดปกติ Relax และ Autopilot เพราะใช้โค้ดคำนวณ pp ตัวเดียวกับเซิร์ฟเวอร์ ([somtum-pp](https://github.com/somtum-fun/somtum-pp))

| เครื่องมือ | ใช้ได้กับ | ทำอะไรได้ | ดาวน์โหลด |
| :-- | :-- | :-- | :-- |
| ![tosu](img/tosu.png) **tosu** | Somtum Client (`osu!(stable)`), TumThai, TumThai!Next | อ่านค่าจากเกมขณะเล่น สำหรับทำ overlay สตรีมและ overlay ในเกม | [GitHub Releases](https://github.com/somtum-fun/tosu/releases) |
| ![gosumemory](img/gosumemory.png) **gosumemory** | Somtum Client (`osu!(stable)`) | ตัวอ่านหน่วยความจำรุ่นเก่าที่เบากว่า สำหรับทำ overlay สตรีม | [GitHub Releases](https://github.com/somtum-fun/gosumemory/releases) |
| ![danser](img/danser.png) **danser** | รีเพลย์ `osu!(stable)` / Somtum Client | แปลงรีเพลย์โหมด osu! เป็นวิดีโอ พร้อม pp และลีดเดอร์บอร์ดของ somtum.fun | [GitHub Releases](https://github.com/somtum-fun/danser-go/releases) |

เวลาเล่นบน somtum.fun ให้ใช้บิลด์เหล่านี้เท่านั้น เพราะ tosu หรือ gosumemory ต้นฉบับจะหา Somtum Client หรือ TumThai ไม่เจอ คำนวณ pp ของ Relax และ Autopilot ไม่ตรงกับเซิร์ฟเวอร์ และ**ไม่อยู่ในรายการที่ระบบกันโกงของเราอนุญาต**ขณะเล่น

## tosu {id=tosu}

ตั้งแต่เวอร์ชัน `v4.26.3-somtum.3` ขึ้นไป **tosu** บิลด์ของเรารองรับทั้ง **Somtum Client** (`osu!(stable)`) และ **TumThai / TumThai!Next**

1. ดาวน์โหลด `tosu-windows` (Windows) หรือ `tosu-linux` (Linux) จาก [GitHub Releases](https://github.com/somtum-fun/tosu/releases) แล้วแตกไฟล์ใส่โฟลเดอร์แยกของตัวเอง
2. เปิด **tosu** ทิ้งไว้ แล้วค่อยเปิด Somtum Client หรือ TumThai
3. เปิด <http://127.0.0.1:24050> ในเบราว์เซอร์เพื่อเลือกและตั้งค่า overlay ใน OBS ให้เพิ่มเป็น **Browser source** ด้วยลิงก์ของ overlay นั้น

<!-- TODO(owner-image): Screenshot of tosu dashboard at 127.0.0.1:24050 or an in-game overlay running in Somtum Client / TumThai -->

สำหรับ **in-game overlay** บน Windows ติดตั้งได้จากหน้าแดชบอร์ดของ tosu (ซึ่งดึงไฟล์จาก GitHub Releases ของเราโดยตรง) หรือดาวน์โหลด `tosu-overlay` มาแตกไฟล์ลงในโฟลเดอร์เดียวกันก็ได้

tosu อัปเดตตัวเองอัตโนมัติจาก GitHub Releases ของเรา

## gosumemory {id=gosumemory}

**gosumemory** ใช้กับ **Somtum Client** (`osu!(stable)`) ได้อย่างเดียว ถ้าคุณเล่นบน TumThai หรือ TumThai!Next ให้ใช้ [tosu](#tosu) แทน

1. ดาวน์โหลดไฟล์ zip สำหรับระบบของคุณจาก [GitHub Releases](https://github.com/somtum-fun/gosumemory/releases): `windows_amd64` สำหรับ Windows แทบทุกเครื่อง (`windows_386` สำหรับ Windows 32 บิต) หรือ `linux_amd64`
2. แตกไฟล์ใส่โฟลเดอร์ของตัวเอง (เก็บโฟลเดอร์ `static` ไว้ข้าง `gosumemory` ด้วย เพราะเก็บไฟล์ overlay ไว้) แล้วเปิด **gosumemory** ก่อนเปิด Somtum Client
3. ดู overlay ได้ที่ <http://127.0.0.1:24050>

ถ้าคุณ**เปิดเกมไว้สองจอ** (เช่นตอนแข่งทัวร์นาเมนต์) gosumemory จะอ่านทั้งคู่ ถ้าต้องการให้อ่านแค่จอเดียว ให้ตั้งตัวแปร `GOSUMEMORY_PID` เป็นเลข process ID ของเกมจอนั้นก่อนเปิด

gosumemory อัปเดตตัวเองอัตโนมัติจาก GitHub Releases ของเรา

> ทั้ง tosu และ gosumemory ใช้พอร์ต `24050` เหมือนกัน ดังนั้นให้เปิด**ทีละตัวเท่านั้น**

### บน Linux {id=linux}

บน Linux โปรแกรมจะอ่านหน่วยความจำของโปรแกรมอื่นได้ก็ต่อเมื่อระบบอนุญาต `ptrace` ถ้า tosu หรือ gosumemory มองไม่เห็น Somtum Client (บน Wine) หรือ TumThai ให้รันตัวอ่านด้วย `sudo` หรือเปิดอนุญาตชั่วคราวจนกว่าจะรีสตาร์ตเครื่องด้วยคำสั่ง:

```sh
sudo sysctl kernel.yama.ptrace_scope=0
```

## danser {id=danser}

1. ดาวน์โหลด `danser-…-win.zip` (Windows) หรือ `danser-…-linux.zip` (Linux) จาก [GitHub Releases](https://github.com/somtum-fun/danser-go/releases) แล้วแตกไฟล์
2. เปิด **danser** เลือกรีเพลย์ แล้วกดเรนเดอร์หรือดูได้เลย

danser คำนวณ pp แบบเดียวกับ somtum.fun และเชื่อมต่อกับ **somtum.fun** เป็นค่าเริ่มต้น (รูปโปรไฟล์ ลีดเดอร์บอร์ด และลิงก์) ในหน้าตั้งค่าสามารถสลับเซิร์ฟเวอร์ไปเป็น **blueskychan.dev** (เซิร์ฟเวอร์ทดสอบของเรา) หรือ **ppy.sh** ได้

ไม่อยากรัน danser เอง? กดปุ่ม **Render replay** ในหน้าคะแนนบนเว็บไซต์ หรือใช้คำสั่ง **/render** กับบอตใน [Discord](https://discord.gg/U6Ztb3mRyz) ของเราได้เลย (หมายเหตุ: รีเพลย์ของรูลเซ็ตเสริมและ [osu!droid](/wiki/osu!droid) ยังเรนเดอร์เป็นวิดีโอไม่ได้)

## สำหรับนักพัฒนา {id=developers}

**[somtum-pp](https://github.com/somtum-fun/somtum-pp)** คือไลบรารีคำนวณ pp ที่เครื่องมือเหล่านี้ใช้ร่วมกัน ใช้กติกาเดียวกับเซิร์ฟเวอร์ somtum.fun ทุกโหมด รวมถึง Relax และ Autopilot เขียนด้วยภาษา Rust และนำไปใช้กับ C, Go และ JavaScript (WebAssembly) ได้

โปรเจกต์ทั้งหมดนี้เปิดซอร์สโค้ด ดูรายการทั้งหมดได้ที่หน้า [โอเพนซอร์ส](/wiki/Open_source) ถ้าเจอปัญหา แจ้งได้ที่หน้า GitHub ของเครื่องมือนั้น หรือบอกเราใน [Discord](https://discord.gg/U6Ztb3mRyz)
