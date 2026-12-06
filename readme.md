# KAKAN — A taste of Bicol

A responsive food and culture website exploring the Bicol Region of the Philippines. Discover 35 dishes across all six provinces, read their stories, and explore ingredients and preparation steps.

## Features

- Explore six provinces through photo cards and expandable local food menus.
- Browse 35 dishes, filter by province, and search by dish name, province, or ingredient.
- Expand dish stories and recipe details without leaving the page.
- Check off ingredients while preparing a recipe. Checkmarks last for the current page session and reset on reload.
- Use the site on desktop and mobile, with keyboard navigation, visible focus indicators, a skip link, and reduced-motion support.

## Provinces and dishes

| Province | Dishes | Examples |
| --- | ---: | --- |
| Albay | 6 | Bicol Express, Pinangat, Chili Ice Cream |
| Camarines Sur | 9 | Kinalas, Pansit Bato, Laing Pizza |
| Camarines Norte | 6 | Sinanglay, Angko, Sinantolan |
| Catanduanes | 5 | Kaluko, Steamed Tabugok, Ginataang Kinis |
| Masbate | 4 | Pinakro na Batag, Kandingga, Ginataang Bago |
| Sorsogon | 5 | Pinausukang Laing, Timitim, Kinagang |
| **Total** | **35** | |

## Screenshots

Captured from the running app. Desktop views use a 1440 × 1000 viewport; the mobile view uses 390 × 1200.

### Desktop home

![KAKAN desktop home page with its introduction and Bicol Express feature](docs/screenshots/desktop-home.png)

### Province explorer

![Photo cards for the six Bicol provinces and their local food menus](docs/screenshots/provinces.png)

### Dish browser

![Dish browser showing province filters, ingredient search, and Albay food cards](docs/screenshots/dish-browser.png)

### Mobile home

<img src="docs/screenshots/mobile-home.png" alt="KAKAN mobile home page with stacked introduction and featured dish" width="390">

## Technology

The app uses HTML, CSS, and vanilla JavaScript. It is a static frontend with no backend, database, package installation, or build step. Photos are stored in `assets/`; DM Sans and Playfair Display load from Google Fonts when online, with local fallback fonts available.

## Project structure

- `src/index.html` - page markup
- `src/style.css` - styles and responsive layout
- `src/script.js` - dish filtering, search, and interactive details
- `assets/` - images and favicon
- `docs/screenshots/` - app screenshots used in this README

## Run locally

From the project root, start a simple local server:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000/src/](http://localhost:8000/src/) in a browser.

The site is a static frontend and does not require dependencies or a build step.

## Using the app

1. Select **Explore the flavors** or **The provinces** to browse the region.
2. Choose a province card to jump to its dishes, or use **The food** to open the full dish browser.
3. Select a province filter or enter a dish, province, or ingredient in the search field. Search and province filters work together; choose **All provinces** and clear the search to see every dish.
4. Select **Read the story** for a longer description, then **Ingredients & recipe** to reveal the ingredient checklist and procedure.

## Editing content

Update province cards, dish descriptions, ingredients, and procedures in `src/index.html`. Adjust colors, typography, and responsive layouts in `src/style.css`, and filtering or story interactions in `src/script.js`. Place new photos in `assets/` and use relative paths from the HTML file.

When adding or removing dishes, also update the displayed dish counts in the markup, the default result message in `src/script.js`, and the table above.
