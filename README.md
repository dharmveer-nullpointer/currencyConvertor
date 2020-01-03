# 💱 Currency Converter

A simple web-based currency converter that fetches live exchange rates and displays country flags for selected currencies.

## Features

- Convert between **160+ currencies** using live exchange rates
- Country flags update dynamically based on selected currency
- Default conversion set to **USD → INR**
- Exchange rate is fetched and displayed on page load
- Input validation (defaults to 1 if empty or invalid)

## Tech Stack

- **HTML5**
- **CSS3**
- **JavaScript** (Vanilla JS, async/await)
- **[Currency API](https://github.com/fawazahmed0/currency-api)** — free exchange rate data
- **[Flags API](https://flagsapi.com/)** — country flag images
- **[Font Awesome](https://fontawesome.com/)** — icons

## Project Structure

```
CurrencyConverter/
├── index.html   # Main page structure
├── style.css    # Styling
├── app.js       # Core logic (API calls, DOM updates, event handling)
└── codes.js     # Currency code to country code mapping
```

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Yuki-Sn0ww/currencyConvertor.git
   ```
2. Open `CurrencyConverter/index.html` in your browser.

No build tools or dependencies to install — it runs directly in the browser.

## Usage

1. Enter the amount you want to convert.
2. Select the **From** and **To** currencies from the dropdowns.
3. Click **Get Exchange Rate**.
4. The converted amount will be displayed below the dropdowns.

## Future Improvements

- Add error handling for failed API requests
- Make the layout fully responsive for mobile devices
- Add a swap button to quickly switch the From/To currencies
- Support for historical exchange rate lookups

## Author

**Dhami** — [GitHub](https://github.com/Yuki-Sn0ww)
