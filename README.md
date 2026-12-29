# نور الإيمان | Noor Al-Iman

منصة إسلامية متكاملة لأندرويد تعمل دون اتصال في وظائفها الأساسية، بهوية زمردية وذهبية: المصحف كاملًا كمصحف مطبوع 604 صفحات بترقيم مصحف المدينة (114 سورة و6,236 آية، الرسم العثماني، رواية حفص) يُقلَّب صفحة صفحة بالسحب واللمس في وضع ملء شاشة غامر فائق الوضوح (تختفي أشرطة النظام وأدوات التطبيق، والصفحة تملأ الشاشة كلها بأكبر خط ممكن، ولمس المنتصف يُظهر أدوات عائمة، مع سطوع قراءة اختياري)، بفهارس السور والأجزاء والأحزاب والأرباع والصفحات، والبحث في الآيات يفتح صفحتها، ومتابعة آخر صفحة وموضع، ومحفوظات وملاحظات على الآيات، وبخط حفص العثماني من مجمع الملك فهد لطباعة المصحف الشريف، وتلوين تجويد كامل بألوان مصحف دار المعرفة الملوّن مع دليل ألوان (اختياري الإيقاف)، ووضع ليلي ورقي، والتفسير الميسر كاملًا لكل آية، والقرآن صوتيًا بستة قراء بثًّا عند الطلب مع تنزيل اختياري، ومواقيت الصلاة والقبلة وتنبيهات الأذان محسوبة داخل الجهاز، ووضع رمضان، والأذكار من «حصن المسلم» والمسبحة، ومكتبة حديث وسيرة وقصص أنبياء، والحفظ والمراجعة، و«ختمتي»، والمناسبات الهجرية، وودجت شاشة رئيسية، ونسخ احتياطي واستعادة، وتحديث من داخل التطبيق.

An offline-first Islamic Android platform: the full Quran as a printed 604-page Madinah mushaf (Hafs, Uthmani script) flipped page by page in an immersive ultra-clear fullscreen reader (system bars and app chrome hidden, the page fills the whole display at the largest fitting font size, centre tap reveals floating tools, optional reader brightness), in the KFGQPC Uthmanic Hafs font with full Dar al-Maarifa-style tajweed colouring and a colour legend (can be switched off), surah/juz/hizb/quarter/page indexes and ayah search opening the right page and the complete Tafsir al-Muyassar, full-Quran audio by six reciters streamed on demand with optional downloads, on-device prayer times with qibla compass and adhan notifications, a Ramadan mode, adhkar and tasbih, a hadith/seerah/prophets library, memorization tools, a khatma planner, Hijri occasions, a home-screen widget, backup/restore, and in-app updates served directly from this repository's files.

## التحديث داخل التطبيق | In-app updates

يفحص التطبيق ملف `update.json` في هذا المستودع، فإذا وجد إصدارًا أحدث نزّل ملف APK المشفّر base64 من مجلد `releases/`، وتحقق من بصمته SHA-256 ومن حزمته وإصداره، ثم فتح مثبّت أندرويد. لا حاجة إلى GitHub Release أو سير عمل Actions. لنشر تحديث لاحق: ارفع ملف `.apk.b64` و`.sha256` الجديدين أولًا، ثم حدّث `update.json` أخيرًا.

The app checks `update.json` in this repository; when a newer version exists it downloads the base64-encoded APK from `releases/`, verifies its SHA-256, package and version, then opens the Android installer. No GitHub Release or Actions workflow is needed. To publish a later update, upload the new `.apk.b64` and `.sha256` first, then update `update.json` last.

- الإصدار الحالي | Current version: 2.2.0 (versionCode 11)
- الحزمة | Package: `com.nooraliman.quran`
- SHA-256 لملف `noor_aliman_quran_v2.2.0.apk`: `b213cefe4995ce106edd56f58173161b0ab8a6dd2596578309e5864f992ff561`
- بيانات التحديث | Update metadata: https://raw.githubusercontent.com/m21510729-cell/Noor-Aleman/main/update.json

## مصادر المحتوى | Content sources

- نص المصحف من مشروع Tanzil (النص العثماني): https://tanzil.net — Tanzil Quran Text (Uthmani), Copyright (C) 2007-2026 Tanzil Project, License: Creative Commons Attribution 3.0. يُنشر النص حرفيًا دون تغيير.
- حدود صفحات مصحف المدينة (604) والأجزاء والأحزاب والأرباع ومواضع السجدات من بيانات Tanzil Quran Metadata v1.0 (CC BY): https://tanzil.net/docs/quran_metadata
- خط المصحف: خط حفص العثماني من مجمع الملك فهد لطباعة المصحف الشريف (KFGQPC Uthmanic Hafs)، مضمّن دون تعديل بترخيصه الحر للاستخدام والتوزيع دون بيع أو تعديل.
- تلوين التجويد: مواضع الأحكام مولّدة بمحرك وقواعد مشروع quran.ws (MIT / CC BY 4.0) بألوان مصحف دار المعرفة الملوّن: https://github.com/quran-ws/quran-tajweed
- التفسير الميسر — الناشر: مجمع الملك فهد لطباعة المصحف الشريف بالمدينة المنورة — المصدر: موسوعة القرآن الكريم QuranEnc.com — الإصدار 1.0.1. يُعاد نشره دون تعديل وفق شروط QuranEnc.
- التسجيلات الصوتية تُبث من MP3 Quran: https://mp3quran.net — لا تُضمَّن ملفات الصوت في التطبيق ولا في هذا المستودع.
- الأذكار من «حصن المسلم» للشيخ سعيد بن علي بن وهف القحطاني عبر بيانات Adhkar-json المفتوحة: https://github.com/rn0x/Adhkar-json
- الأحاديث المنتقاة من مشروع fawazahmed0/hadith-api (The Unlicense): https://github.com/fawazahmed0/hadith-api — والسيرة والقصص صياغة أصلية مستندة إلى القرآن وكتب التراث.
- مواقيت الصلاة تُحسب فلكيًا داخل الجهاز؛ قد تختلف دقيقة أو دقيقتين عن الجدول الرسمي المحلي.
- التقويم الهجري والمناسبات بحساب أم القرى؛ المواعيد تقديرية وقد تختلف يومًا بحسب رؤية الهلال والإعلان الرسمي.
- تفاصيل التراخيص داخل التطبيق في ملف LICENSES.txt.
