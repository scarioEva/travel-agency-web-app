# Travel Agency Web App

The React front-end for a travel agency web application — the client that talks to the Travel Agency REST API. Coursework for the Cloud Technologies module (MSc Computer Science, NTU).

## What it does

- **Flight search and booking:** search flights and book them through the REST API, then manage them under My Bookings.
- **Destination pages:** images, weather, directions, nearby cuisine and nearby attractions for any location, all served by the API's `/place` endpoints.
- **Alternate routes:** get directions and alternate routes between two places.
- **Currency-aware prices:** the selected currency is handled through the API's currency-conversion gateway, backed by the Java currency service.
- **Dashboard:** add new flight data, which the API stores in MongoDB together with the airline logo.

## Pages

| Route | Page | What it does |
| --- | --- | --- |
| `/` | Home | Flight search and destination highlights |
| `/booking` | Booking | Book a selected flight |
| `/my-bookings` | My Bookings | View and manage your bookings |
| `/destination-information` | Destination information | Images, weather, nearby cuisine and attractions for a place |
| `/alternate-route` | Alternate routes | Directions between two places |
| `/dashboard` | Dashboard | Add new flight data |

## How it works

- State is managed with Redux Toolkit — the store, actions and reducers live in `src/redux/`.
- All API calls go through a shared Axios client in `src/api/axios.js`.
- Routing is handled by React Router 6 in `src/routes/RouteController.jsx`.
- The UI is built with Material UI 5 components styled with Tailwind CSS, including a shared header, flight list, destination info cards and status modals.

## Tech stack

React 18, Redux Toolkit with react-redux, Material UI 5, Tailwind CSS, Axios, React Router 6

## Getting started

1. Clone the repository.
2. Make sure the [Travel Agency REST API](https://github.com/scarioEva/travel-agency-rest-api) is running.
3. Run `npm install`, then `npm start`. The app opens at http://localhost:3000.

## Related repositories

- [travel-agency-rest-api](https://github.com/scarioEva/travel-agency-rest-api) — the Node.js/Express API this app calls
- [cur_conv_web_serivces](https://github.com/scarioEva/cur_conv_web_serivces) — the Java currency-conversion service on Tomcat

## Copyright and Licence

Copyright (c) 2024 Akhil Ashokan. All rights reserved. Shared for
portfolio viewing only. No copying, reuse, redistribution, or submission
as coursework without written permission. See the [LICENSE](LICENSE) file.
