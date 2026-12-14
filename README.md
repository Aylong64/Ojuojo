<div align="center">

# 🌦️ Ojú Ọjọ́

**Live rainfall, weather and air-quality dashboard for Agbara, Igbesa and Crawford University, Ogun State, Nigeria.**

*"Ojú ọjọ́" is Yorùbá for "weather".*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vue.js](https://img.shields.io/badge/Vue.js_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![Open-Meteo](https://img.shields.io/badge/Open--Meteo-API-1D3A6E?style=for-the-badge)

</div>

---

## 📖 About

**Ojú Ọjọ́** is a lightweight, no-build web dashboard that answers the questions people in the Agbara, Igbesa and Crawford University area actually ask: *Will it rain today? Is the air safe to breathe? Should I expect flooding this week?*

It pulls live data from the free [Open-Meteo](https://open-meteo.com/) forecast and air-quality APIs and presents it in a clean, responsive, light/dark interface. There is no backend, no API key and no build step. Open `index.html` and it works.

## ✨ Features

- 🌡️ **Current conditions** with temperature, feels-like, humidity, wind and rain this hour
- 🌫️ **Air quality** with US AQI, a colour-coded health band, PM2.5, PM10 and nitrogen dioxide, plus a 24-hour AQI strip
- 🌧️ **Seven-day rainfall chart** with daily totals, chance of rain and temperature range
- ⚠️ **Heavy-rain flagging**: days over 20 mm are highlighted, with a flood-risk note for low-lying areas and poorly drained roads
- ⏱️ **Next 24 hours rain outlook** in plain language ("Rain expected from about 3 PM")
- 📍 **Three locations**: Agbara, Igbesa and Crawford University, with your last choice remembered
- 🌗 **Light and dark themes** that follow your system preference and can be toggled manually
- 🗣️ **Bilingual geology note** on the Dahomey Basin in English and Yorùbá
- 🔁 **Auto-refresh** every 10 minutes, plus a manual refresh button
- 🛟 **Resilient networking**: 10-second timeouts, up to 3 retries with backoff, and independent error handling so a failure in one API does not blank the other

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5 |
| Styling | CSS3: custom properties, Grid, `color-mix()`, `backdrop-filter` |
| Logic | JavaScript (ES2020) with [Vue 3](https://vuejs.org/) loaded from a CDN |
| Weather data | [Open-Meteo Forecast API](https://open-meteo.com/en/docs) |
| Air-quality data | [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) |
| Typography | DM Serif Display, DM Mono and Raleway via Google Fonts |

## 🚀 Getting Started

No installs or build tools are needed.

### Clone the repo

```bash
git clone https://github.com/Aylong64/Ojuojo.git
cd Ojuojo
```

### Run it

**Option 1: open directly.** Double-click `index.html`.

**Option 2: local server** (recommended). From the project folder:

```powershell
# Python (Windows)
py -m http.server 8000

# Python (macOS / Linux)
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

**Option 3: VS Code.** Right-click `index.html` and choose **Open with Live Server**.

> 💡 An internet connection is required. Vue, the fonts and the weather data are all loaded from the web.

## 📂 Project Structure

```
Ojuojo/
├── index.html   # Page structure, Vue templates and the theme bootstrap script
├── app.js       # Data fetching, state, computed values and refresh logic
├── style.css    # Dark/light themes, layout, animated clouds and components
└── README.md
```

## ⚙️ How It Works

1. On load, `app.js` requests weather and air-quality data for the selected town **in parallel** using `Promise.allSettled`.
2. Each request goes through `getJson()`, which adds a timeout, retries with increasing delays and readable error messages. A `400` response is never retried.
3. Vue computed properties turn the raw responses into the seven-day bars, the 24-hour strips, the rain outlook and the AQI band.
4. Switching towns discards any stale in-flight response, so you never see Agbara data under an Igbesa heading.
5. The page refreshes itself every 10 minutes.

### Reading the numbers

| Indicator | Meaning |
|-----------|---------|
| **Heavy-rain day** | Forecast daily rainfall of **20 mm or more** (highlighted in amber) |
| **Rain expected from…** | First hour in the next 24 with at least 0.2 mm of rain |
| **US AQI** | Good (0–50), Moderate (51–100), Unhealthy for sensitive groups (101–150), Unhealthy (151–200), Very unhealthy (201–300), Hazardous (301+) |

## 🧩 Customising

### Add or change a town

Edit the `TOWNS` array at the top of `app.js`:

```js
const TOWNS = [
  { id: 'agbara',   name: 'Agbara',              lat: 6.505, lon: 3.100 },
  { id: 'igbesa',   name: 'Igbesa',              lat: 6.534, lon: 3.134 },
  { id: 'crawford', name: 'Crawford University', lat: 6.529, lon: 3.136 },
  // { id: 'your-town', name: 'Your Town', lat: 0.000, lon: 0.000 },
];
```

The town buttons are generated from this list automatically.

### Change the heavy-rain threshold

Adjust `HEAVY_MM` in `app.js` (default `20`).

### Change the refresh interval

Adjust `REFRESH_MS` in `app.js` (default 10 minutes).

### Retheme the dashboard

All colours live in CSS variables at the top of `style.css`, under `:root` (dark) and `:root[data-theme="light"]`.

## 🙏 Data Attribution

Weather and air-quality data are provided by [Open-Meteo.com](https://open-meteo.com/) under the [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/). Open-Meteo's free tier is intended for non-commercial use. If you deploy this commercially, review their [terms](https://open-meteo.com/en/terms).

## 🗺️ Ideas for the Future

- [ ] Rainfall alerts or notifications for heavy-rain days
- [ ] More towns across Ogun State and a custom-location search
- [ ] Hourly temperature and wind charts
- [ ] Installable PWA with offline fallback
- [ ] A full Yorùbá interface, not just the geology note

## 🤝 Contributing

Suggestions and pull requests are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push: `git push origin feature/your-feature`
5. Open a Pull Request

## 👤 Author

**Ayomide Jimoh**
🌐 [aylong.netlify.app](https://aylong.netlify.app/) · 🐙 [@Aylong64](https://github.com/Aylong64)

---

<div align="center">

Built with ❤️ and cautiousness. If this was useful, consider giving it a ⭐

</div>
