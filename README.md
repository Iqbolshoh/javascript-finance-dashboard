# 💰 FinTrack — JavaScript Finance Dashboard

A clean, dark personal finance dashboard for the browser. 📊 Add your income and expenses in **so'm (UZS)**, watch the balance update instantly and see where the money goes in a category doughnut chart. Everything is stored in your browser, so there is no account and no server.

Plain **HTML, CSS and JavaScript** plus **Chart.js**. No build step, no install. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Chart.js-FF6384.svg?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Chart.js">
  <img src="https://img.shields.io/badge/Currency-UZS-1f6feb.svg?style=for-the-badge" alt="UZS">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 💳 **Balance, income and expense cards** that recalculate on every change.
- ➕ **Add a transaction** with a description, an amount, a type (income or expense) and a category.
- 🗂 **Six categories:** Oziq-ovqat, Transport, Iş haqi, Kommunal, Köngiloçar, Boşqa.
- 🧾 **History list**, newest first, with category and date, and one-click ❌ delete.
- 🍩 **Expenses by category** as a Chart.js doughnut, with an empty state until the first expense.
- 💾 **Saved in `localStorage`:** your data survives a reload, and a damaged entry never breaks the page.
- 🔒 **Safe rendering:** descriptions are escaped, so typed HTML is shown as text.
- 💵 **Amounts in so'm**, formatted with thousands separators.
- 📱 **Responsive** from 390 px phones to wide desktops, in a modern dark theme with SVG icons.
- 🇺🇿 **Uzbek interface** in the new Latin alphabet.

## 📸 Screenshots

### 🖥 Desktop

| Dashboard with data | Empty start |
| :---: | :---: |
| ![Dashboard](./screenshots/desktop-dashboard.webp) | ![Empty dashboard](./screenshots/desktop-empty.webp) |

| Filling in a transaction | After deleting one |
| :---: | :---: |
| ![Form filled](./screenshots/desktop-form-filled.webp) | ![After delete](./screenshots/desktop-after-delete.webp) |

| Transaction history | Expenses by category |
| :---: | :---: |
| ![History](./screenshots/desktop-history.webp) | ![Chart](./screenshots/desktop-chart.webp) |

| Summary cards |
| :---: |
| ![Summary](./screenshots/desktop-summary.webp) |

| Footer |
| :---: |
| ![Footer](./screenshots/desktop-footer.webp) |

### 📟 Tablet (820 px)

<img src="./screenshots/tablet-dashboard.webp" alt="Tablet dashboard" width="420">

### 📱 Mobile (390 px)

| Dashboard | Empty start | Form |
| :---: | :---: | :---: |
| <img src="./screenshots/mobile-dashboard.webp" alt="Mobile dashboard" width="240"> | <img src="./screenshots/mobile-empty.webp" alt="Mobile empty" width="240"> | <img src="./screenshots/mobile-form-filled.webp" alt="Mobile form" width="240"> |

| Chart | Footer |
| :---: | :---: |
| <img src="./screenshots/mobile-chart.webp" alt="Mobile chart" width="240"> | <img src="./screenshots/mobile-footer.webp" alt="Mobile footer" width="240"> |

## 🧭 How to Use

1. ✍️ Type a description (for example *Bozorlik*) and an amount in so'm.
2. 🔀 Choose **Daromad** (income) or **Xarajat** (expense) and a category.
3. ➕ Press **Qöşiş**. The cards, the history and the chart update at once.
4. ❌ Press the cross next to a transaction to delete it.
5. 🔁 Close the tab and come back: your transactions are still there.

## 🚀 Getting Started

```bash
git clone https://github.com/Iqbolshoh/javascript-finance-dashboard.git
cd javascript-finance-dashboard
```

Then open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

An internet connection is needed once to load Chart.js from the cdnjs CDN.

## 🗂 Structure

```
javascript-finance-dashboard/
├── index.html      # Layout: navbar, summary cards, form, history, chart, footer
├── style.css       # Dark theme and responsive rules
├── script.js       # State, localStorage, rendering, Chart.js doughnut
├── screenshots/    # README images (WebP)
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

| Technology | Purpose |
| --- | --- |
| 🧱 HTML5 | Page structure |
| 🎨 CSS3 | Dark theme, grid layout, responsive design |
| ⚙️ Vanilla JavaScript | App logic and rendering |
| 🍩 Chart.js 4 | Category doughnut chart |
| 💾 localStorage API | Keeping data in the browser |

## 🤝 Contributing

🎯 Ideas and pull requests are welcome. Some directions:

- 📅 Monthly and yearly filters
- 📤 CSV export and import
- ✏️ Editing an existing transaction
- 🎯 Monthly budgets per category

Fork the repo, create a branch, commit your change and open a pull request.

## 📄 License

This project is released under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
