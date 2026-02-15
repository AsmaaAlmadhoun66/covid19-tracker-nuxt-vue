# COVID-19 Tracker – Nuxt.js SPA

A single-page application to track and visualize COVID-19 statistics by country. Built with **Nuxt.js**, **Vue 2**, and **TypeScript**.

---

## Features

- **Country search** – Autocomplete search to find and filter data by country name
- **Dual view** – Switch between **chart view** (bar chart) and **table view** (paginated data)
- **Data table** – Paginated table with:
  - Country name  
  - Active cases  
  - Deaths  
  - Recoveries  
  - Row totals for the current page
- **Pagination** – First / Last / Prev / Next and page numbers for browsing all countries
- **Charts** – Bar chart (Vue-Chart.js) for COVID-19 data visualization
- **Live API** – Data from [COVID-19 API](https://api.covid19api.com) (countries list and live country stats)
- **Responsive UI** – Bootstrap-Vue layout and components
- **State management** – Vuex store for API base URL and app state
- **TypeScript** – Full TypeScript support via Nuxt TypeScript build
- **Tests** – Jest with Vue Test Utils, coverage for components and pages

---

## Tech Stack & Libraries

| Category        | Technology |
|----------------|------------|
| **Framework**  | [Nuxt.js](https://nuxtjs.org) 2 (Vue 2 SSR-capable framework) |
| **Language**   | [TypeScript](https://www.typescriptlang.org/) |
| **UI**         | [Bootstrap-Vue](https://bootstrap-vue.org/) (Bootstrap 4 components for Vue) |
| **Charts**     | [Chart.js](https://www.chartjs.org/) + [vue-chartjs](https://vue-chartjs.org/) |
| **HTTP**       | [Axios](https://github.com/axios/axios) |
| **State**      | [Vuex](https://vuex.vuejs.org/) |
| **Search**     | [vuejs-auto-complete](https://github.com/charliekassel/vuejs-autocomplete) |
| **Testing**    | [Jest](https://jestjs.io/) + [Vue Test Utils](https://vue-test-utils.vuejs.org/) + [ts-jest](https://kulshekhar.github.io/ts-jest/) |
| **API**        | [COVID-19 API](https://api.covid19api.com) |

---

## Skills & Concepts Used

- **Nuxt.js** – File-based routing, layouts, `nuxt.config.js`, SSR toggle
- **Vue 2** – Components, `data`, `methods`, lifecycle hooks (`created`, `mounted`)
- **Vuex** – Centralized state (e.g. `apiUrl`)
- **TypeScript** – Typed Nuxt runtime and build
- **REST API** – `GET /countries`, `GET /live/country/:name/status/confirmed`
- **Async/await** – Fetching countries and cases with Axios
- **Reusable components** – `BarChart`, `Logo`, `App`, autocomplete
- **Pagination** – Client-side paging with configurable `perPage`
- **Chart.js** – Bar chart with responsive options
- **Jest** – Unit tests and coverage for Vue components and pages

---

## Prerequisites

- **Node.js** (v14+ recommended)
- **npm** or **yarn**

---

## Setup & Run

```bash
# Install dependencies
npm install

# Development (hot reload at http://localhost:3000)
npm run dev

# Production build
npm run build

# Start production server
npm run start

# Generate static site
npm run generate

# Run tests
npm test
```

---

## Project Structure

```
├── assets/          # Global CSS (e.g. custom.css)
├── components/      # BarChart, Logo, etc.
├── layouts/         # default.vue layout
├── pages/           # index.vue (main page), App.vue (chart view)
├── plugins/         # Nuxt plugins
├── store/           # Vuex store (apiUrl)
├── static/          # Static assets
├── nuxt.config.js   # Nuxt configuration
├── tsconfig.json    # TypeScript config
└── jest.config.js   # Jest config
```

---

## API

The app uses [COVID-19 API](https://api.covid19api.com):

- **Base URL:** `https://api.covid19api.com`
- **Endpoints used:**
  - `GET /countries` – List of countries
  - `GET /live/country/{name}/status/confirmed` – Live stats per country

---

## License

MIT (or your chosen license).
