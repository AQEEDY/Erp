# متجر الأجهزة الإلكترونية (Static)

ملف المشروع هذا يحتوي على صفحة HTML ثابتة تعرض منتجات صغيرة مع سلة مشتريات محفوظة في `localStorage`.

محتويات المجلد:
- `index.html` — الصفحة الرئيسية (افتراضي: يجب أن تكون في جذر المستودع)
- `.gitignore` — ملفات لا تُرفع إلى Git
- (يمكنك إضافة مجلد `assets/` للصور أو ملفات إضافية)

كيفية التشغيل محلياً
1. افتح `index.html` مباشرة في المتصفح (انقر مزدوج).
   - ملاحظة: بعض الميزات تعمل أفضل عند تشغيل خادم محلي.

2. تشغيل خادم بسيط (مستحسن)
- باستخدام Python 3:
```bash
# من داخل مجلد المشروع
python3 -m http.server 8000
# ثم افتح المتصفح: http://localhost:8000
```

- باستخدام Node (http-server):
```bash
npm install -g http-server
http-server -p 8000
```

نشر إلى GitHub Pages
1. أنشئ مستودع جديد على GitHub (مثلاً `electronics-store`).
2. نفّذ الأوامر التالية من داخل مجلد المشروع (استبدل USERNAME و REPO):
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```
3. اذهب إلى مستودع GitHub → Settings → Pages → اختر Branch: `main` و Folder: `/ (root)` ثم اضغط Save.
4. بعد دقائق قليلة ستجد الموقع على:
```
https://USERNAME.github.io/REPO/
```

ملاحظات
- السلة تحفظ في `localStorage`، لذلك تبقى بعد إعادة التحميل أو إعادة فتح المتصفح.
- لتغيير المنتجات عدّل مصفوفة `productsData` في `index.html`.
- إن رغبت أساعدك بالخطوات الحرفية لدفع المشروع إلى GitHub — أعطني اسم المستخدم واسم المستودع وسأجهّز أوامر مخصصة لك.