# حسابات الشركة – خطوات التشغيل

## الملفات
| الملف | وظيفته |
|---|---|
| `index.html` | البرنامج نفسه |
| `firebase-config.js` | إعدادات Firebase (الملف الوحيد اللي هتعدّل فيه) |
| `firestore.rules` | قواعد الحماية: مين يقدر يقرأ ويكتب |
| `manifest.json` + `sw.js` + الأيقونات | تثبيت البرنامج كتطبيق (PWA) وتشغيله من غير نت |

## 1) مشروع Firebase
يُفضّل تعمل مشروع **جديد** للشركة التانية، منفصل عن مشروع شركتك الكبيرة.

1. افتح https://console.firebase.google.com ← **Add project**.
2. من **Project settings ← Your apps** اضغط على أيقونة الويب `</>` وسجّل تطبيق.
3. انسخ قيم `firebaseConfig` والصقها في ملف `firebase-config.js`.

## 2) قاعدة البيانات Firestore
1. **Build ← Firestore Database ← Create database** (اختار Production mode وأقرب منطقة، مثلاً `europe-west`).
2. افتح تبويب **Rules**، والصق محتوى ملف `firestore.rules`، واكتب إيميلك وإيميل شريكك مكان الأمثلة، وبعدين **Publish**.

## 3) تسجيل الدخول
1. **Build ← Authentication ← Get started ← Sign-in method**، وفعّل **Email/Password**.
2. من تبويب **Users ← Add user** اعمل مستخدم ليك ومستخدم لشريكك (نفس الإيميلات اللي في القواعد).
3. من **Settings ← Authorized domains** ضيف دومين GitHub Pages، مثلاً `username.github.io`.

> البرنامج مفيهوش زرار "تسجيل حساب جديد". محدش يقدر يدخل غير اللي إنت عملته بإيدك في Firebase **وكمان** إيميله مكتوب في القواعد.

## 4) الرفع على GitHub Pages
1. ارفع كل الملفات على مستودع (يُفضّل يكون Private لو خطتك على GitHub بتسمح بـ Pages للمستودعات الخاصة).
2. **Settings ← Pages ← Deploy from a branch ← main / root**.
3. افتح الرابط وسجّل دخول.

> مفتاح `apiKey` اللي في ملف الإعدادات مش سر، وده عادي في Firebase. الحماية الحقيقية هي قواعد Firestore وتسجيل الدخول.

## 5) التثبيت على الأجهزة
- **آيفون / آيباد:** افتح الرابط من Safari ← زرار المشاركة ← **Add to Home Screen**.
- **كمبيوتر (Chrome / Edge):** أيقونة التثبيت في شريط العنوان ← **Install**.
- **أندرويد:** من قائمة Chrome ← **Install app**.

البرنامج بيشتغل من غير نت: اللي بتسجّله وإنت أوفلاين بيتحفظ على الجهاز، وأول ما النت يرجع بيتزامن مع باقي الأجهزة.

## نقل البيانات من النسخة القديمة
لو كنت سجّلت حاجات في نسخة Claude:
1. افتح النسخة القديمة ← **الإعدادات ← نسخ كل البيانات (JSON)**.
2. افتح النسخة الجديدة بعد تسجيل الدخول ← **الإعدادات**، والصق النص في خانة النسخة الاحتياطية، واضغط **استعادة** مرتين.

## لما تعدّل في البرنامج
غيّر رقم النسخة في أول سطر في `sw.js` (مثلاً من `acc-v1` لـ `acc-v2`) عشان الأجهزة تنزّل النسخة الجديدة.

## شكل البيانات في Firestore
```
companies/main/partners/{id}
companies/main/accounts/{id}
companies/main/parties/{id}     ← المقاولين والموردين
companies/main/units/{id}       ← الوحدات المؤجرة
companies/main/txns/{id}        ← كل الحركات
```
