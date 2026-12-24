# เล่น osu!lazer บนเซิร์ฟเวอร์ส่วนตัว

somtum.fun เป็นเซิร์ฟเวอร์ osu! ส่วนตัวที่เล่นฟรีและรองรับ lazer เต็มรูปแบบ เปิดรับผู้เล่นจากทั่วโลก คุณเล่น lazer ที่นี่ด้วย **TumThai** หรือ **TumThai!Next** ซึ่งเป็น osu!lazer เวอร์ชันของเรา และคะแนนจาก lazer จะอยู่บนลีดเดอร์บอร์ดเดียวกับ [Somtum Client](/wiki/Stable_client) (`osu!(stable)`) และ[ไคลเอนต์รุ่นเก่าปี 2008–2015](/wiki/Old_clients)

## มีอะไรใช้งานได้บ้าง {id=what-works}

- **เล่นแรงก์ ได้ pp พร้อมตัวคำนวณ pp ในหน้าเลือกเพลง:** คะแนน lazer ได้ pp จากระบบคำนวณคะแนนของ osu! เอง เหมือนบน osu.ppy.sh (รวมถึงม็อด Classic `CL`) และในหน้าเลือกเพลงมีป้ายบอกค่า `[pp]` ข้างระดับดาว พร้อมการ์ด **pp calculator** ให้ลองปรับความแม่นยำและจำนวน miss ในแท็บ **Details** ได้ทันที ดู [Performance points](/wiki/Performance_points)
- **มัลติเพลเยอร์ ดูคนอื่นเล่น (spectate) และแชท** ร่วมกับผู้เล่นทุกคนบนเซิร์ฟเวอร์ รวมถึงดูคนเล่น `osu!(stable)` จากใน TumThai (**Settings → Online → Show osu!(stable) players**) และดูกลับกันได้ด้วย *(หมายเหตุ: การดูผู้เล่น `osu!(stable)` จากฝั่ง lazer ใช้ได้เฉพาะบนเซิร์ฟเวอร์ที่ใช้ TomYum เช่น somtum.fun เท่านั้น)*
- **รีเพลย์** ทั้งบนหน้าเว็บและในเกม พร้อมหน้าสรุปผลแบบ **Spotlight**, **Torii-style**, **Rev 11** และ **`osu!stable`** รวมถึง**ธีมหน้าตา osu!(stable)** ซึ่งเลือกดูตัวอย่างและตั้งค่าได้ตั้งแต่หน้า **First-Run Setup** (หรือเปิดใหม่ได้ทุกเมื่อที่ **Settings → General → Run setup wizard…**)
- **Relax และ Autopilot** มี pp และตารางอันดับแยกของตัวเอง ดู [Relax และ Autopilot](/wiki/Relax_and_Autopilot)
- **[osu!droid](/wiki/osu!droid)** (`DR`) โหมดจอสัมผัสแบบคิดอันดับสำหรับมือถือและแท็บเล็ต พร้อมลีดเดอร์บอร์ดและอันดับแยก
- **[รูลเซ็ตเสริม](/wiki/Custom_rulesets)** เช่น sentakki, Tau, Rush!, keybosu! และ osu!space พร้อมระดับดาวและ pp จาก [Pla-ra](https://github.com/somtum-fun/plara)
- **[ภารกิจรายวัน (Daily challenge)](/wiki/Daily_challenge)**

![Settings -> Online -> Show osu!(stable) players (experimental) ใน TumThai!Next](img/stable-spectate-setting.jpg "เปิด Show osu!(stable) players ใน Settings → Online เพื่อดูรายชื่อและกด spectate ผู้เล่นฝั่ง stable จากใน TumThai (เฉพาะเซิร์ฟเวอร์ที่ใช้ TomYum)")

## เริ่มต้นใช้งาน {id=getting-started}

1. ดาวน์โหลด **TumThai** หรือ **TumThai!Next** จาก[หน้าดาวน์โหลด](/home/download) (มีทั้ง Windows, Linux, macOS, Android และไฟล์ `.ipa` ของ **TumThai** สำหรับ iOS / iPadOS) บน Windows และ Linux ใช้ **Somtum Launcher** ติดตั้งและอัปเดตให้ได้เลย ส่วนบน macOS ดู[วิธีแก้คำเตือนกักกันแอป (workaround) ตอนเปิดครั้งแรก](/wiki/Lazer_private_server/Platforms#macos) และบน iPhone / iPad ดู[วิธี sideload บน iOS และ iPadOS](/wiki/Lazer_private_server/Platforms#ios)
2. เปิด TumThai แล้วสมัครบัญชีในตัวเกม (ไม่ใช่บนหน้าเว็บ) หรือล็อกอินถ้ามีบัญชีอยู่แล้ว ถ้าสมัครไม่ผ่าน ดูวิธีแก้ที่[สมัครบัญชีไม่ได้?](/wiki/Help_centre#registration)
3. เริ่มเล่นได้เลย TumThai จะอัปเดตตัวเองเมื่อมีเวอร์ชันใหม่

ย้ายมาจาก `osu!(stable)`? ดู [Upgrading to lazer](/wiki/Help_centre/Upgrading_to_lazer) แต่ถ้าเล่น `osu!lazer` หรือ fork อื่นอยู่แล้ว อ่านหัวข้อถัดไปก่อนเปลี่ยนโฟลเดอร์เก็บข้อมูล!

## แชร์บีทแมพและสกินกับ `osu!lazer` และ fork อื่น {id=sync}

ถ้าในเครื่องของคุณมี **`osu!lazer`** ตัวหลัก หรือ fork สาย lazer อย่าง **`Morasooma`**, **`osu!(tachyon)`**, **`Torii`** หรือ **`g0v0`** (รวมถึงแบบ Flatpak/Snap บน Linux หรือโฟลเดอร์ที่คุณตั้งไว้เอง) TumThai สามารถซิงก์บีทแมพ สกิน และคอลเลกชันมาใช้ได้โดยตรง

เข้าไปที่ **Settings → Maintenance → osu!lazer & forks** (หรือเลือก **Share with osu!lazer or forks** ตอนตั้งค่าครั้งแรก) ถ้ามีไคลเอนต์ lazer หลายตัวในเครื่อง สามารถกดเลือกจากเมนูตัวเลือกได้เลยว่าจะซิงก์จากตัวไหน แม้ fork นั้นจะใช้ฐานข้อมูล Realm เวอร์ชันใหม่กว่าหรือดัดแปลงโครงสร้างไว้ก็ตาม

![การแชร์บีทแมพและสกินกับ g0v0 ในหน้า First-Run Setup](img/firstrun-lazer-share.jpg "ตรวจหาไคลเอนต์ osu!lazer และ fork อื่นอัตโนมัติใน First-Run Setup")

### ทำไมต้องใช้การซิงก์ — ห้ามใช้ "Change folder location" ชี้โฟลเดอร์เดียวกัน {id=sync-vs-folder}

- **การซิงก์ (`osu!lazer & forks` — วิธีที่ถูกต้อง):** TumThai จะทำหน้าที่เพียง*อ่าน*ฐานข้อมูลและไฟล์จากโฟลเดอร์ `files/` ของไคลเอนต์ต้นทาง โดยไม่แก้ไขไฟล์ `client.realm` ของอีกฝั่งเลย ไคลเอนต์ทั้งสองตัวจึงปลอดภัย แยกจากกันชัดเจน และอัปเดตตามรอบของตัวเองได้ตามปกติ
- **การกด "Change folder location" ชี้ไปที่โฟลเดอร์ของ `osu!lazer` หรือ fork อื่น (ห้ามทำเด็ดขาด):** การใช้โฟลเดอร์ข้อมูลสดร่วมกันระหว่างไคลเอนต์ lazer คนละตัว**ทำให้ฐานข้อมูลพังหรือเปิดเข้าไม่ได้** เพราะแต่ละไคลเอนต์จะแปลงโครงสร้าง `client.realm` ไปเป็นเวอร์ชันของตัวเองแบบย้อนกลับไม่ได้ (เช่น พอสลับเปิดระหว่าง Tachyon, Torii กับ lazer ตัวหลัก ไคลเอนต์อีกตัวจะอ่านไฟล์ `client.realm` ไม่ได้หรือแมพหาย) ด้วยเหตุนี้ TumThai จึงไม่อนุญาตให้ตั้งโฟลเดอร์ของ `osu!lazer` หรือ fork อื่นเป็นโฟลเดอร์หลักของตัวเอง ให้แยกโฟลเดอร์ของ TumThai ไว้ตามเดิมแล้วใช้เมนูซิงก์ **osu!lazer & forks** แทน!

## ทำไมต้องใช้ TumThai แทน osu!lazer ตัวหลัก? {id=why-tumthai}

`osu!lazer` ทางการเชื่อมต่อได้เฉพาะ `osu.ppy.sh` เท่านั้น ส่วน TumThai (รวมถึงไคลเอนต์พาร์ทเนอร์ที่รองรับ somtum.fun ในตัวอย่าง **Morasooma** สำหรับโหมดมาตรฐาน + Relax/Autopilot) ตั้งค่ามาสำหรับ somtum.fun และยืนยันผ่านระบบกันโกงแบบสตรีมเข้าหน่วยความจำเพื่อให้ส่งคะแนนได้ โดยรูลเซ็ตเสริมและโหมด `osu!droid` (`DR`) จะเล่นได้เฉพาะใน TumThai และ TumThai!Next เท่านั้น คุณยังชี้ไคลเอนต์ lazer ตัวอื่นมาเพื่อแชทหรือเล่นมัลติเพลเยอร์ได้ (ดู[การเชื่อมต่อด้วยไคลเอนต์ lazer ตัวอื่น](/wiki/FAQ#other-lazer-clients)) แต่คะแนนจะไม่ถูกส่ง

TumThai มีสองสายอัปเดต: **TumThai** (สายหลักที่นิ่ง อัปเดตตาม lazer ทางการบน `.NET 10`) และ **TumThai!Next** (ตามโค้ดล่าสุดของ lazer บน `.NET 11` พร้อมพรีเซ็ตประสิทธิภาพ ทดสอบเครื่อง 5 วินาที ปรับสเกลภาพ และจัดการความร้อนบนมือถือ) ดูตารางเปรียบเทียบได้ที่หน้า [TumThai และ TumThai!Next](/wiki/TumThai_and_TumThai!Next)

## การเชื่อมต่อ TumThai ไปยังเซิร์ฟเวอร์ส่วนตัวอื่น {id=external-server}

ถ้าคุณเปิดเซิร์ฟเวอร์ [TomYum](https://github.com/somtum-fun/TomYum-OSS) เอง หรืออยากลองเชื่อมต่อเซิร์ฟเวอร์ส่วนตัวของ `osu!lazer` ที่อื่น ให้เปิด **Settings → Server → Connection** ติ๊กเปิด **Enable connecting external server (non-somtum.fun)** แล้วบันทึกโปรไฟล์เซิร์ฟเวอร์ไว้ได้เลย (`osu.ppy.sh` จะยังถูกบล็อกไว้) และสลับกลับมาเป็น `Default (somtum.fun)` ได้ทุกเมื่อ

> **ข้อควรทราบเมื่อเล่นบนเซิร์ฟเวอร์ส่วนตัวอื่น:** การล็อกอินเข้าเซิร์ฟเวอร์ส่วนตัวอื่น (เช่น `g0v0`, `Torii` และอื่น ๆ) ผ่าน TumThai อาจทำให้ส่งคะแนนไม่ได้ หรือไม่มีฟีเจอร์เฉพาะของเซิร์ฟเวอร์นั้น เพราะแต่ละเซิร์ฟเวอร์มีข้อกำหนดด้านไคลเอนต์และระบบกันโกงไม่เหมือนกัน ถ้าต้องการเล่นแบบส่งคะแนนบนเซิร์ฟเวอร์อื่น แนะนำให้ดูไคลเอนต์ของเซิร์ฟเวอร์นั้นจากหน้าเว็บไซต์ของเขาโดยตรง นอกจากนี้ฟีเจอร์ **Show osu!(stable) players** จะใช้งานได้เฉพาะกับเซิร์ฟเวอร์ที่ใช้ TomYum เช่น somtum.fun เท่านั้น

![Settings -> Server -> Connection -> Enable connecting external server ใน TumThai!Next](img/external-server-profile.jpg "การเพิ่มโปรไฟล์เซิร์ฟเวอร์ส่วนตัวภายนอกใน Settings → Server → Connection")

## เพิ่มเติม {id=more}

- [TumThai และ TumThai!Next](/wiki/TumThai_and_TumThai!Next)
- [TumThai บนทุกแพลตฟอร์ม (macOS, iOS / iPadOS, Android, Linux)](/wiki/Lazer_private_server/Platforms)
- [osu!droid](/wiki/osu!droid)
- [รูลเซ็ตเสริม](/wiki/Custom_rulesets)
- [เครื่องมือเสริม (tosu สำหรับทำสตรีม)](/wiki/Tools)
- [FAQ](/wiki/FAQ)
- [Discord ของเรา](https://discord.gg/U6Ztb3mRyz)

somtum.fun เป็นเซิร์ฟเวอร์ที่แฟน ๆ ดูแลกันเอง ไม่มีส่วนเกี่ยวข้องกับ ppy Pty Ltd
