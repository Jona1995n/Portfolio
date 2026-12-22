# SWE PORTFOLIO

### PROJECTS

---

# <img src="assets/icons/hiredharbor.jpg" width="40" alt=""> Hired Harbor

Native iOS app for tracking job applications through every stage of a hiring pipeline, also available on Google Play.

- **UI & architecture:** SwiftUI with MVVM
- **Persistence:** SwiftData for applications, recruiters and stage history
- **Analytics:** Swift Charts for application activity, interview/offer rates and stage timelines
- **Monetization:** StoreKit 2 subscriptions (Premium) plus Google Mobile Ads
- **Concurrency & testing:** async/await throughout; XCTest unit tests
- **Export:** CSV report generation from the local store

---

<p>
  <img src="assets/hiredharbor/01-jobs.png" width="200" alt="Hired Harbor job applications list">
  <img src="assets/hiredharbor/02-dashboard.png" width="200" alt="Hired Harbor dashboard">
  <img src="assets/hiredharbor/03-charts.png" width="200" alt="Hired Harbor charts">
  <img src="assets/hiredharbor/04-timeline.png" width="200" alt="Hired Harbor application timeline">
</p>

---

### Tech stack

- Swift
- SwiftUI
- SwiftData
- SwiftCharts
- StoreKit2
- MVVM
- GoogleAds
- Async/Await
- XCTest

---

[<img width="358" alt="AppStore copy" src="https://github.com/Jona1995n/Portfolio/assets/79124628/2517ee73-9e66-44a8-a88a-d705cea77067">](https://apps.apple.com/us/app/hired-harbor/id6477761282?platform=iphone)[<img width="420" alt="Screenshot 2024-03-15 at 3 34 14 AM" src="https://github.com/Jona1995n/Portfolio/assets/79124628/9ba1c982-1a8f-4aad-86ec-3cd89d322835">](https://play.google.com/store/apps/details?id=com.jge.jobtrack&hl=en_US&gl=US)

---

# <img src="assets/icons/agrochess.jpg" width="40" alt=""> Agro Chess

Cross-platform chess app (iOS, Android and web) with offline bots and real-time online play. Rebuilt from an earlier Unity version as a TypeScript monorepo.

- **Monorepo:** npm workspaces with `shared/` (wire protocol, time controls, chat filter), `server/` and `client/`
- **Client:** React 19 + Vite, wrapped as native iOS and Android apps with Capacitor
- **Chess engine:** custom 0x88 move generator with alpha-beta search and an opening book, running in a Web Worker. Verified against standard perft suites; searches ~200k positions/sec versus ~450/sec with chess.js. Three difficulty levels, the hardest reaching depth 5+ within a 1.8 s budget
- **Game server:** Node WebSocket server and the single source of truth online: it validates every move and runs the clocks, so a modified client can't cheat on time or legality
- **Multiplayer:** private room codes, quick-match queues by time control, reconnect-and-resume within 60 s (even after the app is killed), rematches, rate limiting, chat filtering and report/block
- **Infrastructure:** Docker image deployed on Fly.io behind `wss://chess.agrotechlabs.com`, with health checks; player reports emailed via Nodemailer
- **Testing:** Vitest suites across shared, server and client; strict TypeScript typechecking

[Play in your browser](https://agrotechlabs.com/games/agrochess/)

---

<p>
  <img src="assets/agrochess/01-home.png" width="260" alt="AgroChess home screen">
  <img src="assets/agrochess/02-bots.png" width="260" alt="AgroChess play the computer">
  <img src="assets/agrochess/03-game.png" width="260" alt="AgroChess game in progress">
</p>

---

### Tech stack

- TypeScript
- React
- Vite
- Capacitor
- Node.js
- WebSockets
- Web Workers
- Docker
- Fly.io
- Vitest

---

[![AppStore copy](https://github.com/Jona1995n/Portfolio/assets/79124628/2517ee73-9e66-44a8-a88a-d705cea77067)](https://apps.apple.com/us/app/agro-chess/id6541750926?platform=iphone)

---

# <img src="assets/icons/shelfticker.png" width="40" alt=""> ShelfTicker

Android app that turns grocery receipts into per-store price history, comparing every item with your last visit like a stock ticker.

- **On-device OCR:** Google ML Kit text recognition, so scanning works offline and receipts never leave the phone
- **Receipt parser:** custom parser for common US receipt formats: Costco item numbers, tax flags and instant-savings discount lines, `2 @ 3.49` quantity lines, per-pound items and Walmart-style barcode suffixes. Covered by JVM unit tests
- **Validation:** review screen flags when parsed line items don't add up to the receipt total
- **Data layer:** Room database with DAOs and a market-analytics layer that computes biggest movers, a same-basket index across visits and an overall store index
- **UI:** Jetpack Compose with Material 3 and Navigation Compose; custom sparkline and price-history charts; receipt-shaped PDF export through the share sheet
- **Release builds:** R8 shrinking and obfuscation, with mapping files kept for de-obfuscating crash reports

---

<p>
  <img src="assets/shelfticker/1-home.png" width="200" alt="ShelfTicker home screen">
  <img src="assets/shelfticker/3-trip.png" width="200" alt="ShelfTicker trip view">
  <img src="assets/shelfticker/4-movers.png" width="200" alt="ShelfTicker store movers">
  <img src="assets/shelfticker/6-receipt.png" width="200" alt="ShelfTicker digital receipt">
</p>

---

### Tech stack

- Kotlin
- Jetpack Compose
- Material 3
- Room
- Google ML Kit (text recognition)
- Navigation Compose
- R8 (shrinking and obfuscation)

---

# <img src="assets/icons/agro.jpg" width="40" alt=""> Agro Booking

Native iOS appointment-booking platform with a custom backend, connecting customers with local service providers.

- **iOS client:** UIKit and Swift with MVVM; Realm as the local database
- **Backend:** Django REST Framework API in Python with token authentication (endpoints below)
- **Roles:** user authentication with admin and basic-user roles
- **Real-time:** WebSocket-based chat between customers and providers; push notifications through APNs
- **Services:** Firebase, Google Maps for provider locations, Google Mobile Ads

---

<p>
  <img src="assets/agrobooking/agro-1.jpg" width="200" alt="Agro Booking screenshot 1">
  <img src="assets/agrobooking/agro-2.jpg" width="200" alt="Agro Booking screenshot 2">
  <img src="assets/agrobooking/agro-3.jpg" width="200" alt="Agro Booking screenshot 3">
  <img src="assets/agrobooking/agro-4.jpg" width="200" alt="Agro Booking screenshot 4">
</p>

---

### Tech stack

- UIkit
- Swift
- MVVM
- Realm
- Python
- Django
- Firebase
- GoogleMaps
- GoogleAds
- User authentication/roles (Admin/ Basic user)
- APN Notifications
- Real-time chat app (websockets)

---

[![AppStore copy](https://github.com/Jona1995n/Portfolio/assets/79124628/2517ee73-9e66-44a8-a88a-d705cea77067)](https://apps.apple.com/us/app/agro-llc/id1666372892?platform=iphone)

---

### Agro Backend Request methods
I built Agro's backend using Django REST framework and Python.

---

| Method   | URL                                      | Description                              |
| -------- | ---------------------------------------- | ---------------------------------------- |
| `GET`    | `/api/facility/`                         | Retrieve all facilities.                 |
| `GET`    | `/api/review/?facility=\(facility.id!)`  | Retrieve reviews for facility by id.     |
| `GET`    | `/api/facility/\(id)/`                   | Retrieve specific facility by id.        |
| `POST`   | `/api/api-token-auth/`                   | Create a new api token.                  |
| `POST`   | `/api/facility/`                         | Create a new facility.                   |
| `POST`   | `/api/review/`                           | Create a new review.                     |
| `PUT`    | `/api/facility/\(id)/`                   | Update facility information by id.       |
| `DEL`    | `/api/facility/\(id)/`                   | Delete a facility by id.                 |

## Headers

| Header key        | Description                              |
| ----------------- | ---------------------------------------- |
| `Accept`          | `application/json`                       |
| `Authorization`   | `AGRO_AUTH_TOKEN`                        |

#### Facility item

```
{
        "id": 97,
        "name": "Your Citys Maid LLC",
        "category": "Cleaning",
        "phone_number": "(347) 591-1111",
        "address": "Manhattan 1574",
        "email_address": "yourcitysmaid@email.com",
        "lat": 40.7209,
        "lon": -74.0007,
        "reviews": [
            {
                "facility": 97,
                "title": "Great Service!",
                "body": "On time, efficient, and left my place spotless",
                "time": "1712025691",
                "stars": 5,
                "email": "jonathannunez@email-com",
                "user": "Jona Nunez"
            }
        ]
}
```

#### Post review item

```
{
    "facility": 97,
    "title": "Great Service!",
    "body": "On time, efficient, and left my place spotless",
    "time": "1712025691",
    "stars": 5,
    "email": "jonathannunez@email-com",
    "user": "Jona Nunez"
}
```
---

CONTACT INFO

Jonathan Nunez

Email: [jona@agrotechlabs.com](mailto:jona@agrotechlabs.com)

LinkedIn: [linkedin.com/in/jona-nun](https://www.linkedin.com/in/jona-nun)

Website: [agrotechlabs.com](https://agrotechlabs.com)
