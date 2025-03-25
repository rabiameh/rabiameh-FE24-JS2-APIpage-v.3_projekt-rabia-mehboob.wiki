# 📱 Responsive Navigation (Hamburger Menu)

This project uses a responsive **hamburger menu** for easy navigation on smaller screens.

---

## 📖 How It Works

1. On small screens (`max-width: 768px`), the menu collapses into a hamburger icon (☰).
2. Clicking the icon toggles the navigation menu.

---

## 📜 Example Code:

```javascript
const hamburger = document.getElementById('hamburger');
const navLinks = document.getElementById('navLinks');

hamburger.addEventListener('click', () => {
  navLinks.classList.toggle('open');
});