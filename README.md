# Travel Agency Web App

The React front-end for a travel agency web application — the client that talks to the Travel Agency REST API. Coursework for the Cloud Technologies module (MSc Computer Science, NTU).

## What it does

- **Flight search and booking:** search flights and manage bookings through the REST API.
- **Destination pages:** images, weather, directions, nearby cuisine and nearby attractions for any location, all served by the API's `/place` endpoints.
- **Currency-aware prices:** the selected currency is handled through the API's currency-conversion gateway.

## Tech stack

React 18, Redux Toolkit with react-redux, Material UI 5, Tailwind CSS, Axios, React Router 6

## Getting started

1. Clone the repository.
2. Make sure the [Travel Agency REST API](https://github.com/scarioEva/travel-agency-rest-api) is running.
3. Run `npm install`, then `npm start`. The app opens at http://localhost:3000.

## Related repositories

- [travel-agency-rest-api](https://github.com/scarioEva/travel-agency-rest-api) — the Node.js/Express API this app calls
- [cur_conv_web_serivces](https://github.com/scarioEva/cur_conv_web_serivces) — the Java currency-conversion service on Tomcat
