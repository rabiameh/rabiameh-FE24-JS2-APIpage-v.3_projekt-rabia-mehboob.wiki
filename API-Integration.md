# 🔌 API Integration Guide

API Page v.3 uses multiple external APIs. Here's how we handle each one:

---

## 🌦️ Weather API

- Fetches real-time weather using [OpenWeather API](https://openweathermap.org/).
- Navigate to `weather.html` for the implementation.

### Example Fetch Code:

```javascript
const fetchWeather = async (city) => {
  const apiKey = 'YOUR_API_KEY';
  const url = `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}`;

  try {
    const response = await fetch(url);
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Error fetching weather:', error);
  }
};

# 💱 Currency Converter API
Fetches real-time currency exchange rates.

API used: [ExchangeRate API](https://exchangerate-api.com/).


# 🔍 Random Image Fetcher
Integrates Random Image Fetcher for image searching.

