# forkify

A recipe search and management web application built with vanilla JavaScript (MVC architecture) and the Forkify API v2.

## Features

- Search recipes by keyword or ingredient with paginated results
- View recipe details including cooking time, ingredients, and servings
- Adjust serving sizes dynamically with ingredient quantities formatted as fractions
- Bookmark favorite recipes (persisted in `localStorage`)
- Upload custom recipes via modal form

## Tech Stack

- HTML5 / SASS (SCSS)
- JavaScript (ES6+, MVC pattern)
- [Parcel](https://parceljs.org/) bundler
- [fraction.js](https://www.npmjs.com/package/fraction.js)
- [Forkify API v2](https://forkify-api.jonas.io/v2)

## Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure your API key (optional — only needed to upload recipes):**
   Searching, viewing recipes, adjusting servings, and bookmarks work without a key. To enable custom recipe uploads, generate a free key at https://forkify-api.jonas.io/v2 and set it in `src/js/config.js`:
   ```js
   export const KEY = '<YOUR_API_KEY>';
   ```

3. **Run the development server:**
   ```bash
   npm start
   ```
   Open the local URL printed in the terminal (usually `http://localhost:1234`).

4. **Build for production:**
   ```bash
   npm run build
   ```
   The production bundle is output to `./dist`.

## Project Structure

```text
├── index.html
├── package.json
└── src/
    ├── img/            # Logo, favicon, and SVG icon sprite
    ├── js/
    │   ├── config.js   # API URL, key, and app constants
    │   ├── controller.js
    │   ├── helpers.js  # AJAX fetch + timeout utility
    │   ├── model.js    # App state and API calls
    │   └── views/      # UI view classes
    └── sass/           # Modular SCSS stylesheets
```

## Credits

Based on the **forkify** project from [Jonas Schmedtmann's Complete JavaScript Course](https://twitter.com/jonasschmedtman).
