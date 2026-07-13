# markusolsson.com

## Project setup

Use Node 16, as specified in `.nvmrc`.

```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```

### Compiles and minifies for production
```
npm run build
```

### Lints and fixes files
```
npm run lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).

## Rendering and SEO

This site remains a client-rendered Vue 2 SPA. The production build does not
prerender component markup: adding a browser-based prerender step would add a
Chromium dependency and deployment risk to the existing Node 16 Azure Static
Web Apps pipeline.

`public/index.html` therefore contains a concise static fallback with Markus's
role, the Ulna project description, and direct links. Search engines and users
without JavaScript receive the essential content, while the Vue app replaces
it in JavaScript-capable browsers. A future migration to a statically rendered
framework would remove this tradeoff and expose the complete page in the
initial HTML response.
