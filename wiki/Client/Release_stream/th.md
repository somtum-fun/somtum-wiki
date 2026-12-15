# สายอัปเดตตัวเกม (Release streams)

บน somtum.fun มีตัวเกมให้เลือกเล่น 3 ตระกูล แบ่งออกเป็น **5 สายอัปเดต (release streams)** ทุกสายใช้**บัญชี somtum.fun เดียวกัน** และส่งคะแนนขึ้น**ลีดเดอร์บอร์ดและตารางอันดับชุดเดียวกันทั้งหมด**

บน Windows และ Linux คุณติดตั้ง อัปเดต และสลับสายตัวเกมทั้ง 5 สายได้จากหน้าต่างเดียวใน **[Somtum Launcher](/home/download)** ส่วนบน macOS, Android และ iOS / iPadOS (ไฟล์ `.ipa` แบบ unsigned ของสาย **TumThai**) ดาวน์โหลด **TumThai** หรือ **TumThai!Next** ได้จาก[หน้าดาวน์โหลด](/home/download)โดยตรง

## เปรียบเทียบภาพรวม {id=comparison}

| ตระกูลตัวเกม | สายอัปเดต | อ้างอิงโค้ดจาก | รันไทม์และระบบที่รองรับ | เหมาะกับใคร |
| :-- | :-- | :-- | :-- | :-- |
| **osu!lazer** | **[TumThai](#tumthai)** | `osu!lazer` รุ่นออกปกติ (releases) | `.NET 10` — Windows, Linux, macOS, Android, iOS และ iPadOS (`.ipa`) | เล่น lazer ทั่วไป: อัปเดตนิ่ง มีรูลเซ็ตเสริม `osu!droid` และธีม `osu!(stable)` |
| **osu!lazer** | **[TumThai!Next](#tumthai-next)** | `osu!lazer` สาย `master` + โค้ดเร่งประสิทธิภาพของเรา | **`.NET 11`** — Windows, Linux, macOS, Android | เน้น FPS สูงสุด มีระบบทดสอบเครื่อง 5 วินาที ปรับสเกลภาพ จัดการความร้อนบนมือถือ และได้ฟีเจอร์ใหม่ก่อนใคร |
| **osu!(stable)** | **[Stable](#stable)** | `osu!` สาย `stable40` | `.NET Framework 4.7.2+` — Windows, Linux (Wine) | คนที่ชอบความรู้สึกของ `osu!(stable)` แบบดั้งเดิม |
| **osu!(stable)** | **[Cutting Edge](#cutting-edge)** | `osu!` สาย `cuttingedge` | `.NET Framework 4.7.2+` — Windows, Linux (Wine) | ได้อัปเดตฝั่ง `osu!(stable)` เร็วกว่า และใช้จัดแข่งด้วย Tournament Client |
| **คลาสสิก** | **[Legacy (2008–2015)](#legacy)** | บิลด์ `osu!` ย้อนยุค 73 เวอร์ชัน (`b1700`–`b20151228.3`) | Windows, Linux (Wine — ทดลองใช้งาน) | สายย้อนยุค ชอบหน้าตาและสกินสมัยก่อน (เปิดลิงก์ไปยัง `old.somtum.fun` เป็นค่าเริ่มต้น) |

ดูจำนวนผู้เล่นออนไลน์และเวอร์ชันล่าสุดของแต่ละสายได้ที่หน้า [Changelog](/home/changelog)

<!-- TODO(owner-image): Screenshot of Somtum Launcher showing the sidebar tabs for TumThai, Stable and Legacy -->

---

## สาย osu!lazer: TumThai และ TumThai!Next {id=lazer}

ทั้งสองสายรองรับการคิด pp ทั้งโหมดปกติ Relax และ Autopilot, โหมดจอสัมผัส **[osu!droid](/wiki/osu!droid)** (`DR`), **[รูลเซ็ตเสริม](/wiki/Custom_rulesets)** ที่คำนวณ pp ด้วย [Pla-ra](https://github.com/somtum-fun/plara), **ธีมหน้าตา `osu!(stable)`**, หน้าสรุปผลแบบ **Spotlight** และ **Rev 11**, การกด spectate ดูผู้เล่นฝั่ง `osu!(stable)`, และการซิงก์บีทแมพ/สกินจาก `osu!lazer` ตัวหลักหรือ fork อื่น (`osu!(tachyon)`, `Torii`, `g0v0`) อย่างปลอดภัย

### TumThai {id=tumthai}

**TumThai** ตามรุ่นที่ออกอย่างเป็นทางการของ `osu!lazer` บน **.NET 10** จังหวะการอัปเดตไม่ถี่จนเกินไปและเสถียร เหมาะเป็นตัวเลือกหลักสำหรับเล่นประจำวัน

### TumThai!Next {id=tumthai-next}

**TumThai!Next** ตามโค้ด `master` ล่าสุดของ `osu!lazer` บน **.NET 11** (รวมถึง CoreCLR บน Android) คู่กับงานปรับแต่งเอนจินใน [tumthai-framework](https://github.com/somtum-fun/tumthai-framework) ของเรา:

- มีหน้า**ทดสอบเครื่อง 5 วินาที**ตั้งแต่เปิดครั้งแรก พร้อมพรีเซ็ตให้เลือก (*High*, *Balanced*, *Battery*, *Potato*, *Extreme Potato*)
- ปรับความละเอียดการเรนเดอร์ (**render scale**) และจำกัดเฟรมเรตของหน้าเมนูแยกจากตอนเล่นจริงได้
- แคชคำสั่งวาดภาพของ Veldrid ลดภาระเอฟเฟกต์เบลอและการอัปโหลดเท็กซ์เจอร์ พร้อมลดความร้อนและการกินแบตบนมือถือตอนอยู่หน้าเมนู

เพราะอัปเดตบ่อยกว่า จึงมีโอกาสเจอบั๊กเล็ก ๆ น้อย ๆ ได้บ้าง ถ้าเจอปัญหาสามารถสลับกลับมาใช้สาย **TumThai** ปกติได้ตลอดเวลา

อ่านเปรียบเทียบแบบละเอียดได้ที่หน้า [TumThai และ TumThai!Next](/wiki/TumThai_and_TumThai!Next) และ [เล่น osu!lazer บนเซิร์ฟเวอร์ส่วนตัว](/wiki/Lazer_private_server)

---

## สาย osu!(stable): Somtum Client {id=somtum-client}

**Somtum Client** คือตัวเกม `osu!(stable)` บิลด์แยกสำหรับ somtum.fun (มาแทนที่ Somtum Patcher แบบฉีดโค้ดตัวเดิมที่ยกเลิกไปแล้ว) ทั้งสองสายสามารถอ่านโฟลเดอร์ Songs และ Skins จาก `osu!` เดิมของคุณได้โดยไม่แก้ไขไฟล์ของเซิร์ฟเวอร์หลัก และอัปเดตตัวเองได้ทั้งในเกมและผ่าน Somtum Launcher

### Stable {id=stable}

ตามสาย `stable40` หลักของ osu! เหมาะสำหรับผู้เล่น `osu!(stable)` ส่วนใหญ่

### Cutting Edge {id=cutting-edge}

ได้การเปลี่ยนแปลงใหม่ ๆ ของฝั่ง `osu!(stable)` ก่อน และรองรับการใช้งาน Tournament Client แต่ละสายจะติดตั้งแยกคนละโฟลเดอร์ (`%LOCALAPPDATA%\somtum\stable40` และ `cuttingedge`) จึงลงคู่กันไว้แล้วสลับใน Somtum Launcher ได้เลย

ดูวิธีติดตั้ง การใช้คู่กับ `osu-winello` บน Linux การเปิดแท็ก `[TEAM]` หน้าชื่อ และหน้าเว็บคลาสสิก [old.somtum.fun](https://old.somtum.fun) ได้ที่หน้า [Somtum Client (osu!(stable))](/wiki/Stable_client)

---

## สายย้อนยุค: Legacy (2008–2015) {id=legacy}

ในแท็บ **Legacy** ของ Somtum Launcher คุณเลือกเล่น `osu!` รุ่นเก่าตั้งแต่ปี 2008 ถึงปลายปี 2015 ได้ถึง **73 เวอร์ชัน** (`b1700` จนถึง `b20151228.3`) ทุกตัวปรับแก้ให้ล็อกอินและส่งคะแนนบน somtum.fun ได้เลย และจะเปิดหน้าเว็บคลาสสิก ([old.somtum.fun](https://old.somtum.fun)) เป็นค่าเริ่มต้น

> **หมายเหตุสำหรับ Linux:** การรันบิลด์ปี 2008–2015 ผ่าน Wine ยังอยู่ในขั้นทดลองใช้งาน บางเวอร์ชันเก่ามากอาจต้องตั้งค่า Wine เพิ่มเติมต่างจาก Somtum Client

ดูรายละเอียดของแต่ละยุคได้ที่หน้า [ไคลเอนต์รุ่นเก่า (2008–2015)](/wiki/Old_clients)

---

## วิธีสลับสายอัปเดต {id=switching}

- **ผ่าน Somtum Launcher (Windows และ Linux):** เลือกแท็บ **TumThai** (สลับ *TumThai* หรือ *TumThai!Next*), **Stable** (สลับ *Stable* หรือ *Cutting Edge*) หรือ **Legacy** (เลือกเวอร์ชันที่ต้องการ) จากแถบด้านซ้ายแล้วกด **Play**
- **ในตัวเกม TumThai / TumThai!Next:** เปิด **Settings → General → Updates → Release stream**
- **ใน Somtum Client:** สลับสายผ่าน Somtum Launcher (หรือรันตัวติดตั้งแยกของอีกสาย) เนื่องจากแต่ละสายแยกโฟลเดอร์กัน

## ดูเพิ่มเติม {id=see-also}

- [หน้าดาวน์โหลด](/home/download)
- [Changelog](/home/changelog)
- [TumThai และ TumThai!Next](/wiki/TumThai_and_TumThai!Next)
- [Somtum Client (osu!(stable))](/wiki/Stable_client)
- [ไคลเอนต์รุ่นเก่า (2008–2015)](/wiki/Old_clients)
- [TumThai บนทุกแพลตฟอร์ม (macOS, iOS / iPadOS, Android, Linux)](/wiki/Lazer_private_server/Platforms)
