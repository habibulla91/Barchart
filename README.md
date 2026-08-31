# 📊 Spending Bar Chart

A clean, card-style bar chart UI built with vanilla HTML, CSS, and JavaScript — inspired by modern finance/budgeting app designs. No frameworks or libraries required.

## 🌟 Features

- Rounded-top bars (flat bottom, rounded top corners)
- One bar can be highlighted in a different color to stand out
- Value labels displayed **inside each bar, near the top**
- Responsive flexbox layout — bars automatically fill available width
- Summary section showing total spending and percentage change
- Lightweight, single-file implementation

## 📸 Preview

The card displays:

- A header (**"Spending – Last 7 days"**)
- 7 vertical bars representing daily values, each with its value shown inside
- A footer showing **Total this month** and **% change from last month**

## 🚀 Getting Started

### Run locally

1. Clone or download this repository
2. Open `barchart-example.html` in any web browser

No build tools, installations, or dependencies required.

### Run with Live Server (VS Code)

1. Install the **Live Server** extension in VS Code
2. Right-click `barchart-example.html` → **Open with Live Server**

## 🗂️ Project Structure

```
barchart/
├── barchart-example.html   # Main file (HTML, CSS, and JS all included)
└── README.md                # Project documentation
```

## 🛠️ Built With

- **HTML5** — structure
- **CSS3 (Flexbox)** — layout and bar styling
- **JavaScript (Vanilla)** — optional dynamic data binding

## 📝 How It Works

Each bar is a `<div class="bar">` with an inline `height` style representing its value as a percentage. Key CSS techniques used:

- `display: flex; align-items: flex-end;` on the chart container keeps all bars aligned to the bottom, regardless of height
- `border-radius: 12px 12px 0 0;` rounds only the top corners of each bar
- `display: flex; align-items: flex-start;` inside each bar pushes the value label to the top of the bar
- A `.highlight` class overrides the background color of a single bar to make it stand out

### Making the chart dynamic

To bind the chart to real data with JavaScript:

```js
const data = [45, 65, 90, 55, 48, 78, 42];

document.querySelectorAll('.bar').forEach((bar, i) => {
  bar.style.height = data[i] + '%';
  bar.querySelector('span').innerText = data[i];
});
```

## 📄 License

This project is open source and available for personal or educational use.

## 🙋 Author

Made with ❤️ for learning and practicing CSS/JS chart layouts.
