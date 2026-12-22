# SWE PORTFOLIO

### PROJECTS

---

# <img src="assets/icons/agrochess.jpg" width="40" alt=""> Agro Chess

Fast, timed chess for quick matches on the go, against friends or the computer.

- Time controls from 1 to 20 minutes
- Countdown clocks for each player
- One tap back to the menu to start a new game

[Play in your browser](https://agrotechlabs.com/games/agrochess/)

---

<p>
  <img src="assets/agrochess/01-home.png" width="260" alt="AgroChess home screen">
  <img src="assets/agrochess/02-bots.png" width="260" alt="AgroChess play the computer">
  <img src="assets/agrochess/03-game.png" width="260" alt="AgroChess game in progress">
</p>

---

TECHNOLOGIES:
- Unity
- C#
- XCode
  
---

[![AppStore copy](https://github.com/Jona1995n/Portfolio/assets/79124628/2517ee73-9e66-44a8-a88a-d705cea77067)](https://apps.apple.com/us/app/agro-chess/id6541750926?platform=iphone)

---

# <img src="assets/icons/hiredharbor.jpg" width="40" alt=""> Hired Harbor

A job-search companion for organizing and tracking applications in one place.

- Track and bookmark applications
- Charts of your application activity
- Export your applications as a CSV report

---

<p>
  <img src="assets/hiredharbor/01-jobs.png" width="200" alt="Hired Harbor job applications list">
  <img src="assets/hiredharbor/02-dashboard.png" width="200" alt="Hired Harbor dashboard">
  <img src="assets/hiredharbor/03-charts.png" width="200" alt="Hired Harbor charts">
  <img src="assets/hiredharbor/04-timeline.png" width="200" alt="Hired Harbor application timeline">
</p>

---

TECHNOLOGIES:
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

# <img src="assets/icons/agro.jpg" width="40" alt=""> Agro Booking

Appointment booking for everyday services, from haircuts and dental checkups to car service and pet care.

- Live provider availability
- Instant confirmations and reminders
- Ratings and reviews

---

<p>
  <img src="assets/agrobooking/agro-1.jpg" width="200" alt="Agro Booking screenshot 1">
  <img src="assets/agrobooking/agro-2.jpg" width="200" alt="Agro Booking screenshot 2">
  <img src="assets/agrobooking/agro-3.jpg" width="200" alt="Agro Booking screenshot 3">
  <img src="assets/agrobooking/agro-4.jpg" width="200" alt="Agro Booking screenshot 4">
</p>

---

TECHNOLOGIES:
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
