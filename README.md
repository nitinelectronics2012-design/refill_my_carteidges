# Refill My Cartridges

A mobile app (Android and iOS) that lets school staff order printer cartridge refills, A4 copier paper and pens from your agency, plus a backend that stores users, emails request letters and sends a daily pending-requests report.

## Features

**For users (mobile app)**
- Sign up with name, middle name, surname, age, gender, school name, school ID and principal's name.
- Log in with the school ID as username and the principal's name in CAPITAL LETTERS as password.
- Each account gets **50 cartridge refills**. The home screen shows how many remain (50 - used) on a cartridge gauge.
- Order cartridge refills, A4 paper reams, blue pens, red pens and black pens with simple +/- steppers.
- See every past request with its status (pending or completed).

**For the agency**
- Every request is emailed to your inbox as a formal letter.
- A daily email lists each user's pending requests and item totals.
- A web portal shows pending requests per user and lets you mark requests as done.

## Project structure

```
refill-my-cartridges/
├── backend/                 Node.js + Express + SQLite API
│   ├── server.js            API, email letters, daily report, admin routes
│   ├── admin.html           Agency portal page
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── package.json
│   └── .env.example         Settings template
└── mobile/                  Expo (React Native) app
    ├── App.js               Login, sign-up and home screens
    ├── app.json             App name and bundle IDs
    ├── package.json
    └── .env.example         Backend URL template
```

## 1. Run the backend with Docker

Requirements: Docker and Docker Compose.

```bash
cd backend
cp .env.example .env
# edit .env (see the table below)
docker compose up -d --build
```

The API listens on port 3000. Check it with `curl http://localhost:3000/health`.
Data is kept in the `rmc-data` Docker volume, so it survives restarts and rebuilds.

### Settings (`backend/.env`)

| Variable | Purpose |
|---|---|
| `JWT_SECRET` | Long random string used to sign login tokens. |
| `ADMIN_KEY` | Secret key for the agency portal. |
| `ORDER_EMAIL_TO` | Inbox that receives request letters and the daily report. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Mail account used to send emails. For Gmail, use an app password. |
| `MAIL_FROM` | Sender name and address shown on emails. |
| `REPORT_CRON` | When the daily report is sent, in cron format. Default `0 20 * * *` (8 pm). |
| `TZ` | Time zone for the report, for example `Asia/Kolkata`. |
| `CARTRIDGE_LIMIT` | Refills per user. Default `50`. |

If SMTP is not configured, emails are printed in the server log instead of sent, which is useful for testing.

### Go live

iOS blocks plain `http`, so put the API behind HTTPS (Caddy, Nginx, or your cloud provider's load balancer) before building the store apps.

## 2. Run the mobile app

Requirements: Node.js 18+ and the Expo Go app on your phone for testing.

```bash
cd mobile
npm install
echo "EXPO_PUBLIC_API_URL=https://your-api-host" > .env
npx expo start
```

Scan the QR code with Expo Go (Android) or the Camera app (iOS).
For an Android emulator talking to a local backend, use `http://10.0.2.2:3000`.

### Build for the stores

Change `bundleIdentifier` and `package` in `mobile/app.json` to your own IDs, then:

```bash
npm install -g eas-cli
eas login
eas build:configure
eas build -p android    # produces an .aab for Google Play
eas build -p ios        # produces an .ipa for the App Store
eas submit -p android
eas submit -p ios
```

You need a Google Play developer account and an Apple Developer account. Add an app icon and splash image in `app.json` before submitting.

## 3. Agency portal

Open `https://your-api-host/admin?key=YOUR_ADMIN_KEY` to:
- see pending requests per user, with item totals;
- see the latest 200 requests and mark each one done;
- email today's report immediately.

## API reference

User endpoints (send `Authorization: Bearer <token>` where marked):

| Method | Path | Description |
|---|---|---|
| POST | `/api/signup` | Create an account. Returns the username and password. |
| POST | `/api/login` | Returns a token and the user's profile with remaining refills. |
| GET | `/api/me` | Current user and remaining refills (token). |
| GET | `/api/requests` | The user's request history (token). |
| POST | `/api/requests` | Send a request: `cartridges`, `paperReams`, `bluePens`, `redPens`, `blackPens`, `note` (token). |

Admin endpoints (send header `x-admin-key` or query `?key=`):
`GET /admin/api/pending`, `GET /admin/api/requests`, `POST /admin/api/requests/:id/complete`, `POST /admin/api/send-report`.

## Business rules

- Username is the school ID. Only one account per school ID is allowed.
- Password is the principal's name in capitals. It is stored hashed, and login is not case-sensitive for the password.
- The refill count used is the number of cartridges ordered, not the number of requests. A request that goes over the remaining balance is refused.
- A request stays **pending** until you mark it done in the portal.

## Security notes

- A password based on the principal's name is easy to guess. Consider letting users change their password after first login.
- Keep `.env` out of version control (it is already in `.dockerignore`) and use strong values for `JWT_SECRET` and `ADMIN_KEY`.
- Back up the `rmc-data` volume regularly.
