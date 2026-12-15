# TumThai และ TumThai!Next

**TumThai** และ **TumThai!Next** คือไคลเอนต์ osu!lazer ของ somtum.fun ทั้งคู่ใช้บัญชี ลีดเดอร์บอร์ด pp และอันดับเดียวกันทั้งหมด ต่างกันแค่ความถี่ในการอัปเดตและงานปรับแต่งประสิทธิภาพตัวเกมที่ได้ก่อนหลัง

ติดตั้งตัวไหนก็ได้ (หรือสลับไปมาได้) ผ่าน **Somtum Launcher** บน Windows และ Linux ดาวน์โหลดจาก[หน้าดาวน์โหลด](/home/download) บน macOS, Android และ iOS / iPadOS (ไฟล์ `.ipa` แบบ unsigned ของสาย **TumThai**) หรือเปลี่ยนสายอัปเดตในเกมที่ **Settings → General → Updates → Release stream**

## เปรียบเทียบกันชัด ๆ {id=comparison}

| | **TumThai** | **TumThai!Next** |
| :-- | :-- | :-- |
| **อิงโค้ดจาก** | เวอร์ชันทางการของ `osu!lazer` (releases) | โค้ดล่าสุดของ `osu!lazer` (`master`) + สายปรับแต่งเอนจินของเรา |
| **รันไทม์** | .NET 10 | **.NET 11** |
| **ความถี่อัปเดต** | สม่ำเสมอ อัปเดตใกล้เคียงกับตอนที่ `osu!lazer` ออกเวอร์ชันใหม่ | บ่อย ได้ฟีเจอร์และการแก้ไขใหม่ทันทีที่ทำเสร็จ |
| **ความเสถียร** | ตัวเลือกหลักที่นิ่งและปลอดภัย | ได้ฟีเจอร์ทดลองก่อน มีโอกาสเจอบั๊กเล็ก ๆ น้อย ๆ มากกว่าเล็กน้อย |
| **ฟีเจอร์ด้านประสิทธิภาพ** | ตั้งค่ามาตรฐานของ lazer และโหมด potato | **ทดสอบเครื่อง 5 วินาทีตอนเปิดครั้งแรก**, พรีเซ็ต (*High → Extreme Potato*), แยกสเกลภาพและจำกัดเฟรมเรตระหว่างเมนูกับตอนเล่น, ปรับแต่ง Veldrid/FBO, จัดการความร้อนบน Android |
| **ธีม osu!(stable)** | มี | มี |
| **หน้าสรุปผล (Results)** | `osu!lazer`, `osu!stable`, **Spotlight**, **Torii-style** และ **Rev 11** (ค่าเริ่มต้น `Automatic`) | `osu!lazer`, `osu!stable`, **Spotlight**, **Torii-style** และ **Rev 11** (ค่าเริ่มต้น `Automatic`) |
| **osu!droid และรูลเซ็ตเสริม** | รองรับ (PC, Mac, Android, iOS และ iPadOS) | รองรับ (PC, Mac และ Android) |
| **ซิงก์กับ lazer และ fork อื่น** | รองรับ (`osu!lazer`, Tachyon, Torii, g0v0 ฯลฯ) | รองรับ (`osu!lazer`, Tachyon, Torii, g0v0 ฯลฯ) |
| **ดูคนเล่น `osu!(stable)` (Spectate)** | รองรับ (เซิร์ฟเวอร์ TomYum เช่น somtum.fun) | รองรับ (เซิร์ฟเวอร์ TomYum เช่น somtum.fun) |
| **แพลตฟอร์ม** | Windows, Linux, macOS (Apple Silicon และ Intel), Android, **iOS และ iPadOS** (ไฟล์ `.ipa` แบบ unsigned) | Windows, Linux, macOS (Apple Silicon และ Intel), Android |

## เลือกตัวไหนดี? {id=which-one}

- **เลือก TumThai** ถ้าคุณอยากได้ตัวเกมที่นิ่ง ไม่ต้องอัปเดตถี่ เปิดมาแล้วใช้งานได้ทันที
- **เลือก TumThai!Next** ถ้าคุณเล่นบนมือถือ โน้ตบุ๊ก หรือจอรีเฟรชเรตสูงแล้วอยากได้เฟรมเรตที่ลื่นขึ้นพร้อมระบบประหยัดแบตและลดความร้อน หรือชอบลองของใหม่ก่อนใครและยินดีช่วยแจ้งบั๊กเวลามีอะไรเพี้ยน

## TumThai!Next มีอะไรเพิ่มเข้ามาบ้าง? {id=next-perf}

TumThai!Next รันบน **.NET 11** คู่กับ [tumthai-framework](https://github.com/somtum-fun/tumthai-framework) ที่เราปรับแต่งเอง (ปรับปรุงประสิทธิภาพโดย **::blueskychan_::{ user=2 }**, **::lily::{ user=10 }** และผู้ร่วมพัฒนา) โดยเน้นให้จังหวะกดและเฟรมเรตตอนเล่นไวที่สุด พร้อมลดภาระการ์ดจอและความร้อนตอนอยู่หน้าเมนู:

- **ทดสอบเครื่อง 5 วินาทีและพรีเซ็ตประสิทธิภาพ:** ตอนตั้งค่าครั้งแรก (และใน **Settings → Graphics**) TumThai!Next จะเช็กสเปกเครื่อง มีปุ่มทดสอบกราฟิก 5 วินาทีให้กด และแนะนำพรีเซ็ตที่เหมาะให้ (**High**, **Balanced**, **Battery**, **Potato** หรือ **Extreme Potato**) โดยยังปรับแยกทีละหัวข้อเองได้ตลอด
- **แยกการตั้งค่าหน้าเมนูกับตอนเล่น:** จำกัดเฟรมเรตเฉพาะหน้าเมนูได้ (เช่น ล็อกหน้าเลือกเพลงไว้ที่ 60 Hz แล้วปลดล็อกเต็มความเร็วทันทีที่เข้าเล่น) และปรับความละเอียดการเรนเดอร์ของเมนูกับตอนเล่นแยกกันได้ (50%–100% โดยที่ 100% จะไม่เสียภาระ FBO เพิ่มเลย)
- **ปรับปรุงการเรนเดอร์และหน้าเลือกเพลง:** แคชคำสั่งวาดภาพของ Veldrid ลดภาระเอฟเฟกต์เบลอและการอัปโหลดเท็กซ์เจอร์ ลดอาการสะดุดเวลาเลื่อนเปลี่ยนเพลง และทยอยโหลดหน้าโปรไฟล์ให้ลื่นขึ้น
- **จัดการความร้อนและแบตเตอรี่บนมือถือ:** บน Android (และเครื่องที่ใช้แบตเตอรี่) เกมจะลดเฟรมเรตหน้าเมนูหรือลดสเกลภาพลงเมื่อเครื่องเริ่มร้อน โดยไม่ล็อกเฟรมเรตตอนเล่นจริง ทำเฟรมเรตในโหมด potato ได้ระดับ 350–400+ FPS บนมือถือรุ่นใหม่

![การทดสอบเครื่องสด 5 วินาทีใน First-Run Setup ของ TumThai!Next](img/firstrun-benchmark.jpg "การทดสอบกราฟิก 5 วินาทีใน First-Run Setup")

![ตัวอย่างการเลือกหน้าสรุปผลใน First-Run Setup](img/firstrun-results.jpg "เลือกดูตัวอย่างหน้าสรุปผลทั้ง Automatic, osu!lazer, Torii-style, osu!stable, Spotlight และ Rev 11 ได้ทันทีใน First-Run Setup")

![หน้าสรุปผลแบบ Spotlight ใน TumThai!Next](img/results-spotlight.jpg "หน้าสรุปผลแบบ Spotlight")

![หน้าสรุปผลแบบ Torii-style ใน TumThai!Next](img/results-torii.jpg "หน้าสรุปผลแบบ Torii-style (score ring)")

![หน้าสรุปผลแบบ Rev 11 ใน TumThai!Next](img/results-rev11.jpg "หน้าสรุปผลแบบ Rev 11")

## ใช้บีทแมพและสกินร่วมกับไคลเอนต์อื่น {id=sharing}

มีบีทแมพและสกินอยู่ใน `osu!lazer` ตัวหลัก หรือ fork อื่นอย่าง `osu!(tachyon)`, `Torii` หรือ `g0v0` อยู่แล้วใช่ไหม? เข้าไปที่ **Settings → Maintenance → osu!lazer & forks** เพื่อซิงก์มาใช้ได้อย่างปลอดภัยโดยไม่กระทบฐานข้อมูลของไคลเอนต์ตัวอื่น

> **อย่ากด "Change folder location" ชี้ไปที่โฟลเดอร์ของไคลเอนต์อื่นโดยตรง** เพราะ lazer แต่ละตัวและแต่ละ fork ใช้โครงสร้าง `client.realm` คนละเวอร์ชันกัน ถ้าย้ายไปใช้โฟลเดอร์เดียวกัน ฐานข้อมูลจะถูกอัปเกรดทับจนอีกตัวเปิดไม่ได้ ให้แยกโฟลเดอร์ของ TumThai ไว้ตามปกติ แล้วใช้เมนูซิงก์ **osu!lazer & forks** แทน ดูรายละเอียดที่[การแชร์บีทแมพและสกินกับ osu!lazer และ fork อื่น](/wiki/Lazer_private_server#sync)

## ถ้าเจอปัญหาใน TumThai!Next {id=troubleshooting}

เพราะ TumThai!Next อัปเดตไว บางบิลด์อาจมีอาการแปลก ๆ กับการ์ดจอหรือมือถือบางรุ่นได้ ถ้าเจอเกมแครชหรือภาพเพี้ยน ให้สลับกลับไปใช้ **TumThai** ใน Somtum Launcher (หรือที่ **Settings → General → Updates**) แล้ว[ส่งรายงานบั๊ก](/wiki/Help_centre/Reporting_a_bug)พร้อมไฟล์ log มาให้เราได้เลย

## ดูเพิ่มเติม {id=see-also}

- [เล่น osu!lazer บนเซิร์ฟเวอร์ส่วนตัว](/wiki/Lazer_private_server)
- [TumThai บนทุกแพลตฟอร์ม (macOS, iOS / iPadOS, Android, Linux)](/wiki/Lazer_private_server/Platforms)
- [osu!droid](/wiki/osu!droid)
- [รูลเซ็ตเสริม](/wiki/Custom_rulesets)
