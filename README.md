# Skyline Web

Skyline Web is the Angular frontend for Skyline, a flight booking platform. Travelers can compare itineraries, reserve a seat on each leg, add bags and services, and complete a simulated payment. Airline staff manage the fleet and schedules behind those searches. Platform administrators onboard airlines and compare fleet sizes. The companion API owns the booking rules and stores the data. [Skyline backend](https://github.com/Joab-SC/skyline)

## Team contributions

Laura and Joab built the browser application and the Spring Boot API together. A single booking brings their work together, from finding a connection with enough seats to recording the payment and showing the traveler a confirmation.

- **Laura Camila Duarte Quiceno** built the home page, sign-in and registration, role-based navigation, customer booking history, and the airline and platform dashboards. She developed the passenger, luggage and extra-service forms. On the backend, her work included connecting-flight search, seat assignment, and releasing capacity when a booking is cancelled or expires.
- **Joab Leandro Suárez Correa** connected airport lookup and one-way and round-trip search to the API, carried the selected itinerary across screens, and built the cabin seat selector, timed payment form and confirmation page. He added fleet and schedule lists to the airline dashboard. His backend work included persistence, JWT access control and the payment gateway used by checkout.

## Run locally

Start the API and the frontend in separate terminals. The default backend accepts requests from `http://localhost:4200`. If you serve Angular from another origin, set `CORS_ALLOWED_ORIGINS` on the backend.

**1. Start the API with JDK 21.** The Gradle Wrapper starts Spring Boot with an in-memory H2 database populated from the bundled schedule.

```sh
git clone https://github.com/Joab-SC/skyline.git
cd skyline
```

Run `.\gradlew.bat bootRun` in Windows PowerShell or `./gradlew bootRun` on macOS or Linux. The API listens on port 8080. [Local Swagger UI](http://localhost:8080/swagger-ui.html)

**2. Start the web app.** Use npm and a supported Node.js version, for example Node 24.15 or later in the 24.x series.

```sh
git clone https://github.com/LauraDuarte720/skyline-web.git
cd skyline-web
npm ci
npm start
```

Open the app on port 4200. The development server uses `http://localhost:8080/api` from `environment.development.ts`. Running `npm run build` uses the production API URL in `environment.ts`. [Open Skyline locally](http://localhost:4200) · [Environment configuration](src/environments)

## Try a booking

1. Open the flight catalogue. Continue as a guest, or sign in with the customer account below to keep the booking in your history.
2. Search for **one passenger from Bogotá (BOG) to Cartagena (CTG) on December 15, 2026**. The sample schedule includes a direct Wingo flight and a LATAM connection through Armenia (AXM). For a round trip, choose **December 20, 2026** as the return date. Another seeded one-way search is Bogotá to Medellín (MDE) on December 1, 2026.
3. Select an itinerary, confirm the flights and enter the passenger and booking holder details. Open the cabin map for each leg, then choose luggage and any available extra services. The booking has a 20-minute payment window.
4. At payment, use the demo card `4242 4242 4242 4242`, a sample cardholder name, a future expiry and a three-digit CVV. Approval opens the confirmation page. To try a decline, use the test number ending in `0002` shown on the form. The browser sends a simulated payment token to the API.

### Demo accounts

The backend creates these local development accounts at startup. You can also register a new customer at `/register`.

| Email | Demo password | Role | What to try |
| --- | --- | --- | --- |
| `customer1@skyline.com` | `customer123` | `CUSTOMER` | Book a flight and view it in the customer's booking history. |
| `seller1@skyline.com` | `seller123` | `AIRLINE_SELLER` | Register aircraft, schedule legs and manage extras for Avianca. |
| `airline1@skyline.com` | `airline123` | `AIRLINE_ADMIN` | Manage Avianca's inventory and register its sellers. |
| `airline2@skyline.com` | `airline123` | `AIRLINE_ADMIN` | Manage Wingo's inventory and sellers. |
| `admin@skyline.com` | `admin123` | `ADMIN` | Create airlines, register their administrators and view the fleet ranking. |

## Main features

- **Compare itineraries.** Search by airports, travel dates and passenger count. For a round trip, the catalogue filters return options to the selected outbound airline and arrival time.
- **Customize a booking.** Enter passenger details, select seats on the cabin map for each leg, adjust luggage by passenger and browse optional services before reviewing the total.
- **Pay and review reservations.** The checkout screen shows the time left to pay and the result of the simulated charge. Signed-in customers can open their history and cancel pending bookings.
- **Manage airline operations.** Airline staff can choose an aircraft from their fleet when scheduling a leg and maintain the extras travelers see. Platform administrators can compare fleet sizes and manage airline accounts.

### Screens and roles

| Who can use it | Routes | What to try |
| --- | --- | --- |
| Visitors | `/`, `/catalogue` | Explore featured destinations and airlines, inspect their extras, and search by route, date and passenger count. |
| Signed-out visitors | `/login`, `/register` | Sign in or create a customer account. |
| Travelers, including guests | `/book`, `/passengers`, `/seat-selector` | Confirm the itinerary, enter the holder and passenger details, and assign or release seats by leg. |
| Travelers, including guests | `/luggage`, `/extra-services`, `/payment`, `/confirmation` | Adjust bags per passenger, search the paginated catalogue of active extras as you type, pay and review the confirmed booking. |
| Signed-in customers | `/my-bookings` | View bookings made with the account and cancel a pending one. |
| Airline administrators and sellers | `/airline`, `/airline/aircrafts`, `/airline/legs`, `/airline/extra-services` | Register aircraft, schedule a leg using an aircraft from the fleet, browse paginated legs, and search, create or retire extras. |
| Airline administrators | `/airline/sellers` | List and register sellers for their own airline. |
| Platform administrators | `/admin`, `/admin/airlines`, `/admin/airline-admins` | View the fleet ranking, create airlines, and list or register an airline's administrators. |

## Architecture

Skyline Web is an Angular 22 single-page application. The router maps each URL to a standalone page component inside a shared layout. Components render the interface and validate user input with reactive forms. Bootstrap and Font Awesome provide the shared styles and icons. [Route definitions](src/app/app.routes.ts)

**API access.** Pages call Angular services grouped by resource, such as flights, bookings and airlines. These services use `HttpClient` and RxJS to exchange JSON with Spring Boot. Interfaces in `flights/` describe the request and response shapes, and the environment configuration selects the API address. The backend owns prices, availability and booking status. [Booking API client](src/app/services/booking.ts) · [Backend API mapping](https://github.com/Joab-SC/skyline#domain-to-api-mapping)

**State and access.** Angular signals expose the current session and itinerary to components. `BookingFlowService` keeps the itinerary and booking ID in tab-scoped session storage, while `AuthService` keeps the login token and roles in local storage. Route guards control page navigation, and the HTTP interceptor attaches the token to requests. The backend checks permissions when it receives each protected request. [Booking state](src/app/services/booking-flow.ts) · [Session service](src/app/services/auth.ts)

### Directory tree

```text
skyline-web/
├── src/
│   ├── main.ts                 Bootstraps the Angular application
│   ├── styles.css              Global styles and shared form feedback
│   ├── environments/           Development and production API URLs
│   └── app/
│       ├── app.config.ts       Router and HTTP providers
│       ├── app.routes.ts       Page routes and guards
│       ├── components/         Booking pages, staff dashboards and shared UI
│       ├── flights/            Typed requests, responses and booking state
│       ├── services/           API calls, session state and notifications
│       ├── guards/             Sign-in, role and checkout navigation rules
│       ├── interceptor/        Bearer token and expired-session handling
│       └── validators/         Shared form validation
├── public/                     Static assets
├── angular.json                Serve, build and test configurations
├── package.json                npm scripts and dependencies
└── vercel.json                 Routes direct page visits to the Angular app
```

Run `npm run build` to compile the production bundle or `npm test` to start the configured Vitest runner. The booking walkthrough above exercises the browser and API together.

## Booking and navigation flow

- **Following a booking across pages.** When a traveler selects an itinerary, `BookingFlowService` keeps the flights, passenger count and booking ID in signals backed by `sessionStorage`. The seat screen uses the booking ID to load the reservation and the selected leg to fetch its cabin map. Seat and price changes go through the API. [Booking flow state](src/app/services/booking-flow.ts) · [Seat selector](src/app/components/seat-selector/seat-selector.ts)
- **Leaving checkout.** From passenger entry through payment, the route guard asks before abandoning an unfinished step. If the traveler confirms, the app requests cancellation and clears the local flow. The paid confirmation page can be left freely. [Checkout guard](src/app/guards/leave-booking-guard.ts)
- **Signing in and changing roles.** The auth service stores the token and roles in `localStorage`. The interceptor sends the bearer token and handles an expired session. The menu reflects the user's role. Protected pages redirect signed-out users to login and users with an ineligible role to the home page. The API enforces permissions on each protected request. [Route definitions](src/app/app.routes.ts) · [HTTP interceptor](src/app/interceptor/auth-interceptor.ts)
