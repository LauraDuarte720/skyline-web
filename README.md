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

| Email | Demo password | Role | Airline |
| --- | --- | --- | --- |
| `customer1@skyline.com` | `customer123` | `CUSTOMER` | — |
| `seller1@skyline.com` | `seller123` | `AIRLINE_SELLER` | Avianca |
| `airline1@skyline.com` | `airline123` | `AIRLINE_ADMIN` | Avianca |
| `airline2@skyline.com` | `airline123` | `AIRLINE_ADMIN` | Wingo |
| `admin@skyline.com` | `admin123` | `ADMIN` | — |

## Screens

### Public

| Route | Screen | What it does |
| --- | --- | --- |
| `/` | Home | Shows featured destinations and airlines with their extra services, using data from the backend. |
| `/login` | Sign in | Validates sign-in details and saves the JWT. Available to signed-out visitors through `guestGuard`. |
| `/register` | Register | Creates a customer account. Available to signed-out visitors through `guestGuard`. |
| `/catalogue` | Flight search | Shows one-way and round-trip results as cards. Search by origin, destination, date and passenger count. Return options match the outbound airline and depart after the outbound flight arrives. |

### Booking flow

| Route | Screen | What it does |
| --- | --- | --- |
| `/book` | Flight summary | Confirms the chosen flights and creates a booking. |
| `/passengers` | Passengers | Collects passenger details and identifies the booking holder. |
| `/seat-selector` | Seats | Shows a cabin map for each leg so travelers can select or release seats. |
| `/luggage` | Luggage | Lets travelers adjust bags for each passenger. |
| `/extra-services` | Extra services | Shows active services in a paginated catalogue with Previous and Next controls, a page count and text search that waits briefly after typing. |
| `/payment` | Payment | Displays the remaining time, the booking total and the simulated payment form. |
| `/confirmation` | Confirmation | Summarizes the paid booking. |

`leaveBookingGuard` prompts travelers before they leave an unfinished step from passenger details through payment. If they confirm, the app requests cancellation and clears the local booking state. [Checkout guard](src/app/guards/leave-booking-guard.ts)

### Customers (`CUSTOMER`)

| Route | Screen | What it does |
| --- | --- | --- |
| `/my-bookings` | My bookings | Shows bookings linked to the signed-in customer and lets them cancel pending bookings. |

### Airline staff (`AIRLINE_ADMIN` and `AIRLINE_SELLER`)

| Route | Screen | What it does |
| --- | --- | --- |
| `/airline` | My airline | Opens the airline dashboard. |
| `/airline/aircrafts` | Aircraft | Lists the airline's fleet and registers aircraft. |
| `/airline/legs` | Flight legs | Lists scheduled legs with pagination and lets staff schedule a leg using an aircraft from their fleet. |
| `/airline/extra-services` | Extra services | Lists services with search and pagination and lets staff create or remove them. |
| `/airline/sellers` | Sellers | Lists and registers sellers for the airline. Available to `AIRLINE_ADMIN` only. |

### Platform administrators (`ADMIN`)

| Route | Screen | What it does |
| --- | --- | --- |
| `/admin` | Administration | Opens the platform dashboard and shows the fleet ranking. |
| `/admin/airlines` | Airlines | Lists airlines and lets administrators create airlines. |
| `/admin/airline-admins` | Airline administrators | Lists and registers administrators for a selected airline. |

On protected routes, `roleGuard` sends signed-out visitors to the sign-in page and redirects users with an ineligible role to the home page with a notice. The menu reflects the signed-in user's role. Spring Boot validates the token and enforces permissions on protected API requests.

## Architecture

Skyline Web is an Angular 22 single-page application. The router maps each URL to a standalone page component inside a shared layout. Components render the interface and validate user input with reactive forms. Bootstrap and Font Awesome provide the shared styles and icons. [Route definitions](src/app/app.routes.ts)

**API access.** Pages call Angular services grouped by resource, such as flights, bookings and airlines. These services use `HttpClient` and RxJS to exchange JSON with Spring Boot. Interfaces in `flights/` describe the request and response shapes, and the environment configuration selects the API address. The backend owns prices, availability and booking status. [Booking API client](src/app/services/booking.ts) · [Backend API mapping](https://github.com/Joab-SC/skyline#domain-to-api-mapping)

**State and access.** Angular signals expose the current session and itinerary to components. `BookingFlowService` keeps the itinerary and booking ID in tab-scoped session storage, while `AuthService` keeps the login token and roles in local storage. The HTTP interceptor attaches the bearer token to API requests and handles expired sessions. [Booking state](src/app/services/booking-flow.ts) · [Session service](src/app/services/auth.ts)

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

## Booking state across pages

The seat screen uses the booking ID to load the reservation and the selected leg to fetch its cabin map. Seat and price changes go through the API. [Booking flow state](src/app/services/booking-flow.ts) · [Seat selector](src/app/components/seat-selector/seat-selector.ts)
