# 🚀 NutriPlan - Food, Nutrition & Wellness Planner

A modern web app for managing **recipes and meals** with **nutrition analysis**, plus a **product scanner** that supports searching by name or barcode.

## ✨ Features

- 🎯 **Recipes Explorer**: Random recipes, search by name, filter by area and category
- 🎯 **Recipe Details**: Ingredients, step-by-step instructions, and YouTube video
- 🎯 **Nutrition Analysis**: Calories / Protein / Carbs / Fat / Fiber / Sugar and more
- 🎯 **Product Scanner**: Search products by name, lookup by barcode, and filter by Nutri-Score (A–E)
- 🎯 **Modern UI/UX**: Clean, modern interface with ready-to-use components
- 🎯 **Responsive Layout**: Works well on desktop and mobile

> Note: **Food Log** UI is present in `index.html`. Its data/logic can be extended based on your requirements.

## 🛠️ Technologies Used

- **HTML5**
- **CSS3**
- **JavaScript (Vanilla)**
- **Tailwind CSS (Compiled)** (pre-built CSS file)
- **Font Awesome**
- **SweetAlert2**
- **Plotly** (included in the page, ready for Food Log charts)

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

No special prerequisites—any modern browser is enough.

### Run locally (Windows)

This project is **static** (no `package.json`) and does not require npm.

1) Open a terminal in the project directory `Nutriplan-main`

2) Start a local server (recommended):

```bash
python -m http.server 5173
```

3) Open your browser at:

- `http://localhost:5173`

> You can open `index.html` directly, but a local server is usually better to avoid browser/network restrictions.

## 📋 Usage

### Meals & Recipes

- Use the search bar to find recipes by name.
- Use the Areas and Categories buttons to filter results.
- Click any recipe card to open details and nutrition analysis.

### Product Scanner

- **Search by name**: Type a product name and click **Search**
- **Lookup by barcode**: Enter a barcode number and click **Lookup**
- Use **Nutri-Score** filters to narrow results (A–E)

## 🌐 APIs & Integrations

This app depends on external APIs:

- **NutriPlan API** (الوصفات + تحليل التغذية):
  - `https://nutriplan-api.vercel.app/api/meals/...`
  - `https://nutriplan-api.vercel.app/api/nutrition/analyze`
- **OpenFoodFacts** (المنتجات/الباركود):
  - Search: `https://world.openfoodfacts.org/cgi/search.pl?...`
  - Barcode: `https://world.openfoodfacts.org/api/v0/product/{barcode}.json`

## 🔐 Security Note (Important)

`src/js/main.js` contains an `x-api-key` for nutrition analysis in the frontend code.
Any API key in the frontend is **exposed** once the project is deployed.

**Recommended fix**: move `nutrition/analyze` to a backend/serverless function, keep the key there, and call your internal endpoint from the frontend.

## 🧪 Testing

- Open DevTools (F12) and check:
  - Console for errors
  - Network for API requests

## 🚀 Deployment

Deploy to any static hosting provider:
- GitHub Pages
- Netlify
- Vercel
- Any web server (Nginx/Apache)

## 🐛 Known Notes

- If external APIs are unavailable, data will not load.
- Food Log is currently UI-first—its logic can be implemented using LocalStorage or a backend.

## 👨‍💻 Author

<div align="center">

### **Eng. Yasien Ahmed Elkelany**

💼 **Backend .NET Developer** | **Angular Frontend Developer**  
🏢 **General Authority for Investment**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yasien-ahmed-b8ab41325)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yasienahmed607@gmail.com)

[🔗 LinkedIn Profile](https://www.linkedin.com/in/yasien-ahmed-b8ab41325) | [📧 Email](mailto:yasienahmed607@gmail.com)

</div>

---

<div align="center">

**Made with ❤️ by Eng. Yasien Ahmed Elkelany**

⭐ Star this repo if you find it helpful!

</div>
