# Pricing Card Component Refactor

##  Overview

This project involved fixing and refactoring a broken pricing card UI component. The original code had layout issues, styling bugs, and was not reusable. Using AI assistance (Cursor), the component was debugged and transformed into a reusable structure.

---

##  Before (Broken Code)

```html
<!DOCTYPE html>
<html>
<head>
<style>
.pricing {
width: 300px;
margin: auto;
background-color: #fff;
box-shdow: 0 0 10px #ccc;
padding: 10px;
text-align: left;
}

.title {
font-size: 22px;
font-weight: bold;
}

.price {
font-size: 18px;
color: green;
}

.features {
list-style: none;
padding-left: 0;
}

.features li {
padding: 4px;
border-bottom: 1px solid #eee;
}

.btn {
background: blue;
color: white;
padding: 10px 20px;
border: none;
margin-top: 10px;
}

.btn:hover {
background: darkblue;
}
</style>
</head>
<body>

<div class="pricing">
<h2 class="title">Basic Plan<h2>
<p class="price">$9.99 /month</p>

<ul class="features">
<li>1 GB Storage</li>
<li>Basic Support</li>
<li>All Core Features</li>
</ul>

<button class="btn">Start Trial</button>
</div>

</body>
</html>
```

---

## 🐛 Issues Identified

* Typo in CSS: `box-shdow` → `box-shadow`
* Broken HTML tag: `<h2>` not properly closed
* Poor spacing and alignment
* Button lacked interactivity (no cursor pointer)
* Not reusable (hardcoded structure)

---

## ✅ After (Fixed & Refactored Code)

### Reusable Component Version

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pricing Card</title>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

.pricing-card {
  width: 300px;
  margin: 50px auto;
  background-color: #fff;
  box-shadow: 0 0 10px #ccc;
  padding: 20px;
  border-radius: 10px;
  text-align: center;
}

.title {
  font-size: 22px;
  font-weight: bold;
}

.price {
  font-size: 20px;
  color: green;
  margin: 10px 0;
}

.features {
  list-style: none;
  padding: 0;
  margin: 15px 0;
}

.features li {
  padding: 8px;
  border-bottom: 1px solid #eee;
}

.btn {
  background: blue;
  color: white;
  padding: 10px 20px;
  border: none;
  margin-top: 10px;
  cursor: pointer;
  border-radius: 5px;
  transition: 0.3s ease;
}

.btn:hover {
  background: darkblue;
}
</style>
</head>

<body>

<div id="app"></div>

<script>
function createCard(title, price, features) {
  const card = document.createElement('div');
  card.className = 'pricing-card';

  card.innerHTML = `
    <h2 class="title">${title}</h2>
    <p class="price">${price}</p>
    <ul class="features">
      ${features.map(f => `<li>${f}</li>`).join('')}
    </ul>
    <button class="btn">Start Trial</button>
  `;

  return card;
}

// Example usage
const app = document.getElementById('app');
app.appendChild(createCard(
  "Basic Plan",
  "$9.99 / month",
  ["1 GB Storage", "Basic Support", "All Core Features"]
));
</script>

</body>
</html>
```

---

## 🤖 AI Prompt Used

```
Fix the following HTML and CSS code. Identify layout bugs, syntax errors, and styling issues. Then refactor it into a reusable component using JavaScript (e.g., a function like createCard(title, price, features)). Improve styling and ensure the button is interactive and responsive.
```

---

## 🚀 Improvements Made

* Fixed syntax and styling errors
* Improved layout and spacing
* Added hover effects and transitions
* Converted static HTML into a reusable JS component
* Enabled dynamic rendering of multiple cards

---

## 🧪 How to Test

1. Copy the refactored code into a `.html` file
2. Open it in a browser
3. Modify the `createCard()` inputs to test reuse

---

## 📦 Future Enhancements

* Convert to React/Vue component
* Add pricing tiers (Pro, Enterprise)
* Make fully responsive with Flexbox/Grid
* Add animations

---

## ✅ Submission Checklist

* [x] Broken code included
* [x] Fixed & refactored code
* [x] AI prompt provided
* [x] Component is reusable

---
