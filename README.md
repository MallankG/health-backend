# Health Backend

The REST API and live chat server for a patient and doctor health app. It stores users, appointments, vitals, health logs, medical reports and chat messages in MongoDB.

The web app that uses it is [health-frontend](https://github.com/MallankG/health-frontend).

## What it does

- Sign up and log in with a JWT (a signed token the app sends back to prove who you are). Passwords are hashed with bcrypt. Roles: patient, doctor, admin.
- Appointments: a patient requests one, a doctor accepts it, either side can cancel.
- Vitals: blood pressure, heart rate, glucose and other readings.
- Health logs: sleep and exercise entries.
- Reports: upload a PDF or image (with category and tags), list and delete them. Files are saved in `public/reports/`.
- Chat: messages between users go over Socket.IO (a live two-way connection) and are saved, so `GET /api/chat` can load the history.
- User search by name.

## Stack

Node.js, Express 4, MongoDB with Mongoose, Socket.IO, JSON Web Tokens, bcryptjs, Multer (file uploads), dotenv, morgan.

## API

| Area | Routes |
| --- | --- |
| Auth `/api/auth` | `POST /register`, `POST /login`, `POST /forgot-password`, `POST /reset-password`, `POST /reset-password-direct` |
| Appointments `/api/appointments` | `POST /book`, `GET /`, `PATCH /:id/cancel`, `PATCH /:id/accept` |
| Vitals `/api/vitals` | `POST /add`, `GET /`, `DELETE /:id` |
| Health logs `/api/healthlogs` | `POST /add`, `GET /`, `DELETE /:id` |
| Reports `/api/reports` | `POST /upload` (form field `file`), `GET /`, `DELETE /:id` |
| Chat `/api/chat` | `GET /?userId=...` |
| Users `/api/users` | `GET /search?q=...` |

Socket.IO event: `chatMessage` with `{ sender, receiver, message, sentAt }`.

## Setup and run

```bash
npm install
mkdir -p public/reports    # upload folder, not in git
node app.js                # http://localhost:3000 (or PORT)
```

Note: the `npm start` script points to `./bin/www`, which is not in this repo, so start the server with `node app.js`.

Create a `.env` file:

```
MONGO_URI=
JWT_SECRET=
PORT=3000
```

CORS allows `http://localhost:5173` (the Vite dev server) and the deployed frontend.

## Project structure

```
app.js          Express app, MongoDB connection, Socket.IO chat, server start
routes/         URL paths for each area
controllers/    the logic for each route
models/         Mongoose schemas: User, Appointment, Vital, HealthLog, Report, ChatMessage
public/         static files and uploaded reports
```

## Why

Patients keep their readings, reports and doctor visits in many places. This backend puts them in one place, so a patient and their doctor can see the same data, book visits and message each other.

## What I learned

- Structuring an Express API into routes, controllers and models.
- Hashing passwords in a Mongoose pre-save hook and issuing JWTs on login.
- Handling file uploads with Multer and serving them as static files.
- Adding live chat with Socket.IO next to a REST API on the same server, and saving messages to MongoDB.
- Using MongoDB aggregation to join appointments with user details.

## License

MIT License with Claude Restriction. See [LICENSE](LICENSE).
