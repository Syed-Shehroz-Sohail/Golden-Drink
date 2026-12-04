# Golden Drink

Golden Drink is a single-page product website for a fruit-flavored beverage made with turmeric-derived curcumin. It introduces the drink, presents its product highlights, profiles the CEO, and lists the business address, phone number, and email alongside an embedded map of its Lahore location.

The landing page is written in HTML, with Bootstrap for the responsive layout and AOS for scroll animations. Vite runs the development server and builds the site. The project installs React and React DOM 19.3.1, but the landing page currently has no React mount element. Edit `index.html` to change what visitors see.

## Run locally

Use Node.js 24 LTS. From the project directory, install the locked dependencies and start the development server.

```bash
npm ci
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Where to make changes

| To change | Edit |
| --- | --- |
| Product copy, navigation, CEO profile, or contact details | [index.html](index.html) |
| Layout, typography, and colors | [public/assets/css/style.css](public/assets/css/style.css) |
| Mobile navigation, scroll behavior, or animation setup | [public/assets/js/main.js](public/assets/js/main.js) |
| Product and brand images | [public/assets/img/](public/assets/img/) |
| React starter component and its smoke test | [src/App.jsx](src/App.jsx) and [src/App.test.js](src/App.test.js) |

## Build and test

```bash
npm run build
npm test
```

Publish the generated `build/` directory to a static host. Google Fonts and the embedded map load from external services. The existing automated test checks the React starter component. To verify landing-page changes, open the site and check the navigation, layout, and contact section at desktop and mobile widths.
