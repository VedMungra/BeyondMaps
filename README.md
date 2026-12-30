# BeyondMaps

A website for a travel agency. Customers browse tours and send inquiries; the agency manages its
tours and follows up on leads. There is no online payment: it collects leads, not bookings.

Built with React 19, Node.js, Express 5 and MongoDB.

## What it does

**Customers**

- Browse tour packages and group trips by region and location
- See the itinerary, inclusions, package options, departures and photos for each tour
- Log in with a phone number and one-time code
- Send an inquiry, get a confirmation email, and track its status on their account page
- Leave a review with a rating and photos

**Admins**

- Add, edit and delete tours, locations and amenities
- Upload a cover photo and a gallery for each tour
- Move inquiries through `Pending`, `Contacted` and `Closed`

## How it works

```mermaid
flowchart LR
    U[React app] -->|"/api/v1"| E[Express API]
    E --> M[(MongoDB)]
    U -->|one-time code| F[Firebase]
    E -->|checks the login| F
    E --> S[Email over SMTP]
    E --> C[Cloudinary or local disk]
```

Things worth a look in the code:

- **Two login systems.** Admins use an email and password. Customers prove their phone number to
  Firebase, and the API verifies that before issuing its own token.
- **Admin sign-up is locked.** It needs a secret key on the server and is refused if none is set.
- **Express 5 broke two security packages.** `req.query` can no longer be reassigned, so
  [app.js](backend/app.js) cleans each value in place instead.
- **Abuse limits.** Each IP address gets 10 login attempts per 15 minutes and 5 inquiries per hour.
- **A failed email never loses a lead.** The inquiry is saved first.

[PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md) covers the models, routes and known gaps.

## Run it

You need Node.js 20 or later and a MongoDB database, local or on Atlas.

```bash
git clone https://github.com/VedMungra/BeyondMaps.git
cd BeyondMaps
cp .env.example .env        # fill in the values below
cd backend && npm install && npm run dev
```

In a second terminal:

```bash
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

| Variable | Needed for |
| --- | --- |
| `MONGO_URI` | Everything |
| `JWT_SECRET`, `JWT_EXPIRE` | Logins |
| `ADMIN_REGISTER_KEY` | Creating an admin account with `POST /api/v1/auth/register` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `FROM_EMAIL`, `FROM_NAME` | Confirmation emails; [Mailtrap](https://mailtrap.io) works for testing |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Optional cloud photo storage; otherwise photos go to local disk |

**Customer login also needs Firebase:**

1. Turn on the Phone provider under Authentication → Sign-in method.
2. Save a service account key as `backend/firebase-service-account.json`. Never commit it.
3. Put the web app's settings in `frontend/.env`: `VITE_FIREBASE_API_KEY`,
   `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`,
   `VITE_FIREBASE_MESSAGING_SENDER_ID` and `VITE_FIREBASE_APP_ID`.

To run only the API in Docker, use `docker compose up --build -d`. It listens on port 5000 and
still needs your MongoDB address in `.env`.

## Known gaps

- The hosted copy has no working database at the moment, so run it locally to try it.
- There are no automated tests yet, only manual check scripts in `backend/scripts/`.
- Admins cannot reset a forgotten password.
