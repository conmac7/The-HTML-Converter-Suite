# The HTML Converter Suite

![The HTML Converter Suite](converter-suite-app-icon.png)

A lightweight, responsive, self-hosted collection of everyday converters built with plain HTML, CSS, and JavaScript. The suite brings six conversion tools together in one interface, with a compact, macOS-inspired floating Menu Bar for theme selection and an application Dock for switching between converters.

## Demo

**[Open The HTML Converter Suite demo](https://conmac7.github.io/The-HTML-Converter-Suite/releases/The-HTML-Converter-Suite.html)**

The demo is served through GitHub Pages.

## Features

- **Temperature:** Celsius (°C) ↔ Fahrenheit (°F)
- **Area:** square feet (sq ft) ↔ square metres (m²), and acres ↔ Greek stremmata
- **Length:** miles ↔ kilometres (km)
- **Mass:** grams (g) ↔ ounces (oz, avoirdupois)
- **Currency:** US dollars (USD) ↔ euros (EUR)
- **Time:** milliseconds (ms), seconds (s), minutes (min), hours (h), days (d), months (mo), and years (yr).
- The Time converter supports real-time, bidirectional conversion: entering a value in any unit automatically updates the other six units.
- **Average Gregorian durations for the Time duration-unit converter:** 1 year = 365.2425 days; 1 month = 30.436875 days. These averages apply only to conversions between duration units.
- **Date-range duration calculator:** Select a starting date and time and an ending date and time to calculate a calendar-based years/months/days breakdown, displayed alongside the total elapsed duration in days.
- The date-range breakdown uses the browser's local calendar and time zone, respecting actual month lengths, leap years, and daylight-saving transitions. The separate total-days result is calculated from elapsed milliseconds divided by 24 hours, so it can be fractional when a range crosses a daylight-saving transition.
- **macOS-inspired floating Menu Bar** with a dedicated Theme dropdown.
- **Three selectable themes:** Green Neon Terminal, Dark, and Light.
- Theme preferences are saved in the browser using `localStorage`.
- **macOS-inspired application Dock** for switching between the six converters.
- Responsive layout for desktop, tablet, and mobile screens.
- Input validation and automatic conversion as you type.
- **Number input:** Accepts decimal points or commas and comma/point thousands grouping. When a single separator is followed by exactly three digits (for example, `1,234`), the browser's locale determines whether it is treated as a decimal or thousands separator.
- Standalone application: no JavaScript framework, package installation, or build step required.

## Currency conversion and offline support

The currency converter retrieves the USD/EUR reference rate from the [Frankfurter API](https://frankfurter.dev/), using the European Central Bank (ECB) rate provider.

- When an internet connection is available, the app can retrieve an updated rate.
- The latest successfully retrieved rate is saved in the browser's `localStorage`.
- When offline, the converter uses the latest rate saved in that browser profile.
- If an online refresh fails, the previously saved rate is retained.

**First-use requirement:** The currency converter needs an internet connection at least once to obtain its first exchange rate. Offline currency conversion is then available using the saved rate. Exchange rates are reference rates, not guaranteed bank, card, or cash-exchange transaction rates.

Saved rates are specific to the browser profile and application origin. Clearing that browser's site data, changing browser profiles, or opening the app under a different origin may mean the saved rate is unavailable there.

## Run locally

1. Download or clone this repository.
2. Open `releases/The-HTML-Converter-Suite.html` in a modern web browser.

For more consistent browser storage behavior and access from other devices on your local network, serve the repository through a local HTTP server and open the resulting address. To access it from a phone or tablet, the computer hosting the server and the mobile device must be connected to the same network, and the server must accept local-network connections.

## Self-hosting

The application is a static HTML file and can be served by any static web server. No backend service is required. All five non-currency converters, including the Time converter and its date-range calculator, work without an external service. Internet access is only needed to retrieve or refresh the currency reference rate; the saved rate supports offline currency conversions afterward.

## Repository structure

```text
.
├── README.md
├── converter-suite-app-icon.png
├── current-app-GUI.jpg                 # Earlier interface screenshot
├── new-concept-app-gui.jpg             # Initial Dock concept
├── new-concept-app-gui1.jpg            # Menu Bar concept
├── osx-concept-bar.jpg                 # macOS Menu Bar reference
├── releases/
│   ├── The-HTML-Converter-Suite.html   # Current application
│   ├── converter-suite-v2.html
│   └── temperature-converter.ver.1.0.html
└── vivaldi-theme-green-neon-terminal/
    ├── Screenshot 2026-12-15 125922.png
    └── Screenshot 2026-12-15 125933.png
```

The recommended current application file is [`releases/The-HTML-Converter-Suite.html`](releases/The-HTML-Converter-Suite.html). Previous release files are retained in the `releases/` directory.

The `current-app-GUI.jpg` image is an earlier interface screenshot and does not show the current Menu Bar design.

## Version history

See the repository's [GitHub Releases](https://github.com/conmac7/The-HTML-Converter-Suite/releases) for published versions and release notes.
