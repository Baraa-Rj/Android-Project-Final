# Car Wash Booking

**An Android app and its API for running a car wash.** Customers book and pay from a wallet, employees see their team's jobs, and managers run the services, teams and bookings.

![Java 11](https://img.shields.io/badge/Java-11-ED8B00?logo=openjdk&logoColor=white)
![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/database-MySQL-4479A1?logo=mysql&logoColor=white)

| Customer | Employee | Manager |
|---|---|---|
| Register cars | See the team and its bookings | Create, edit, activate and retire services |
| Book, reschedule and cancel a service | Move a booking through its stages | Build teams and add members |
| Top up a wallet and see every transaction | View a profile | Assign teams to bookings |
| Follow past and upcoming bookings | | Manage employees |

The app opens a different home screen for each role, and the API checks the role again on every request after sign-in. The rules are in [`backend/RBAC_POLICY.md`](backend/RBAC_POLICY.md).

## How it is built

```mermaid
flowchart LR
    subgraph app [Android app, MVVM]
      V[Activities and<br/>fragments] --> VM[ViewModels<br/>LiveData] --> R[Repositories]
    end
    R -- "Retrofit and Volley<br/>JWT on every call" --> API[FastAPI]
    API -- "role checks" --> DB[(MySQL)]
```

| Part | Contents |
|---|---|
| [`app/`](app/src/main/java/com/example/myapplication) | Java, Material Design, view models and repositories |
| [`backend/`](backend) | FastAPI routers for authentication, users, cars, services, bookings, teams and wallet |
| [`API.md`](API.md), [`ARCHITECTURE.md`](ARCHITECTURE.md) | Endpoints and design notes |

- **One place for the token.** An OkHttp interceptor adds the JWT to every Retrofit request, so no screen handles it.
- **Useful error messages.** FastAPI's validation errors are parsed and shown next to the field that caused them.

## Run it

**Backend**

```bash
git clone https://github.com/Baraa-Rj/Android-Project-Final
cd Android-Project-Final/backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

It reads a `.env` file with `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` and `JWT_SECRET_KEY`.

**App**

Open the project in Android Studio and run it. The API address is set for a Genymotion emulator (`http://10.0.3.2:8000`). For Android Studio's own emulator, change it to `10.0.2.2` in `RetrofitClient.java` and `VolleyClient.java`.

**Tests**

```bash
./gradlew test
```

30 unit tests cover sign-in, the car list and token storage.

## Not finished

- The complete database schema is not in the repository. `backend/migrations/` holds only one change to it.
- Push notifications are not implemented.
- The wallet is a balance inside the app, not a connection to a payment provider.

University final project.
