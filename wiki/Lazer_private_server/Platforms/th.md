# TumThai บนทุกแพลตฟอร์ม

TumThai และ TumThai!Next เล่นได้บน Windows, Linux, macOS (ทั้ง Apple Silicon และ Intel) และ Android ทุกแพลตฟอร์มเล่นบน somtum.fun ด้วยบัญชีเดียวกัน ลีดเดอร์บอร์ดเดียวกัน และได้ pp เหมือนกัน

## แพลตฟอร์มของฉันรองรับเต็มที่ไหม? {id=fully-supported}

รองรับเต็มที่ ไม่ว่าคุณจะเล่นบนแพลตฟอร์มไหน คะแนนของคุณจะถูกส่ง ติดอันดับ และได้ pp เหมือนผู้เล่นคนอื่น

TumThai บางบิลด์มีส่วนประกอบเพิ่มเติมที่ทำงานคู่กับเกม ซึ่งไม่ได้มีในทุกบิลด์ ถ้าบิลด์ของคุณไม่มี **ก็ไม่มีอะไรเปลี่ยนสำหรับคุณ**: คุณยังล็อกอิน เล่นแรงก์ เข้ามัลติเพลเยอร์ และดูคนอื่นเล่นได้ตามปกติ คะแนนของคุณผ่านการตรวจสอบบนเซิร์ฟเวอร์ของเราแบบเดียวกับทุกคะแนน ในทุกแพลตฟอร์ม

## บน Mac: ขึ้นว่า "TumThai is damaged and can't be opened" {id=macos}

TumThai รันได้ทั้งบน Mac ชิป **Apple Silicon** (M1 ขึ้นไป) และ **Intel** เลือกบิลด์ที่ตรงกับเครื่องของคุณได้ใน[หน้าดาวน์โหลด](/home/download)

TumThai ไม่ได้เซ็นด้วยใบรับรองนักพัฒนาของ Apple (เพราะมีค่าใช้จ่ายรายปี และเราอยากเก็บงบไว้ดูแลเซิร์ฟเวอร์มากกว่า) ตอนเปิดครั้งแรก macOS จึงจะเตือนว่า **"TumThai" is damaged and can't be opened** หรือ **can't be opened because Apple cannot check it for malicious software** ตัวแอปไม่ได้เสีย เพียงแต่ macOS ติดสถานะกักกัน (quarantine) ไว้กับทุกแอปที่ดาวน์โหลดผ่านเบราว์เซอร์โดยไม่ได้ผ่านการตรวจสอบจาก Apple

วิธีแก้ไขเบื้องต้น (workaround ทำแค่ครั้งเดียว) เพื่อเอาสถานะกักกันออก:

1. แตกไฟล์ที่ดาวน์โหลดมา แล้วลาก **TumThai** (หรือ **TumThai!Next**) ไปใส่ในโฟลเดอร์ **Applications**
2. เปิดแอป **Terminal** (Applications → Utilities)
3. วางคำสั่งนี้แล้วกด Return:
   ```sh
   xattr -cr /Applications/TumThai.app
   ```
   สำหรับ TumThai!Next (ใส่เครื่องหมายคำพูดครอบ `!` ด้วย):
   ```sh
   xattr -cr "/Applications/TumThai!Next.app"
   ```
4. เปิด TumThai ตามปกติได้เลย

คำสั่ง `xattr -cr` ลบเฉพาะสถานะการดาวน์โหลดของแอปตัวนั้นตัวเดียว ไม่ได้ปิดระบบความปลอดภัยอื่นของ macOS ถ้าคุณดาวน์โหลดไฟล์ `.app` ตัวใหม่จากหน้าเว็บมาลงซ้ำ ค่อยรันคำสั่งนี้อีกครั้ง

### หมายเหตุสำหรับผู้ใช้อุปกรณ์ Apple (`macOS`, `iPhone`, `iPad`) {id=apple}

ปัจจุบันทีมพัฒนาของเรายังไม่มีเครื่อง Mac, iPhone หรือ iPad สำหรับทดสอบจริงด้วยตัวเองมากเท่าฝั่ง Windows, Linux และ Android:

- **macOS:** เล่นได้ทั้งบนชิป Apple Silicon และ Intel ด้วยวิธีแก้เบื้องต้น (workaround) รันคำสั่ง `xattr -cr` สั้น ๆ ด้านบนก่อนเปิดครั้งแรก
- **iPhone / iPad (iOS / iPadOS):** ต้องติดตั้งผ่านการ sideload บิลด์แบบไม่เป็นทางการ

ถ้าคุณเล่น somtum.fun บนอุปกรณ์ Apple แล้วเจอบั๊ก เกมเด้ง หรือภาพเพี้ยน ฝาก[แจ้งรายงานบั๊ก](/wiki/Help_centre/Reporting_a_bug)ให้เราด้วย เพราะการแก้ไขฝั่ง Apple อาศัยข้อมูลจากผู้เล่นเป็นหลักในตอนนี้!

<!-- TODO(owner-image): macOS Gatekeeper dialog + Terminal showing xattr -cr /Applications/TumThai.app -->

## บน Android {id=android}

ติดตั้งไฟล์ APK จาก[หน้าดาวน์โหลด](/home/download) ได้ทั้ง TumThai และ TumThai!Next ทั้งสองตัวรองรับ [osu!droid](/wiki/osu!droid) และ[รูลเซ็ตเสริม](/wiki/Custom_rulesets) โดย TumThai!Next มีพรีเซ็ตประสิทธิภาพสำหรับมือถือ การแยกสเกลความละเอียดระหว่างหน้าเมนูกับตอนเล่น และระบบคุมความร้อนสำหรับมือถือ Android ระดับกลางและรุ่นเก่า

> **วิธีแก้เบื้องต้น (workaround) เมื่ออัปเดตทับแอป TumThai รุ่นเก่าบน Android ไม่ได้:** เนื่องจากคีย์เซ็นไฟล์ APK ตัวเก่าของเราสูญหาย ไฟล์ APK ของ TumThai และ TumThai!Next รุ่นใหม่จึงเปลี่ยนมาเซ็นด้วยคีย์ใหม่ภายใต้ชื่อแพ็กเกจเดิม (`fun.somtum.tumthai`) หากติดตั้งทับแล้ว Android แจ้งว่า *"App not installed as package conflicts with an existing package"* ให้เปิดแอปตัวเก่าเพื่อส่งออก (Export) สกินหรือบีทแมพที่ยังไม่ได้อัปโหลดเก็บไว้ก่อน จากนั้นถอนการติดตั้งแอปตัวเก่าออก 1 ครั้ง แล้วติดตั้งไฟล์ APK ตัวใหม่จาก[หน้าดาวน์โหลด](/home/download) หลังจากลงใหม่ครั้งนี้แล้ว การอัปเดตครั้งถัดไปจะติดตั้งทับได้ตามปกติ

คะแนนจะไม่ถูกส่งขณะที่เปิด **บริการการเข้าถึงพิเศษ (Accessibility service)** ทิ้งไว้ (เพราะแอปช่วยกดอัตโนมัติใช้ช่องทางนี้) ถ้ามีแอปเปิดอยู่ TumThai จะบอกชื่อแอปบนหน้าจอ ให้เข้าไปปิดใน **การตั้งค่า (Settings) → การช่วยเหลือการเข้าถึง (Accessibility)** ของเครื่อง แล้วการส่งคะแนนจะกลับมาทำงานทันที

## บน Linux {id=linux}

**Somtum Launcher** ติดตั้งและอัปเดต TumThai กับ TumThai!Next ให้คุณอัตโนมัติ โดยใช้ไฟล์ AppImage เมื่อเครื่องมี FUSE หรือแตกไฟล์ tarball ให้อัตโนมัติบนระบบที่ไม่มี FUSE (เช่น NixOS) และยังตั้งคำสั่งนำหน้าตอนเปิดเกม (เช่น `gamemoderun`) ในหน้า Settings ของ launcher ได้ด้วย

## ใช้ TumThai ตามที่ติดตั้งมา {id=as-it-came}

ติดตั้ง TumThai จาก[หน้าดาวน์โหลด](/home/download)หรือ Somtum Launcher แล้วปล่อยให้อัปเดตเอง คะแนนจะถูกส่งเฉพาะจากไฟล์ของ TumThai เองเท่านั้น ถ้าไฟล์เกมถูกแก้ไขหรือเปลี่ยน เกมจะแจ้งใต้ "Score will not be submitted" การติดตั้ง TumThai ใหม่จะแก้ปัญหานี้ได้

## เชื่อมต่อไม่ได้? {id=cant-connect}

ถ้า TumThai บอกว่าตรวจสอบการเชื่อมต่อที่ปลอดภัยไปยัง somtum.fun ไม่ได้ แปลว่ามีบางอย่างในเครื่องกำลังอ่านการรับส่งข้อมูลของเกม ส่วนใหญ่คือฟีเจอร์ "HTTPS scanning" หรือ "web shield" ของแอนติไวรัส แอป VPN หรือพร็อกซี หรือเครื่องมือดีบัก ให้ปิดฟีเจอร์นั้นสำหรับ TumThai (หรือเพิ่ม TumThai เป็นข้อยกเว้น) แล้วลองใหม่

ยังติดอยู่? ถามได้ใน [Discord ของเรา](https://discord.gg/U6Ztb3mRyz)

## ดูเพิ่มเติม {id=see-also}

- [เล่น osu!lazer บนเซิร์ฟเวอร์ส่วนตัว](/wiki/Lazer_private_server)
- [TumThai และ TumThai!Next](/wiki/TumThai_and_TumThai!Next)
- [osu!droid](/wiki/osu!droid)
- [FAQ](/wiki/FAQ)
