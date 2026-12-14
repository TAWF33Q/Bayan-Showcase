<div align="center">

<img src="assets/icon.png" width="128" alt="بيان">

# بيان — منظومة أرشفة وإدارة المستندات
### Bayan — Document Archiving & Management System

**أرشيف رقمي آمن للقرارات والصادر والوارد داخل المؤسسة، يعمل من عدة أجهزة على شبكة محلية ودون إنترنت.**<br>
*A secure digital archive for an organisation's decisions, outgoing and incoming mail, used from several machines on a local network, with no internet needed.*

![Version](https://img.shields.io/badge/Version-1.1.3-A8723A?style=for-the-badge)
![Offline](https://img.shields.io/badge/Runs-Offline%20on%20LAN-17191C?style=for-the-badge)
![Arabic](https://img.shields.io/badge/Interface-Arabic%20RTL-6F4A23?style=for-the-badge)
![Dark mode](https://img.shields.io/badge/Light%20%26%20Dark-Mode-2B2F34?style=for-the-badge)

</div>

---

<p align="center"><img src="screenshots/bayan-dashboard-light.jpg" alt="بيان — لوحة التحكم" width="900"></p>

## ✨ المميزات · Features

| | |
|---|---|
| 🗂️ **أرشفة القرارات والصادر والوارد** | تسجيل كل مستند ببياناته وتصنيفه وإرفاق ملفه، في أرشيف واحد مرتّب. <br>*File every decision, outgoing and incoming letter with its details, category and attachment, in one organised archive.* |
| 🖨️ **مسح ضوئي مباشر** | مسح صفحة واحدة أو عدة صفحات من وحدة التغذية الآلية في ملف PDF واحد، من سكنر كل جهاز. <br>*Scan one page or many from the document feeder into a single PDF, from each machine's own scanner.* |
| 🖥️ **عدة أجهزة في وقت واحد** | جهاز رئيسي يحفظ كل المستندات مركزيًا، وأجهزة فرعية تعمل من المتصفح دون انتظار بعضها. <br>*One main machine stores everything centrally; workstations use the browser at the same time.* |
| 📴 **دون إنترنت** | يعمل على شبكة محلية مغلقة (Wi-Fi أو كابل)، وكل ما يحتاجه داخل حزمة التثبيت. <br>*Runs on a closed local network (Wi-Fi or cable); everything it needs ships in the installer.* |
| 🔒 **حماية واضحة** | اتصال HTTPS داخل الشبكة، وبصمة لكل ملف تكشف التلف أو العبث وتنبّه عند رفع ملف مكرر. <br>*HTTPS inside the network, and a fingerprint on every file that detects damage or tampering and flags duplicates.* |
| 👥 **أربعة أدوار** | مالك النظام، مدير النظام، مدخل البيانات، مستخدم عرض، والصلاحيات يتحقق منها الخادم نفسه. <br>*Owner, administrator, data entry and viewer, with permissions enforced by the server itself.* |
| 📜 **سجل عمليات كامل** | من فعل ماذا ومتى ومن أي جهاز، مع القيم قبل التعديل وبعده. <br>*Who did what, when and from which machine, with values before and after each edit.* |
| 📊 **تقارير وتنبيهات** | تصدير نتائج البحث، وإحصائية حسب النوع والسنة، ونشاط المستخدمين، وتنبيهات إدارية في لوحة التحكم. <br>*Search export, statistics by type and year, user activity, and admin alerts on the dashboard.* |
| 💾 **نسخ احتياطي يومي** | نسخة تلقائية كل يوم مع الاحتفاظ بآخر 14 نسخة، ونسخ يدوي واستعادة. <br>*An automatic daily backup keeping the last 14, plus manual backup and restore.* |
| 🌙 **وضع ليلي** | هوية فحمية ونحاسية بوضعين نهاري وليلي. <br>*A charcoal-and-copper identity in light and dark modes.* |
| 🏛️ **هوية كل جهة** | اسم المؤسسة وشعارها يُضبطان من داخل المنظومة، وكل عميل له قاعدة بيانات مستقلة. <br>*Each client's name and logo are set inside the app, with its own separate database.* |

## 📸 لقطات · Screenshots

<table>
<tr>
<td width="50%"><img src="screenshots/bayan-login-light.jpg" alt="شاشة الدخول"><br><sub>شاشة الدخول · <i>Sign-in</i></sub></td>
<td width="50%"><img src="screenshots/bayan-login-dark.jpg" alt="شاشة الدخول بالوضع الليلي"><br><sub>الدخول بالوضع الليلي · <i>Sign-in, dark mode</i></sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/bayan-dashboard-dark.jpg" alt="لوحة التحكم بالوضع الليلي"><br><sub>لوحة التحكم بالوضع الليلي · <i>Dashboard, dark mode</i></sub></td>
<td width="50%"><img src="screenshots/bayan-roles.jpg" alt="المستخدمون والأدوار"><br><sub>المستخدمون والأدوار · <i>Users &amp; roles</i></sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/bayan-installer.jpg" alt="المثبّت"><br><sub>المثبّت · <i>Installer</i></sub></td>
<td width="50%"><img src="screenshots/bayan-update.jpg" alt="تحديث نسخة مثبّتة"><br><sub>التحديث مع الحفاظ على البيانات · <i>Update, keeping all data</i></sub></td>
</tr>
</table>

<p align="center"><img src="screenshots/bayan-about.jpg" alt="حول بيان" width="340"><br><sub>حول بيان · <i>About Bayan</i></sub></p>

<sub>اللقطات من نسخة تجريبية بقاعدة بيانات فارغة. · <i>Screenshots are from a test install with an empty database.</i></sub>

## 🧰 بُنيت بـ · Built with

`Next.js` · `React` · `TypeScript` · `Prisma` · `SQL Server`

## 🚀 طلب نسخة · Get Bayan

تُركَّب بيان لكل جهة على جهاز داخلي في شبكتها، بقاعدة بيانات نظيفة خاصة بها، ويُنشئ صاحب النسخة حسابه بنفسه عند التثبيت. لا توجد أي كلمات مرور افتراضية، والتحديثات تحافظ على كل البيانات.<br>
*Installed per organisation on an internal machine, with its own clean database. The owner creates their own account during setup. There are no default passwords, and updates keep all data.*

لطلب عرض تجريبي: [واتساب](https://wa.me/218922925816) · [DesignStore](https://tawf33q.github.io/design-store/)

---

<div align="center">

**تصميم وتنفيذ DesignStore · من الفكرة إلى التطبيق**<br>
*Designed & developed by DesignStore · From idea to app*

جميع الحقوق محفوظة لـ DesignStore © 2026 · [LICENSE](LICENSE.txt) · [TAWFEEQ](https://github.com/TAWF33Q)

</div>
