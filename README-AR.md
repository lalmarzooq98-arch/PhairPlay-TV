# PhairPlay-TV (النسخة العربية RTL)

تطبيق مستقبل للبث وعكس الشاشة على تلفزيونات **Android TV / Google TV / Fire TV** — بدون إعلانات، بدون حساب، بدون إنترنت خارجي، ومفتوح المصدر برخصة **Apache 2.0**.

> **ملاحظة:** هذا المشروع مبني على [mazer666/PhairPlay](https://github.com/mazer666/PhairPlay) مع إضافة واجهة عربية كاملة (`RTL`) وسير عمل GitHub Actions لبناء ملفات APK الجاهزة لتطبيق **Downloader**.

---

## 1. ماذا يدعم؟

| الجهاز | البروتوكول | الشبكة | ملاحظة |
|---|---|---|---|
| **iPhone / iPad / Mac** | AirPlay 2 | **Wi-Fi أو Ethernet** | من مركز التحكم → Screen Mirroring (بدون تطبيق على الجوال) |
| **Android (Samsung / Xiaomi / إلخ)** | Miracast | Wi-Fi Direct فقط | يتطلب دعم Wi-Fi Direct في التلفاز وإذن الأجهزة القريبة |
| **Android / Windows** | DLNA / UPnP | **Wi-Fi أو Ethernet** | عبر VLC أو BubbleUPnP أو Smart View لبث الفيديو/الصوت/الصور |
| **Android (تلفاز Google TV)** | Google Cast | **Wi-Fi أو Ethernet** | مدمج في أغلب تلفزيونات Google TV، والتطبيق يحتوي على بنية Cast Connect |

### قيود تقنية صريحة
- تطبيقات **DRM** (مثل Netflix وDisney+ وApple TV+) تظهر شاشة سوداء بسبب حماية FairPlay من Apple.
- **Miracast** لا يعمل عبر كيبل Ethernet وحده لأنه يعتمد على Wi-Fi Direct.
- إذا أردت نشر النسخة رسمياً على Google Play لـ Google Cast، ستحتاج تسجيل `CAST_APP_ID` خاص بك.

---

## 2. التثبيت على التلفاز عبر تطبيق Downloader

1. افتح صفحة **Releases** في هذا المستودع على GitHub وحمّل أو انسخ رابط ملف APK المناسب:
   - **`PhairPlay-GoogleTV.apk`**: لتلفزيونات Android TV / Google TV (**Android 10 فأحدث**).
   - **`PhairPlay-FireTV.apk`**: للتلفزيونات الأقدم أو Fire TV (**Android 7.1 فأحدث**).
2. *(اختياري)* حوّل الرابط المباشر إلى كود أرقام قصير عبر موقع `aftv.news` لتسهيل كتابته بالريموت.
3. على التلفاز: افتح تطبيق **Downloader** ← أدخل الرابط المباشر (أو الكود المختصر) ← اضغط **Go** ← ثبّت الـ APK (اسمح بالتثبيت من مصادر غير معروفة عند الطلب).
4. افتح **PhairPlay** مرة واحدة على التلفاز ليعمل تلقائياً عند التشغيل (يمكنك تفعيل **التشغيل التلقائي** و**رمز PIN** من الإعدادات).

---

## 3. طريقة الاستخدام

- **من iPhone:** تأكد أن الجوال والتلفاز على نفس الشبكة (سواء التلفاز Wi-Fi أو كيبل Ethernet) ← اسحب مركز التحكم ← **Screen Mirroring** ← اختر اسم التلفاز.
- **من Android (عبر Wi-Fi):** فعّل **Miracast** من إعدادات التطبيق ← افتح البث اللاسلكي/Smart View في الجوال.
- **من Android (فيديو/صور عبر Wi-Fi أو Ethernet):** استخدم **BubbleUPnP** أو **VLC** ← اختر اسم التلفاز كـ Renderer.
- **إيقاف البث:** اضغط زر **Back** في ريموت التلفاز.

---

## 4. البناء التلقائي للـ APK (GitHub Actions)

المستودع يحتوي على workflow جاهز في `.github/workflows/release-apk.yml` يعمل على `ubuntu-latest`:
- يفحص اكتمال الترجمة العربية (`check-i18n-completeness.sh --require ar`).
- يبني ملفّي APK (`googletv` و`firetv`) مع مكتبة `libplayfair.so` لجميع معالجات ARM وx86.
- ينشر الملفات تلقائياً في **Artifacts**، وعند عمل Tag بصيغة `v*` (مثل `v1.0.0-ar`) ينشرها في **GitHub Releases** برابط تحميل مباشر لتطبيق Downloader.
- *(اختياري لتوقيع Release رسمي)*: أضف الأسرار `KEYSTORE_BASE64` و`KEYSTORE_PASSWORD` و`KEY_ALIAS` و`KEY_PASSWORD` في إعدادات المستودع على GitHub.
