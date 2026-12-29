# نور الإيمان | Noor Al-Iman

منصة إسلامية لأندرويد تعمل دون اتصال في وظائفها الأساسية: المصحف كاملًا (114 سورة و6,236 آية، الرسم العثماني، رواية حفص عن عاصم) بالسور والأجزاء مع البحث ومتابعة آخر موضع والمحفوظات والوضع الليلي، والقرآن صوتيًا كاملًا بستة قراء (عبدالباسط عبدالصمد مرتلًا ومجوّدًا، محمد جبريل، ماهر المعيقلي، محمد صديق المنشاوي، فارس عباد، خالد الجليل) بثًّا عند الطلب من mp3quran.net مع تنزيل اختياري للاستماع دون اتصال، والأذكار والأدعية من «حصن المسلم»، والمسبحة الإلكترونية، و«ختمتي» لتخطيط الورد اليومي وتتبع التقدم، والمناسبات الإسلامية والتقويم الهجري بحساب أم القرى، وزر «التحقق من التحديثات» داخل التطبيق.

An offline-first Islamic Android platform: the full Quran (Hafs, Uthmani script) by surah and juz with search, bookmarks, resume reading and night mode; full-Quran audio by six reciters streamed on demand from mp3quran.net with optional downloads; adhkar and duas from Hisn al-Muslim; a tasbih counter; a khatma planner; Hijri occasions (Umalqura calculation); and in-app updates served directly from this repository's files.

## التحديث داخل التطبيق | In-app updates

يفحص التطبيق ملف `update.json` في هذا المستودع، فإذا وجد إصدارًا أحدث نزّل ملف APK المشفّر base64 من مجلد `releases/`، وتحقق من بصمته SHA-256 ومن حزمته وإصداره، ثم فتح مثبّت أندرويد. لا حاجة إلى GitHub Release أو سير عمل Actions. لنشر تحديث لاحق: ارفع ملف `.apk.b64` و`.sha256` الجديدين أولًا، ثم حدّث `update.json` أخيرًا.

The app checks `update.json` in this repository; when a newer version exists it downloads the base64-encoded APK from `releases/`, verifies its SHA-256, package and version, then opens the Android installer. No GitHub Release or Actions workflow is needed. To publish a later update, upload the new `.apk.b64` and `.sha256` first, then update `update.json` last.

- الإصدار الحالي | Current version: 1.4.0 (versionCode 8)
- الحزمة | Package: `com.nooraliman.quran`
- SHA-256 لملف `noor_aliman_quran_v1.4.0.apk`: `5649516d9030946f1a58a4969b611ce5a03562c866ba19f68af4ceaa77ae6217`
- بيانات التحديث | Update metadata: https://raw.githubusercontent.com/m21510729-cell/Noor-Aleman/main/update.json

## مصادر المحتوى | Content sources

- نص المصحف من مشروع Tanzil (النص العثماني): https://tanzil.net — Tanzil Quran Text (Uthmani), Copyright (C) 2007-2026 Tanzil Project, License: Creative Commons Attribution 3.0. يُنشر النص حرفيًا دون تغيير.
- التسجيلات الصوتية تُبث من MP3 Quran: https://mp3quran.net — لا تُضمَّن ملفات الصوت في التطبيق ولا في هذا المستودع.
- الأذكار من «حصن المسلم» للشيخ سعيد بن علي بن وهف القحطاني عبر بيانات Adhkar-json المفتوحة: https://github.com/rn0x/Adhkar-json
- التقويم الهجري والمناسبات بحساب أم القرى؛ المواعيد تقديرية وقد تختلف يومًا بحسب رؤية الهلال والإعلان الرسمي.
- تفاصيل التراخيص داخل التطبيق في ملف LICENSES.txt.
