# NairaWatch 🇳🇬

NairaWatch is a responsive, browser-based currency and cryptocurrency tracker focused on the Nigerian Naira (NGN). It retrieves exchange-rate and crypto-market data from public APIs, displays selected values in Naira, and includes a currency converter for quick calculations.

## Features

- **USD to NGN overview:** Highlights the latest USD/NGN conversion rate returned by the exchange-rate service.
- **Multi-currency rates:** Displays Naira equivalents for USD, GBP, EUR, CAD, CNY, ZAR, GHS, and AED.
- **Cryptocurrency prices:** Shows Bitcoin, Ethereum, and BNB prices in NGN, including their reported 24-hour percentage change.
- **Currency converter:** Converts between NGN, USD, GBP, EUR, and CAD using the fetched exchange-rate data.
- **Automatic refresh:** Requests updated exchange and crypto data every five minutes.
- **Manual retry:** Provides retry controls when either data request fails.
- **Light and dark themes:** Includes a theme toggle and saves the selected preference in browser localStorage.
- **Responsive navigation:** Provides a collapsible navigation menu on smaller screens.
- **Last-updated indicator:** Displays the local time when exchange-rate data was last fetched successfully.

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- [ExchangeRate-API](https://www.exchangerate-api.com/) for currency conversion rates
- [CoinGecko API](https://www.coingecko.com/en/api) for cryptocurrency prices
- Font Awesome for interface icons
- Google Fonts: Sora and Inter

## Project structure

```text
NairaWatch-/
├── index.html   # Page structure and interface sections
├── style.css    # Layout, responsive styles, and theme variables
├── script.js    # API requests, rendering, converter, and interactions
└── README.md    # Project documentation
```

## Getting started

NairaWatch is a static frontend project and does not require a package installation or build process.

1. Clone the repository:

   ```bash
   git clone https://github.com/CDS-hub01/NairaWatch-.git
   ```

2. Open the project folder.
3. Open `index.html` in a browser, or serve the folder with a local development server such as the VS Code Live Server extension.
4. Make sure the browser has an internet connection so the external APIs and hosted fonts can load.

## Using the application

- Visit the **Exchange Rates** section to compare selected currencies against the Naira.
- Visit **Crypto** to view the supported cryptocurrency prices and 24-hour changes.
- In **Converter**, enter an amount, choose the source and target currencies, and use the swap control to reverse them.
- Use the moon/sun control to switch themes. The selected theme is saved in that browser.
- If a data section fails to load, use its **Retry** button.

## API and data notes

- Exchange-rate values are requested from ExchangeRate-API with USD as the base currency. The displayed cross-currency values and converter calculations are derived from that returned rate table.
- Cryptocurrency values are requested from CoinGecko in NGN.
- Data availability, accuracy, update frequency, and request limits depend on the external API providers. This project does not independently verify market prices.
- The page refreshes its data requests every five minutes while it remains open. The last-updated label refers to the successful exchange-rate fetch.

## Security and project limitations

- **The ExchangeRate-API key is currently embedded in the client-side JavaScript.** Any key included in browser-delivered code is publicly visible. Treat the existing key as exposed: rotate or replace it with the provider, and do not put a replacement secret key in this repository. A production implementation should make authenticated API requests through a backend or serverless function.
- This is a frontend demonstration. It has no backend, database, user accounts, or server-side data storage.
- The theme preference is stored locally in the browser. No personal profile or financial account data is managed by the app.
- The converter is an informational calculator, not a payment, trading, remittance, or financial transaction service.
- API failures, rate limits, connectivity issues, or changes to provider response formats can prevent data from loading.

## Customization

- Update the displayed currency list in the `currenciesToShow` array in `script.js`.
- Update the supported crypto assets in the `cryptosToShow` array and the CoinGecko request URL together.
- Adjust theme colors and layout variables in the `:root` section of `style.css`.
- Keep API credentials out of frontend source code. Use a server-side integration for any private credential.

## Author

Built by **CDS** as a frontend development project.

- GitHub: [CDS-hub01](https://github.com/CDS-hub01)
