# The HTML Converter Suite

![The HTML Converter Suite](jpg-png/converter-suite-app-icon.png)

A lightweight, responsive, self-hosted collection of six everyday unit converters in a single HTML file, built with plain HTML, CSS, and JavaScript. The suite brings them together in one interface, with a compact, macOS-inspired floating Menu Bar for theme selection and an application Dock for switching between converters.

![Application screenshot showing the Green Neon Terminal, Dark, and Light themes](jpg-png/app-screenshot.jpg)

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
- **Segmented duration input:** Enter durations using independently editable years, days, hours, minutes, and seconds fields (`YY:DD:HH:MM:SS`), with automatic synchronization across all seven duration units.
- **Duration formatter:** Display a duration using any of eight selectable formats: `Seconds`, `Minutes:Seconds`, `Hours:Minutes`, `Hours:Minutes:Seconds`, `Days:Hours:Minutes:Seconds`, `Months:Days`, `Months:Days:Hours:Minutes:Seconds`, or `Years:Months:Days:Hours:Minutes:Seconds`.
- The two month-based formats display total elapsed average Gregorian months and do not roll them into years. The years-based format displays average Gregorian years followed by the remaining months, days, hours, minutes, and seconds.
- **Duration formatter precision:** Results are rounded to the nearest minute in `Hours:Minutes`, to the nearest day in `Months:Days`, and to the nearest second in the other six formats.
- **Average Gregorian durations:** 1 year = 365.2425 days; 1 month = 30.436875 days. These averages are used for conversions between duration units and for the month/year calculations in the Duration formatter. The date-range calculator instead uses actual calendar month lengths and leap years.
- **Date-range duration calculator:** Select a starting date and time and an ending date and time to calculate a calendar-based years/months/days/hours/minutes/seconds breakdown, displayed alongside the total elapsed duration in days.
- The date-range breakdown uses the entered local calendar dates and clock times, with actual month lengths and leap years. The separate total-days result uses the browser's local time zone and actual elapsed milliseconds divided by 24 hours, so it can be fractional when a range crosses a daylight-saving transition.
- **macOS-inspired floating Menu Bar** with a dedicated Theme dropdown.
- **Three selectable themes:** Green Neon Terminal, Dark, and Light.
- Theme preferences are saved in the browser using `localStorage`.
- **macOS-inspired application Dock** for switching between the six converters.
- Responsive layout for desktop, tablet, and mobile screens.
- Input validation and automatic conversion as you type.
- **Numerical precision:** Area, Length, and Mass conversion results are displayed to up to eight significant digits, preserving useful precision across small and large magnitudes.
- **Number input:** Accepts decimal points or commas and comma/point thousands grouping. When a single separator is followed by exactly three digits (for example, `1,234`), the browser's locale determines whether it is treated as a decimal or thousands separator.
- Standalone application: no JavaScript framework, package installation, or build step required.

## Currency conversion and offline support

The currency converter retrieves the USD/EUR reference rate from the [Frankfurter API](https://frankfurter.dev/), using the European Central Bank (ECB) rate provider.

- When an internet connection is available, the app can retrieve an updated rate. Every successful online rate retrieval is also automatically saved to the browser's `localStorage`, including the rate, its date, and its retrieval timestamp.
- The latest successfully retrieved rate can be embedded directly in a downloaded copy of the standalone HTML file using **Save Rate for Offline Use**.
- When the app starts, it checks both the embedded HTML snapshot and any valid snapshot saved in the browser's `localStorage`. If both are valid, it uses the one with the newer retrieval timestamp (`retrievedAt`, falling back to `savedAt`); if their timestamps are identical, the embedded snapshot takes priority. If only one valid snapshot is available, it uses that one. Browser-stored snapshots are specific to that browser profile and application origin.
- If an online refresh fails, the most recently available saved rate is retained.
- When internet connectivity returns, the app automatically attempts to retrieve an updated rate.

**Saving a portable offline copy:** Open the Currency converter while online and allow it to retrieve an exchange rate. Select **Save Rate for Offline Use** to download an updated HTML file containing that rate. Replace your existing application file with the downloaded copy. The embedded rate then travels with the HTML file when you transfer it between computers, servers, or browser profiles, and remains available offline without relying on browser storage.

**First-use requirement:** A fresh application file does not contain an embedded exchange rate. It needs an internet connection at least once to retrieve the first rate, which is then automatically saved to the browser's `localStorage` and can be embedded in a portable offline copy. On later starts, a valid browser-stored snapshot can also be restored when it is newer than the embedded snapshot; if both snapshots have identical retrieval timestamps, the embedded snapshot takes priority. Exchange rates are reference rates, not guaranteed bank, card, or cash-exchange transaction rates.

Rates embedded in the HTML file are not tied to a browser profile or application origin and do not expire automatically. Rates saved in `localStorage` remain specific to the browser profile and application origin; they are not portable between computers or browser profiles unless you embed the rate in a downloaded HTML copy using **Save Rate for Offline Use**.

## Run locally

1. Download or clone this repository.
2. Open `releases/The-HTML-Converter-Suite.html` in a modern web browser.

For more consistent browser storage behavior and access from other devices on your local network, serve the repository through a local HTTP server and open the resulting address. To access it from a phone or tablet, the computer hosting the server and the mobile device must be connected to the same network, and the server must accept local-network connections.

## Self-hosting

The application is a static HTML file and can be served by any static web server. No backend service is required. All five non-currency converters, including the Time converter and its date-range calculator, work without an external service. Internet access is only needed to retrieve or refresh the currency reference rate; an exchange rate embedded in the HTML file supports offline currency conversion. Use **Save Rate for Offline Use** to create an updated, portable copy containing the latest successfully retrieved rate.

## Repository structure

```text
.
├── LICENSE
├── README.md
├── jpg-png/
│   ├── app-screenshot.jpg
│   ├── converter-suite-app-icon.png
│   ├── logo-for-converter-suite-96px.png
│   └── logo-for-converter-suite.png
└── releases/
    ├── The-HTML-Converter-Suite.html   # Current application
    ├── converter-suite-v2.html
    └── temperature-converter.ver.1.0.html
```

The repository's image assets are organized in the `jpg-png/` directory. The [application screenshot](jpg-png/app-screenshot.jpg) shows the Temperature converter in all three available themes.

The recommended current application file is [`releases/The-HTML-Converter-Suite.html`](releases/The-HTML-Converter-Suite.html). Selected earlier standalone HTML versions are also retained in the `releases/` directory.

## Version history

See the repository's [GitHub Releases](https://github.com/conmac7/The-HTML-Converter-Suite/releases) for published versions and release notes.

## License

The original application source code and project documentation in this repository are licensed under the [MIT License](LICENSE).

The MIT License does not cover image assets (including logos, screenshots, icons, and reference images) or other third-party materials unless a separate license or explicit notice says otherwise. Those materials remain subject to the rights of their respective owners.
