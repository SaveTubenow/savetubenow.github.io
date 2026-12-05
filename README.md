# صفحة هبوط تطبيق SaveTube (`com.body.savetube`)

صفحة هبوط سريعة ومتجاوبة باللغة العربية (RTL) مهيأة للنشر على **GitHub Pages** ومجهزة بأفضل ممارسات **SEO** لتصدر نتائج البحث.

## محتويات المشروع
- `index.html` — الصفحة الرئيسية مع وسوم SEO، Open Graph، Twitter Cards، والبيانات المهيكلة (`SoftwareApplication` + `FAQPage`).
- `styles.css` — تصميم متجاوب سريع التحميل يدعم الوضع الفاتح والداكن.
- `script.js` — تبديل المظهر وحفظ التفضيل محلياً.
- `sitemap.xml` و `robots.txt` — لتسهيل أرشفة الصفحة في محركات البحث.
- `manifest.webmanifest` و `assets/icon.svg` — أيقونة وبيانات التطبيق.

---

## خطوات النشر على GitHub Pages وتصدر نتائج البحث

### 1. تحديث رابط الموقع الفعلي
قبل الرفع، استبدل `https://USERNAME.github.io/REPO_NAME/` برابط المستودع الخاص بك في الملفات التالية:
- `index.html` (وسم `canonical` ووسوم `og:url` / `og:image` / `twitter:image`)
- `sitemap.xml`
- `robots.txt`

### 2. رفع الملفات وتفعيل GitHub Pages
1. أنشئ مستودعاً جديداً على GitHub (مثلاً: `savetube-app`).
2. ارفع محتويات هذا المجلد إلى الفرع الرئيسي `main`.
3. من إعدادات المستودع على GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)`** ثم اضغط **Save**.
4. انتظر دقيقة وسيظهر رابط موقعك المباشر.

### 3. الأرشفة في Google Search Console (مهم جداً للظهور في جوجل)
1. افتح [Google Search Console](https://search.google.com/search-console) وأضف رابط موقعك (`URL prefix`).
2. انسخ وسم التحقق `google-site-verification` وضعه داخل `<head>` في `index.html` (يوجد مكان مخصص معلق جاهز).
3. بعد التحقق، اذهب إلى **Sitemaps** وأضف `sitemap.xml`.
4. استخدم أداة **URL Inspection** واضغط **Request Indexing** لطلب أرشفة الصفحة الرئيسية فوراً.

### 4. نصائح إضافية لتصدر النتائج
- أضف رابط صفحة الهبوط الجديدة داخل **وصف التطبيق على Google Play** وفي حسابات السوشيال ميديا للحصول على روابط خلفية قوية (Backlinks).
- أضف لقطات شاشة حقيقية للتطبيق بصيغة `WebP` مضغوطة لزيادة ثقة الزوار وتحسين معدل النقر (CTR).
- إذا أردت استهداف البحث باللغة الإنجليزية أيضاً، يمكنك لاحقاً إنشاء نسخة `en.html` وربطها بوسم `hreflang`.
