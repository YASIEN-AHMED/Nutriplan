# 🚀 NutriPlan - Food, Nutrition & Wellness Planner

تطبيق ويب حديث لإدارة **الوصفات والوجبات** مع **تحليل غذائي**، ودعم **بحث المنتجات بالاسم/الباركود** بواجهة بسيطة وسلسة.

## ✨ Features

- 🎯 **Recipes Explorer**: عرض وصفات عشوائية + بحث بالاسم + فلترة حسب الدولة/المنطقة (Area) وحسب النوع (Category)
- 🎯 **Recipe Details**: صفحة تفاصيل للوصفة (مقادير/خطوات/فيديو YouTube)
- 🎯 **Nutrition Analysis**: تحليل غذائي للوصفة (Calories / Protein / Carbs / Fat / Fiber / Sugar…)
- 🎯 **Product Scanner**: بحث منتجات بالاسم + Lookup بالباركود + فلترة Nutri-Score (A–E)
- 🎯 **Modern UI/UX**: تصميم حديث واستخدام أيقونات وواجهات جاهزة
- 🎯 **Responsive Layout**: مناسب للديسكتوب والموبايل

> ملاحظة: قسم **Food Log** موجود كواجهة في `index.html`، لكن مازال تجهيزه/ربطه بالبيانات قابل للتطوير حسب احتياجك.

## 🛠️ Technologies Used

- **HTML5**
- **CSS3**
- **JavaScript (Vanilla)**
- **Tailwind CSS (Compiled)** (الستايل موجود كملف CSS جاهز)
- **Font Awesome**
- **SweetAlert2**
- **Plotly** (مضاف في الصفحة—جاهز للاستخدام داخل Food Log)

## 📁 Project Structure

```
Nutriplan-main/
│
├── index.html
├── README.md
└── src/
    ├── css/
    │   ├── index.css
    │   └── style.css
    ├── images/
    │   └── favicon.png
    └── js/
        ├── main.js
        └── ui/
            └── components.js
```

## 🚀 Getting Started

### Prerequisites

لا يوجد متطلبات خاصة—أي متصفح حديث يكفي.

### تشغيل المشروع محليًا (Windows)

المشروع **Static** (لا يوجد `package.json`) ولا يحتاج npm.

1) افتح Terminal داخل مجلد المشروع `Nutriplan-main`

2) شغّل سيرفر محلي (مُوصى به):

```bash
python -m http.server 5173
```

3) افتح المتصفح على:

- `http://localhost:5173`

> تقدر تفتح `index.html` مباشرة، لكن السيرفر المحلي غالبًا أفضل لتفادي قيود المتصفح على بعض طلبات الشبكة.

## 📋 Usage

### Meals & Recipes

- استخدم شريط البحث للبحث عن وصفات بالاسم.
- استخدم أزرار الـAreas و الـCategories للتصفية.
- اضغط على أي Recipe Card لفتح التفاصيل والتحليل الغذائي.

### Product Scanner

- **Search by name**: اكتب اسم المنتج واضغط **Search**
- **Lookup by barcode**: أدخل رقم الباركود واضغط **Lookup**
- استخدم أزرار **Nutri-Score** لتصفية النتائج (A–E)

## 🌐 APIs & Integrations

التطبيق يعتمد على APIs خارجية:

- **NutriPlan API** (الوصفات + تحليل التغذية):
  - `https://nutriplan-api.vercel.app/api/meals/...`
  - `https://nutriplan-api.vercel.app/api/nutrition/analyze`
- **OpenFoodFacts** (المنتجات/الباركود):
  - البحث: `https://world.openfoodfacts.org/cgi/search.pl?...`
  - الباركود: `https://world.openfoodfacts.org/api/v0/product/{barcode}.json`

## 🔐 Security Note (Important)

في `src/js/main.js` يوجد `x-api-key` خاص بتحليل التغذية داخل كود الواجهة.
أي مفتاح موجود في الـFrontend يعتبر **مكشوفًا** عند نشر المشروع.

**الحل الصحيح**: نقل `nutrition/analyze` إلى Backend/Serverless Function وإخفاء المفتاح هناك، ثم استدعاء Endpoint داخلي من الواجهة.

## 🧪 Testing

- افتح DevTools (F12) وتابع:
  - Console للأخطاء
  - Network لطلبات الـAPI

## 🚀 Deployment

أي استضافة Static تنفع:
- GitHub Pages
- Netlify
- Vercel
- أي Web Server (Nginx/Apache)

## 🐛 Known Notes

- لو الـAPIs الخارجية غير متاحة، البيانات لن تظهر.
- Food Log حالياً واجهة—تنفيذ المنطق يعتمد على المطلوب (LocalStorage/Backend…).

## 👨‍💻 Author

لو تحب أضيف بيانات المؤلف/اللينكات/الترخيص بنفس ستايل المثال، ابعتهالي وأنا أركبها بنفس التنسيق.