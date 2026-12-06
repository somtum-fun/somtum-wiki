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

### วิธีแก้เบื้องต้น (workaround) เมื่ออัปเดตทับแอป TumThai รุ่นเก่าบน Android ไม่ได้ (เฉพาะอัปเดตธันวาคม 2026 ครั้งเดียว) {id=android-workaround}

การถอนการติดตั้งแล้วลงใหม่นี้เป็น**ขั้นตอนเพียงครั้งเดียวเฉพาะสำหรับอัปเดตเดือนธันวาคม 2026 นี้เท่านั้น** เพื่อย้ายไปใช้คีย์เซ็นถาวรของรีลีสภายใต้ชื่อแพ็กเกจเดิม (`fun.somtum.tumthai`) หลังจากคีย์ตัวเดิมสูญหาย เมื่อย้ายมาใช้บิลด์ที่เซ็นด้วยคีย์ถาวรแล้ว การอัปเดตครั้งต่อ ๆ ไปจะสามารถติดตั้งทับได้ตามปกติโดยไม่ต้องลบลงใหม่ เว้นแต่ว่าการอัปเดตเกิดล้มเหลวหรือไฟล์เสียหาย

หากติดตั้งทับแล้ว Android แจ้งว่า *"App not installed as package conflicts with an existing package"* ให้**ถอนการติดตั้งแอปตัวเก่าแบบสะอาด 1 ครั้ง**ก่อนติดตั้งไฟล์ APK ตัวใหม่จาก[หน้าดาวน์โหลด](/home/download) (บัญชี คะแนนออนไลน์ ค่า pp และแมพโปรดอยู่บนเซิร์ฟเวอร์ครบทุกอย่าง)

> **ข้อควรระวัง — ห้ามใช้ `adb shell pm uninstall -k` หรือติ๊ก *"Keep app data"* ใน Shizuku (*Install with Options*):** แฟล็ก `-k` จะทิ้งโฟลเดอร์ `/data/data/fun.somtum.tumthai` ที่ยังผูกอยู่กับใบรับรองคีย์ตัวเก่าไว้ ทำให้ลง APK ตัวใหม่ไม่ผ่านเหมือนเดิม (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`) ให้สำรองข้อมูลใน `/sdcard/Android/data/fun.somtum.tumthai/files/` (ที่เก็บ `client.realm`, บีทแมพ, สกิน และการตั้งค่าทั้งหมด 100%) ออกมาก่อน แล้วลบแอปตามปกติแทน:

- **วิธีที่ 1 — ทำบนมือถือด้วย `Shizuku` + `ZArchiver` (ไม่ต้องใช้คอม ใช้ได้บน Android 13–16):**
  1. เปิด **Shizuku** (ผ่าน **Developer options → Wireless debugging**) แล้วเข้าไปตั้งค่าใน **ZArchiver → Settings → ROOT → Type of root access → Shizuku**
  2. คัดลอกไฟล์ **`client.realm`**, โฟลเดอร์ **`files/`** และไฟล์ **`*.ini`** (ข้าม `cache/` กับ `AuthNative.so`) จาก `Android/data/fun.somtum.tumthai/files/` ออกไปพักไว้ที่ **`Download/tumthai-backup/`** *(ต้องวางไว้นอก `Android/data` เพราะ Android 13+ บล็อกการเปลี่ยนชื่อโฟลเดอร์เป็น `.bak` ข้างใน `Android/data`)*
  3. ถอนการติดตั้งแอป TumThai ตัวเก่าตามปกติ (**ห้าม**ติ๊ก *"Keep app data"*), ติดตั้งไฟล์ APK ตัวใหม่ **กดเข้าเกม 1 ครั้ง**เพื่อให้ระบบสร้างโฟลเดอร์ใหม่ แล้วปัดปิดแอปให้สนิท
  4. คัดลอก `client.realm`, `files/` และ `*.ini` กลับเข้าไปที่ `Android/data/fun.somtum.tumthai/files/` *(หรือจะคัดลอกโฟลเดอร์เดียวกันผ่านสาย USB โหมด `File transfer` / MTP ก็ได้)*
- **วิธีที่ 2 — สั่งผ่าน `adb` จากคอมพิวเตอร์ (เร็วกว่าสาย USB โหมด MTP มาก):**
  ```sh
  adb shell mkdir -p /sdcard/Download/tumthai-backup
  adb shell cp -rf /sdcard/Android/data/fun.somtum.tumthai/files/. /sdcard/Download/tumthai-backup/
  adb shell rm -rf /sdcard/Download/tumthai-backup/cache /sdcard/Download/tumthai-backup/AuthNative.so
  adb uninstall fun.somtum.tumthai
  adb install TumThai.apk
  adb shell monkey -p fun.somtum.tumthai 1 && sleep 5 && adb shell am force-stop fun.somtum.tumthai
  adb shell cp -rf /sdcard/Download/tumthai-backup/. /sdcard/Android/data/fun.somtum.tumthai/files/
  adb shell rm -rf /sdcard/Download/tumthai-backup
  ```
- **วิธีที่ 3 — เก็บเฉพาะสกินบนมือถือ (ไม่ต้องใช้แอปเสริม):** ไปที่ **Settings → Skin** เลือกสกิน กด **Export** แล้ว**รีบแตะแถบแจ้งเตือน `"Finished exporting..."` ทันที**เพื่อกดแชร์/บันทึกไฟล์ `.osk` ลงโฟลเดอร์ **Downloads** ก่อนลบแอป (ไฟล์ที่ค้างอยู่ใน `exports/` ของแอปจะถูกลบตอนถอนการติดตั้ง)

หลังจากลงใหม่ครั้งเดียวเพื่อย้ายมาใช้คีย์ถาวรนี้แล้ว การอัปเดตครั้งถัดไปจะติดตั้งทับได้ตามปกติ (ไม่จำเป็นต้องถอนลงใหม่อีก เว้นแต่ตัวอัปเดตล้มเหลวหรือไฟล์เสียหาย)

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
