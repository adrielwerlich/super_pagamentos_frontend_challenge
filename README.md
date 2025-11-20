# Super Pagamentos - Vue 3 Frontend Challenge

This is a frontend challenge project for a job application, built with Vue 3, showcasing a payment management dashboard with responsive design for both mobile and desktop devices.

## Project Overview

Super Pagamentos is a payment management system interface that displays:
- Billing charts and statistics
- Payment type analytics
- Conversion rates by payment method
- Transaction management
- Transfer authorization workflows
- Responsive layouts optimized for mobile and desktop

## Tech Stack

- **Vue 3** - Progressive JavaScript Framework
- **Vite** - Next Generation Frontend Tooling
- **Chart.js** - JavaScript charting library
- **Vue-chartjs** - Vue wrapper for Chart.js

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd) 
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

## Features

- 📱 Fully responsive design (mobile and desktop)
- 📊 Interactive charts and data visualization
- 🎨 Modern UI with custom components
- 🔄 Dynamic data filtering and date selection
- 💳 Payment method analytics
- 📈 Real-time statistics display

## Project Structure

```
src/
├── components/
│   ├── cards/
│   │   ├── both/          # Shared components
│   │   ├── desktop/       # Desktop-specific components
│   │   └── mobile/        # Mobile-specific components
│   ├── charts/            # Chart components
│   ├── Desktop.vue        # Desktop layout
│   └── Mobile.vue         # Mobile layout
└── icons/                 # SVG icons
```

## Responsive Breakpoints

- Desktop: > 1200px
- Tablet: 1000px - 1370px
- Mobile: < 1000px