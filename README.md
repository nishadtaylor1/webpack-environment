# webpack-course

This is a simple project created for a Webpack course. It demonstrates a basic setup of a web application using Webpack, Express, and hot reloading for a development environment.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

You need to have [Node.js](https://nodejs.org/) and [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/) installed on your machine.

### Installing

1. Clone the repository:
   ```sh
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```sh
   cd webpack-course
   ```
3. Install the dependencies:
   ```sh
   npm install
   ```
   or
   ```sh
   yarn install
   ```

## Available Scripts

In the project directory, you can run the following commands:

### `npm start` or `yarn start`

Runs the app in the development mode using `webpack-dev-server`.<br>
Open [http://localhost:8080](http://localhost:8080) to view it in the browser.

The page will reload if you make edits.<br>

### `npm run build` or `yarn build`

Builds the app for production to the `dist` folder.<br>
It correctly bundles the app in production mode and optimizes the build for the best performance.

### `npm run dev` or `yarn dev`

Runs the custom Express server with `nodemon`. This provides hot-reloading for the server-side code and uses `webpack-dev-middleware` to serve the frontend.

## Project Structure

-   **`config/`**: Contains the Webpack configuration files. `webpack.dev.js` is used for the development environment.
-   **`dist/`**: This directory contains the bundled and optimized code after running the `build` script. This is the code that would be deployed to a production server.
-   **`src/`**: This directory contains the source code for the application.
    -   **`images/`**: Contains images used in the application.
    -   **`server/`**: Contains the Express server code.
    -   **`index.html`**: The main HTML template.
    -   **`main.css`**: The main stylesheet for the application.
    -   **`main.js`**: The main JavaScript entry point for the frontend.
-   **`package.json`**: Lists the project's dependencies and defines the scripts.
