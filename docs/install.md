# Install VAS / تثبيت VAS

[English](#english) · [العربية](#العربية)

## English

**You need** Windows 10 or 11 (64-bit), a graphics card (NVIDIA with 8 GB or more for everything; other cards run chat, scripts and video making, see the table in the README), and 31 GB of free space for the needed parts. With every optional part, plan for 80 GB.

1. **Download** `VAS_Setup.exe` from the Releases page.
2. **Check the file** (recommended). Open PowerShell in the download folder, run the line below, and compare the result with the SHA-256 in the release notes.

   ```powershell
   Get-FileHash .\VAS_Setup.exe -Algorithm SHA256
   ```

3. **Run it.** The file is not signed, so Windows may show "Windows protected your PC". Press **More info**, then **Run anyway**, only when the SHA-256 matched.
4. **Choose the folder.** Everything VAS downloads and creates goes into it. The next page shows how much is downloaded and how much space it takes: 16.5 GB and 20.6 GB for the needed parts, 62.6 GB and 70.2 GB for everything.
5. **Setup Wizard.** On the first start VAS shows your PC and every part with its size and licence. Everything your graphics card can run is already chosen. Press **Download and install**. You can press **Pause** and continue later.

   ![Setup Wizard](images/setup_en.png)

6. **Make a first video.** Open **New Video**, write one sentence, and press **Make the whole video**. To read the script first, press **Next: Script**.

   ![New Video](images/new_video_en.png)

**Something is missing or broken?** Settings > About > **Check VAS now** finds missing parts and downloads them again.

**Remove VAS:** Settings > About > **Uninstall VAS**, or Windows Settings > Installed apps. The list of what is deleted is shown first. Your videos in the output folder are deleted too, so copy them before.

## العربية

<div dir="rtl">

**تحتاج إلى** ويندوز 10 أو 11 (‏64 بت)، وكرت شاشة (NVIDIA بذاكرة 8 جيجابايت أو أكثر لكل شيء، والكروت الأخرى تشغّل المحادثة والسكربتات وإنشاء الفيديو، انظر الجدول في README)، و31 جيجابايت من المساحة الخالية للأجزاء الضرورية. مع كل الأجزاء الاختيارية احسب 80 جيجابايت.

1. **نزّل** ملف `VAS_Setup.exe` من صفحة Releases.
2. **تحقق من الملف** (يُفضّل). افتح PowerShell في مجلد التنزيل، وشغّل السطر التالي، وقارن النتيجة بقيمة SHA-256 المكتوبة في ملاحظات الإصدار.

   ```powershell
   Get-FileHash .\VAS_Setup.exe -Algorithm SHA256
   ```

3. **شغّله.** الملف غير موقّع رقميًا، لذلك قد يعرض ويندوز رسالة تحذير. اضغط **More info** ثم **Run anyway** فقط إذا تطابقت قيمة SHA-256.
4. **اختر المجلد.** كل ما ينزّله VAS أو ينشئه يُحفظ فيه. تعرض الصفحة التالية حجم التنزيل والمساحة المطلوبة: 16.5 و20.6 جيجابايت للأجزاء الضرورية، و62.6 و70.2 جيجابايت لكل شيء.
5. **معالج الإعداد.** عند أول تشغيل يعرض VAS مواصفات جهازك وكل جزء مع حجمه وترخيصه. كل ما يستطيع كرت الشاشة تشغيله محدد مسبقًا. اضغط زر التنزيل والتثبيت. يمكنك الإيقاف المؤقت والمتابعة لاحقًا.

   ![معالج الإعداد](images/setup_ar.png)

6. **أول فيديو.** افتح **فيديو جديد** واكتب جملة واحدة ثم اضغط زر إنشاء الفيديو كاملًا. لقراءة السكربت أولًا، انتقل إلى خطوة السكربت.

   ![فيديو جديد](images/new_video_ar.png)

**شيء ناقص أو لا يعمل؟** من الإعدادات > حول البرنامج، زر فحص VAS يجد الأجزاء الناقصة وينزّلها من جديد.

**إزالة VAS:** من الإعدادات > حول البرنامج، أو من التطبيقات المثبّتة في ويندوز. تظهر لك أولًا قائمة ما سيُحذف. تُحذف أيضًا فيديوهاتك في مجلد المخرجات، فانسخها قبل ذلك.

</div>
