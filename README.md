# The HTML Converter Suite

![The HTML Converter Suite](jpg-png/converter-suite-app-icon.png)

A lightweight, responsive, self-hosted collection of six everyday converters in a single HTML file, built with plain HTML, CSS, and JavaScript. The suite brings them together in one interface, with a compact, macOS-inspired floating Menu Bar for theme selection and an application Dock for switching between converters.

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
- **Time:** milliseconds (ms), seconds (s), minutes (min), hours (h), days (d), weeks (wk), months (mo), and years (yr).
- The Time converter supports real-time, bidirectional conversion across all eight units: entering a value in any unit automatically updates the other seven units.
- **Segmented duration input:** Enter durations using seven independently editable fields for years, months, weeks, days, hours, minutes, and seconds (`YY:MO:WK:DD:HH:MM:SS`). The fields synchronize with the Time converter, and duration components accept non-negative whole numbers without clock-style limits.
- **Duration formatter:** Display an elapsed duration using any of thirty-five selectable output formats, covering Years, Months, Weeks, Days, Hours, Minutes, and Seconds. Eight Quick Format cards provide one-click access to common formats, while the **More formats** dropdown provides the remaining 27 formats.
- Month-based formats display total elapsed average Gregorian months without rolling them into years. Year-based formats display average Gregorian years followed by the selected remaining units, which can include months, weeks, days, hours, minutes, and seconds.
- **Duration formatter precision:** Results are rounded according to the smallest unit displayed in the selected format. Integer-based decomposition and rounding carry handling keep the resulting components consistent.
- **Average Gregorian durations:** 1 year = 365.2425 days; 1 month = 30.436875 days; 1 week = 7 days. The year and month averages are used for duration-unit conversions and the Duration Formatter's month/year calculations. The date-range calculator instead uses actual calendar month lengths and leap years.
- **Date-range duration calculator:** Select a starting date and time and an ending date and time to calculate a calendar-based years/months/weeks/days/hours/minutes/seconds breakdown, alongside seven separate elapsed-duration totals: years, months, weeks, days, hours, minutes, and seconds.
- The date-range breakdown uses the entered local calendar dates and clock times, with actual month lengths and leap years. Remaining whole calendar days are divided into complete seven-day weeks and leftover days. The seven aggregate totals are calculated independently from actual elapsed milliseconds; total days can therefore be fractional when a range crosses a daylight-saving transition.
- **macOS-inspired floating Menu Bar** with a dedicated Theme dropdown.
- **Three selectable themes:** Green Neon Terminal, Dark, and Light.
- Theme preferences are saved in the browser's `localStorage` when browser storage is available.
- **macOS-inspired application Dock** for switching between the six converters.
- Responsive layout for desktop, tablet, and mobile screens.
- Input validation and automatic conversion as you type.
- **Display precision:** Area, Length, and Mass use whichever rounding rule keeps more precision: up to eight significant digits or rounding to the nearest whole unit. Large results can therefore display more than eight significant digits.
- **Number input:** Accepts decimal points or commas and comma/point thousands grouping. When a single separator is followed by exactly three digits (for example, `1,234`), the browser's locale determines whether it is treated as a decimal or thousands separator.
- Standalone application: no JavaScript framework, package installation, or build step required.

## Currency conversion and offline support

The currency converter retrieves the USD/EUR reference rate from the [Frankfurter API](https://frankfurter.dev/), using the European Central Bank (ECB) rate provider.

- When an internet connection is available, the app can retrieve an updated rate. Each successfully retrieved online rate is automatically saved to the browser's `localStorage` when browser storage is available, including the rate, its date, and its retrieval timestamp.
- The latest successfully retrieved rate can be embedded directly in a downloaded copy of the standalone HTML file using **Save Rate for Offline Use**.
- When the app starts, it checks both the embedded HTML snapshot and any valid snapshot saved in the browser's `localStorage`. If both are valid, it uses the one with the newer retrieval timestamp (`retrievedAt`, falling back to `savedAt`); if their timestamps are identical, the embedded snapshot takes priority. If only one valid snapshot is available, it uses that one. Browser-stored snapshots are specific to that browser profile and application origin.
- If an online refresh fails, the most recently available saved rate is retained.
- When internet connectivity returns, the app automatically attempts to retrieve an updated rate.

**Saving a portable offline copy:** Open the Currency converter while online and allow it to retrieve an exchange rate. Select **Save Rate for Offline Use** to download an updated HTML file containing that rate. If you opened the app directly from disk, select the original HTML file when prompted. If you opened it through a web server, the download starts without a file-selection step. Replace your existing application file with the downloaded copy. The embedded rate then travels with the HTML file when you transfer it between computers, servers, or browser profiles, and remains available offline without relying on browser storage.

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
│   ├── arrow-duration-formatter.png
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
