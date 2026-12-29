# MG Bobo — بوابة المشتركين

موقع بسيط فيه:
- `index.html` — صفحة المشترك: يدخل بحساب Google، وبيشوف حالة اشتراكه والميزات المفتوحة ليه.
- `admin.html` — لوحة المالك: قائمة كل المشتركين، وتفعيل/إيقاف الاشتراك، وتفعيل/قفل كل ميزة لكل مشترك على حدة.
- `firebase-config.js` — إعدادات مشروع Firebase (المكان الوحيد اللي بيتعدل).
- `firestore.rules` — قواعد الأمان.

## خطوات التشغيل (مرة واحدة)

1. ادخل https://console.firebase.google.com وسجّل بحساب جوجل، واضغط **Add project** وسمّيه `mg-bobo`.
2. **Build > Authentication > Get started**، وفي **Sign-in method** فعّل **Google**.
3. **Build > Firestore Database > Create database** واختار **Production mode**.
4. **Project settings > Your apps > Web (</>)**, سجّل التطبيق، وانسخ `firebaseConfig` وحطه في `firebase-config.js`.
5. في Firestore تاب **Rules**، الصق محتوى `firestore.rules` واضغط **Publish**.
6. في Authentication > **Settings > Authorized domains** أضف `sejonour4-art.github.io`.

## النشر مجانًا على GitHub Pages

**Settings > Pages > Branch: main / root > Save**، وبعد دقيقة:

- المشتركين: https://sejonour4-art.github.io/mg-bobo-portal/
- لوحة المالك: https://sejonour4-art.github.io/mg-bobo-portal/admin.html

كل مشترك يدخل أول مرة يتسجل تلقائيًا **موقوف**، وإنت من لوحة المالك تفتح له الاشتراك والميزات اللي عايزها.
