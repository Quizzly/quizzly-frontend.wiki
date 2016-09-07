`electron-packager ~/Developer/Quizzly/quizzly-client/ QuizzlyApp --version=1.3.5 --out=~/Applications --overwrite --icon=~/Downloads/QuizzlyLogo.png.icns`

## Quizzly Quickstart

`git clone <repo_url>`

`cd quizzly-frontend`

`npm i`

`node server`

go to `localhost:4000/entrance`

## Technologies Used

[ReactJS](https://facebook.github.io/react/docs/getting-started.html)

[React Router](https://github.com/reactjs/react-router)

[ReactJS Style-Guide](https://github.com/airbnb/javascript/tree/master/react)

## Anatomy of Project

### `public`

This folder contains `bundle.js` (when the app is compiled using `webpack -p` for production), `index.tpl.html`, and `index.html`.

`bundle.js` has all of the application logic in it

`index.tpl.html` is the template that compiles into `index.html`

`index.html` is the main webpage


### `public/assets/img`

This folder holds all of the images

### `public/assets/js`

This folder holds all of the JS libraries that are ***not*** ReactJS files like `Chart.js`.

### `public/assets/scss`

This folder holds all of the "global" scss files

### `src`

This folder holds all of the ReactJS JavaScript files that run the app

### `src/index.js`

This file is our client side react-router.  This is a great place to start when trying to understand the flow of our Single Page Application (SPA).

### `src/components/`

This folder has all of the ReactJS Components that are "unique".  As in, these components are only used in one place.

### `src/elements/`

This folder has all of the ReactJS Components that are "not unique".  Think really small for these components like buttons, dropdowns, modals, panels, wells, inputs, etc.

### `src/modules/`

This folder holds custom JavaScript libraries.  Think of things like string manipulation, string formatting, api reference calls, static global variables such as URLs and constants.