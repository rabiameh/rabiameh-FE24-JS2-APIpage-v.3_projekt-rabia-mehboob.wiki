# 🌗 Dark Mode & Accessibility

We prioritize accessibility by offering a toggle between **Light** and **Dark** modes.

---

## 🌙 Implementing Dark Mode

1. Users can switch modes via the moon (🌙) icon on the navbar.
2. Theme is stored using `localStorage` to preserve settings.

### Example Code:

```javascript
const toggleDarkMode = () => {
  document.body.classList.toggle('dark-mode');
  localStorage.setItem('theme', document.body.classList.contains('dark-mode') ? 'dark' : 'light');
};