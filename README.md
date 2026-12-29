# نور الإيمان | Noor Al-Iman

تطبيق مصحف أندرويد يعمل دون اتصال ودون صوتيات: 114 سورة و6,236 آية، بالرسم العثماني، رواية حفص عن عاصم. يضم البحث وفهرس السور ومتابعة آخر موضع قراءة وحفظ المواضع وتكبير خط القراءة، وزر «التحقق من التحديثات» داخل التطبيق.

Offline Quran Android app (Hafs narration, Uthmani script): 114 surahs and 6,236 ayahs, with search, bookmarks, resume reading, font-size controls, and in-app updates served directly from this repository's files.

## التحديث داخل التطبيق | In-app updates

يفحص التطبيق ملف `update.json` في هذا المستودع، فإذا وجد إصدارًا أحدث نزّل ملف APK المشفّر base64 من مجلد `releases/`، وتحقق من بصمته SHA-256 ومن حزمته وإصداره، ثم فتح مثبّت أندرويد. لا حاجة إلى GitHub Release أو سير عمل Actions. لنشر تحديث لاحق: ارفع ملف `.apk.b64` و`.sha256` الجديدين أولًا، ثم حدّث `update.json` أخيرًا.

The app checks `update.json` in this repository; when a newer version exists it downloads the base64-encoded APK from `releases/`, verifies its SHA-256, package and version, then opens the Android installer. No GitHub Release or Actions workflow is needed. To publish a later update, upload the new `.apk.b64` and `.sha256` first, then update `update.json` last.

- الإصدار الحالي | Current version: 1.3.3 (versionCode 7)
- الحزمة | Package: `com.nooraliman.quran`
- SHA-256 لملف `noor_aliman_quran_v1.3.3.apk`: `181c4ec597857e22b242a1e42a1c4aa069f0eeea881fa35f3635a9ff43e42ca7`
- بيانات التحديث | Update metadata: https://raw.githubusercontent.com/m21510729-cell/Noor-Aleman/main/update.json

## مصدر نص المصحف | Quran text source

نص المصحف من مشروع Tanzil (النص العثماني): https://tanzil.net — Tanzil Quran Text (Uthmani), Copyright (C) 2007-2026 Tanzil Project, License: Creative Commons Attribution 3.0. يُنشر النص حرفيًا دون تغيير، وتفاصيل الترخيص داخل التطبيق في ملف LICENSES.txt.
