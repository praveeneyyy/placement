# Course Enrollment Backend (`fsd-23-course-enrollment`)

Node.js, Express, and Mongoose backend connected to MongoDB Atlas.

## Project Structure

```text
fsd-23-course-enrollment/
├── .gitignore
├── README.md
└── backend/
    ├── .env            # Local environment variables (gitignored)
    ├── index.js        # Express server & MongoDB connection
    ├── package.json    # Backend dependencies & scripts
    └── User.js         # Mongoose User schema & model
```

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express (`^5.3.0`)
- **Database & ODM:** MongoDB Atlas with Mongoose (`^9.13.2`)
- **Environment Config:** `dotenv` (`^18.0.10`)

## Setup & Running Locally

1. Navigate to the `backend` directory and install dependencies:

   ```bash
   cd backend
   npm install
   ```

2. Configure `backend/.env`:

   ```env
   PORT=5000
   MONGO_URI=mongodb+srv://<db_username>:<db_password>@<cluster-url>/
   ```

3. Start the server:

   ```bash
   npm start
   ```

   Or directly:

   ```bash
   node index.js
   ```

## Live Server & Endpoints

- **Base URL:** http://localhost:5000
- **Health Check:** http://localhost:5000/health

### `GET /health`

Returns the server status and MongoDB connection state:

```json
{
  "status": "ok",
  "db": "connected"
}
```

## Data Models

### `User` (`backend/User.js`)

| Field | Type | Constraints / Notes |
| --- | --- | --- |
| `name` | `String` | Required, trimmed |
| `email` | `String` | Required, trimmed, unique, lowercase |
| `passwordHash` | `String` | Required, `select: false` (excluded by default) |
| `role` | `String` | Required, enum: `["STUDENT", "INSTRUCTOR"]` |
| `active` | `Boolean` | Default: `true` |
| `enrolledCourseCount` | `Number` | Default: `0`, min: `0` |
| `lastLoginAt` | `Date` | Default: `null` |
| `createdAt` / `updatedAt` | `Date` | Managed via `timestamps: true` |
| `version` | `Number` | Managed via `versionKey: "version"` |
