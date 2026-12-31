# تقرير بناء تطبيق نوفا سوفت — 1.0.0 (حقيقية)

## التطبيق
- **الاسم:** نوفا سوفت Nova Soft
- **الحزمة:** `com.abdelrhman.novasoft`
- **النسخة:** 1.0.0 (كود 1)
- **النوع:** WebView يفتح صفحة متجر الشركة المنشورة
  `https://muse.ai/s/nova-soft-np76xooxej2xtxt/NhJU_k2NvwbV1wQD6We3C3YrNEbCIflOZB3fxtyQ6cw`
- **المشروع:** `workspace/novasoft-app/` — بناء يدوي (aapt2 + javac + d8 + apksigner، بلا Gradle)،
  على غرار Cashora وAldib AI والشعراوي.

## المميزات
- إذن INTERNET + ACCESS_NETWORK_STATE.
- روابط `wa.me` و`api.whatsapp.com` و`tel:` و`mailto:` تتفتح برّه التطبيق
  (واتساب / اتصال / إيميل) عبر `shouldOverrideUrlLoading`.
- زر الرجوع يتنقل في تاريخ الـ WebView قبل ما يقفل التطبيق.
- حفظ/استعادة حالة الـ WebView عند تدوير الشاشة.
- JavaScript وDOM storage مفعّلان (الصفحة تحتاجهما لأزرار الواتساب).
- الأيقونة من شعار الشركة الجديد `nova-soft-logo-v2.png` بكل المقاسات
  (mdpi 48، hdpi 72، xhdpi 96، xxhdpi 144، xxxhdpi 192 + أيقونة دائرية + adaptive icon).

## مفتاح التوقيع (جديد، مولّد ذاتياً)
- الملف: `workspace/user/files/novasoft-release.jks` — alias `novasoft`، RSA 2048،
  صالح حتى 2054-05-18، المالك `CN=Nova Soft, OU=Nova Soft, O=Nova Soft, L=Cairo, C=EG`.
- كلمة السر في ملف محلي فقط: `workspace/user/files/novasoft-keystore-password.txt`
  (لا تُكتب في الشات أو أي تقرير).
- بصمة SHA-256: `08:AD:6B:36:59:03:B5:4E:1D:B8:6C:37:4A:3C:3D:52:82:5D:8F:FC:A9:04:85:DA:F8:EE:F0:E1:6C:08:22:9E`

## الملفات المسلَّمة
- `workspace/novasoft-app/build/novasoft-1.0.0.apk` (222,710 بايت)
- `workspace/novasoft-app/build/novasoft-1.0.0.aab` (217,114 بايت)
- `workspace/novasoft-app/novasoft-source-1.0.0.zip` (كود مصدر نظيف، من غير المفتاح وكلمة السر)

## التحقق (على الملفين الحقيقيين أنفسهم)
- `aapt2 dump badging` للـ APK: الحزمة `com.abdelrhman.novasoft`،
  versionCode `1`، versionName `1.0.0`، الاسم `نوفا سوفت`،
  minSdk 21، targetSdk 36.
- `apksigner verify -v`: v1 صحيح، v2 صحيح، v3 صحيح، موقّع واحد.
- بصمة الموقّع في الـ APK مطابقة لبصمة المفتاح الجديد حرفياً.
- الـ dex فيه `MainActivity` ورابط المتجر كاملاً.
- أيقونات اللانشر بكل المقاسات + الـ adaptive icon موجودة في الـ APK.
- الـ AAB: `bundletool dump manifest` يقرأ نفس الحزمة والنسخة،
  وشهادة توقيعه بنفس البصمة (مالكها CN=Nova Soft).

## ملحوظات
- تحذير javac واحد فقط عن `onBackPressed` (deprecated في API 33+) — يعمل كما هو،
  مثل ملحوظة مماثلة في Cashora، ولا يؤثر على التشغيل.
- التطبيق يحتاج إنترنت لفتح المتجر؛ من غير نت تظهر صفحة خطأ الـ WebView الافتراضية.
- لم يُختبر بعد على موبايل حقيقي (التثبيت والفتح والضغط على زر شراء واتساب).
