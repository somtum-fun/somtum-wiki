# Tournament client

Tournament client ใช้แสดงหน้าจอของผู้เล่นทุกคนในห้องมัลติเพลเยอร์เคียงกันสำหรับถ่ายทอดสดการแข่งขัน บน somtum.fun คุณเลือกใช้ได้ทั้ง **TumThai** (`osu!lazer`) และ **Somtum Client** (`osu!(stable)`) โดยทั้งคู่เชื่อมต่อเข้า somtum.fun โดยตรง ไม่ต้องใส่ `-devserver` และไม่ต้องตั้งค่า Fiddler หรือพร็อกซีใด ๆ

## สิทธิ์การเข้าดูห้องแข่ง & กรรมการ (Referee) {id=permissions}

บัญชีที่ใช้ล็อกอินใน tournament client เพื่อติดตามห้องแข่งจะต้องเป็นหนึ่งในข้อต่อไปนี้:

- ถูกเพิ่มเป็น **กรรมการ (referee)** ของห้องนั้น (`!mp addref <ชื่อผู้ใช้>` ในเกมหรือผ่าน IRC)
- เป็น **โฮสต์ (host)** หรือผู้เล่นที่อยู่ในห้องนั้น หรือ
- เป็นสมาชิกกลุ่ม **Tournament Committee (`TC`)** หรือ **ทีมงาน (staff)**

หากคุณจัดทัวร์นาเมนต์บน somtum.fun และต้องการยศ `TC` ทักแจ้งทีมงานได้ใน [Discord](https://discord.gg/U6Ztb3mRyz) ของเรา

## TumThai (`osu!lazer`) {id=tumthai}

Tournament client ในตัวของ TumThai ใช้งานกับ somtum.fun ได้ทันที เพียงเปิด TumThai (หรือ TumThai!Next) พร้อมพารามิเตอร์ `--tournament`:

```sh
tumthai.exe --tournament
```

บน Windows สามารถสร้าง shortcut ไปยัง `tumthai.exe` แล้วเติม ` --tournament` ต่อท้ายช่อง **Target** ได้เลย วิธีใช้งาน การตั้งค่าสายแข่ง (`bracket.json`) และการสลับฉากดูได้จาก[คู่มือ tournament client ของ osu!](https://osu.ppy.sh/wiki/osu!_tournament_client)

## Somtum Client (`osu!(stable)`) {id=osu-stable}

เนื่องจาก **[Somtum Client](/wiki/Stable_client)** (`somtum-stable.exe`) สร้างมาเพื่อเชื่อมต่อกับ somtum.fun โดยเฉพาะ ทั้งหน้าต่างควบคุมหลักและหน้าต่างผู้เล่นทุกบานที่โปรแกรมเปิดแยกออกมาจะเชื่อมต่อเข้า somtum.fun ให้อัตโนมัติ **ไม่ต้องใส่ `-devserver` และไม่ต้องใช้ Fiddler อีกต่อไป**

### 1. เลือกสายอัปเดต (Stream) {id=stream}

ติดตั้ง **Somtum Client** จากแท็บ **Stable** ใน Somtum Launcher (หรือจาก[หน้าดาวน์โหลด](/home/download)):

- **Stable** เหมาะสำหรับใช้คู่กับ **[tosu](/wiki/Tools#tosu)** (`v4.26.3-somtum.1` ขึ้นไป) สำหรับทำสตรีมโอเวอร์เลย์
- **Cutting Edge** รองรับการเขียนไฟล์ `ipc-state.txt`, `ipc-scores.txt` และ `ipc-channel.txt` เพิ่มเติมเผื่อโอเวอร์เลย์ของคุณอ่านข้อมูลจากไฟล์ IPC

### 2. ล็อกอินปกติก่อนหนึ่งครั้งโดยติ๊ก "Remember username" และ "Remember password" {id=sign-in}

ก่อนเปิดโหมดทัวร์นาเมนต์ ให้เปิด **Somtum Client** แบบปกติก่อนหนึ่งครั้ง ล็อกอินบัญชี somtum.fun โดยติ๊กเลือก **Remember username** และ **Remember password** แล้วปิดเกม หน้าต่างผู้เล่นทุกบานที่ tournament manager เปิดขึ้นมาจะใช้ข้อมูลล็อกอินที่จำไว้นี้ให้อัตโนมัติ

### 3. สร้างไฟล์ `tournament.cfg` ในโฟลเดอร์ `osu!` ของคุณ {id=setup}

Somtum Client อ่านไฟล์ `tournament.cfg` (รวมถึงโฟลเดอร์สกิน `tournament/`) จาก **โฟลเดอร์ `osu!` ที่ใช้ร่วมกัน** ซึ่งเป็นโฟลเดอร์เดียวกับที่เก็บ `Songs` และ `Skins` ของคุณ การเก็บไว้ที่นี่ทำให้เวลาอัปเดตหรือติดตั้ง Somtum Client ใหม่ ค่าตั้งทัวร์นาเมนต์จะไม่หาย

สร้างไฟล์ `tournament.cfg` ในโฟลเดอร์ `osu!` ของคุณ (แม้เป็นไฟล์ว่างก็เปิดโหมดทัวร์นาเมนต์ได้ — ดูตัวเลือกทั้งหมดได้ใน[หน้า Setup ของ osu!tourney](https://osu.ppy.sh/wiki/en/osu!_tournament_client/osu!tourney/Setup)) ตัวอย่างเช่น:

```ini
acronym = STC
TeamSize = 2
Height = 720
```

### 4. เปิดใช้งาน tournament client {id=start}

1. กดเปิด **Somtum Client** จาก Somtum Launcher (หรือรัน `somtum-stable.exe` โดยตรง)
2. เมื่อมีไฟล์ `tournament.cfg` อยู่ Somtum Client จะเข้าสู่โหมด tournament manager และเปิดหน้าต่างผู้เล่น (`somtum-stable.exe -spectateclient ...`) ให้อัตโนมัติ (รองรับสูงสุด 16 หน้าต่างต่อหนึ่งบัญชี)
3. เลือกหรือเข้าห้อง `#mp_<id>` หลังจากได้รับสิทธิ์ผ่าน `!mp addref`

### การสลับกลับไปเล่นโหมดปกติ {id=normal-play}

ตราบใดที่ยังมีไฟล์ `tournament.cfg` อยู่ในโฟลเดอร์ `osu!` ทั้ง Somtum Client และ `osu!` ปกติจะเปิดเข้าโหมดทัวร์นาเมนต์เสมอ เมื่อถ่ายทอดสดเสร็จแล้ว ให้เปลี่ยนชื่อไฟล์เป็น `tournament.cfg.off` (หรือย้ายออกจากโฟลเดอร์ `osu!`) เพื่อกลับไปเล่นตามปกติ

## สตรีมโอเวอร์เลย์ (Stream overlays) {id=overlays}

แนะนำให้ใช้ **[tosu](/wiki/Tools#tosu)** เวอร์ชันของ somtum.fun จากหน้า[เครื่องมือเสริม](/wiki/Tools) ซึ่งรองรับทั้ง `somtum-stable.exe` (รวมถึงโหมดหลายหน้าต่างของทัวร์นาเมนต์) และ TumThai พร้อมคำนวณค่า pp ตรงตามเซิร์ฟเวอร์ somtum.fun

ติดปัญหาตรงไหน? ทักถามได้ใน [Discord](https://discord.gg/U6Ztb3mRyz) ของเรา
