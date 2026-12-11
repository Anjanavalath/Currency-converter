Currency Converter
A clean, responsive web-based Currency Converter built with HTML, CSS, and JavaScript. It dynamically populates currency dropdowns, updates country flags automatically, and fetches live exchange rates.

Features
Dynamic Currency Dropdowns: Populates currency options from countryList (codes.js), defaulting to USD to INR.

Automatic Flag Updates: Updates country flags via FlagsAPI whenever a currency changes.

Amount Validation: Defaults to 1 if the amount field is left empty or set below 1.

Instant Conversion on Load & Submit: Calculates exchange rates automatically on page load and when clicking Get exchange rate.

Project Structure
Plaintext
currency-converter/
├── index.html   # Page structure and form layout
├── style.css    # Card layout, flexbox alignment, and button styling
├── app.js       # Dropdown population, flag updates, and exchange rate logic
└── codes.js     # Currency-to-country code mapping (countryList)
