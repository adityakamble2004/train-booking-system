# RailYatra

A train booking system that shows how an AI agent can be given **limited, tracked access** to a real website, using the Model Context Protocol (MCP).

RailYatra is the demo project for the research topic **"Secure Access Control for Modern AI Applications Using the Model Context Protocol (MCP)"**, built for the MCA research project at Anantrao Pawar College of Engineering & Research (APCOE&R), Pune, under Savitribai Phule Pune University.

## The problem

When an AI agent books or buys something for you today, it usually does it with your own login:

- it gets your full profile and account access,
- nothing separates what you did from what the AI did,
- one mistake by the agent can cost real money.

## The idea

RailYatra puts the controls on the server instead of trusting the agent:

- The agent is a **delegated sub-user** of the owner, with its own scoped token. It never gets the owner's password.
- The token is limited by an **endpoint allowlist** and **usage limits**.
- A **payment started by the agent waits for the owner's approval**.
- Every action is **logged as a human or an AI action**.
- The owner can **revoke** the agent at any time.

## Architecture

```
React frontend (Vite, :5173)
    |-- public server -----> MySQL: train_manager
    |                        (suggest, search, schedule, no login)
    |
    '-- main server (:8081) -> MySQL: railyatra_main
         auth, profile, journeys, bookings,
         payments, agent delegation
              ^
              |  scoped agent token
         MCP server  <---- AI agent
```

| Part | Role |
| --- | --- |
| Public server | Open train data: station suggestion, train search, search by number, schedules. No login. |
| Main server (`railyatra-main`) | Everything private: authentication, profiles, bookings, payments and agent delegation. |
| Frontend | React app that talks to both servers. |
| Databases | `train_manager` (train data) and `railyatra_main` (users and bookings), both MySQL, migrated with Flyway. |

## Features

**Public**
- Station suggestion, train search, search by train number, schedule view
- Works without login and while the main server is down

**Accounts**
- Register, login, token refresh and logout with JWT
- Hashed passwords, revocable refresh tokens, role checks
- Profile, change password, saved passengers

**Booking**
- Journeys and seats opened by an admin
- Seat hold before payment, inside a database transaction (no double booking)
- PNR on confirmation, cancellation, my bookings
- Expiry job that releases unpaid holds

**Payments**
- Gateway interface with a mock implementation
- Signed webhook confirms payments, with refunds

**AI agent (MCP)**
- Delegated sub-user with a scoped token
- Endpoint allowlist, usage limits, owner-approved payment, revocation
- Activity log separating human and AI actions

## Project status

| Module | Status |
| --- | --- |
| Public server | Working |
| Authentication and profile | Working |
| Booking engine | Built, being tested |
| Mock payment gateway | Working |
| Frontend (search, account screens) | Working |
| Frontend (booking, payment, delegation screens) | In progress |
| MCP agent layer and activity log | In progress |

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Java, Spring Boot, Spring Security, JdbcTemplate |
| Auth | JWT access tokens, server-side refresh tokens |
| Database | MySQL, Flyway migrations |
| Frontend | React, Vite, Three.js (landing page) |
| Agent access | Model Context Protocol (MCP) |
| Testing | Postman, SQL checks |

## Getting started

### Prerequisites

- Java (version used by the project) and Maven or Gradle
- MySQL 8 or later
- Node.js and npm

### 1. Create the databases

```sql
CREATE DATABASE train_manager;
CREATE DATABASE railyatra_main;
```

Load the train data into `train_manager`.

### 2. Configure the servers

Set the database URL, username and password for each server in its `application.properties` (or `application.yml`). Keep passwords and the JWT secret out of Git; use environment variables or a local file that is in `.gitignore`.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/railyatra_main
spring.datasource.username=YOUR_DB_USER
spring.datasource.password=YOUR_DB_PASSWORD
server.port=8081
```

### 3. Run the servers

Start the public server, then the main server. Flyway creates the tables in `railyatra_main` on startup.

### 4. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

## API overview

**Public server (no login)**

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/trains/search?from=&to=` | Trains between two stations |
| GET | `/api/trains/by-number?trainNo=` | One train by its number |

Station suggestion and schedule endpoints are also served here.

**Main server (`/api/v1`, JWT required)**

| Area | What it covers |
| --- | --- |
| Auth | register, login, refresh, logout |
| Profile | profile, change password, saved passengers |
| Admin | open a journey, generate seats |
| Booking | availability, hold seats, confirm, cancel, my bookings |
| Payments | start payment, signed webhook, refunds |
| Agent | create and revoke delegations, approve payments, view activity |

## What an AI agent can and cannot do

The agent can search trains, check availability, read the passengers it needs, hold seats, and ask to pay. It can **never** log in as the owner, change the profile or password, use admin endpoints, approve its own payment, or create or revoke delegations.

## Testing

APIs are tested with Postman and checked in the database with SQL. Key checks:

- public search works with the main server stopped
- two users cannot hold the same seat
- a webhook with a bad signature is rejected
- an agent request outside its allowlist is rejected
- an agent payment waits for the owner's approval
- agent actions appear in the log as AI actions

## Limitations

- Mock payment gateway only; no real money moves
- Train data has no running-days information
- Seats are generated by the admin, not taken from real railway inventory
- Runs locally; not deployed

## Roadmap

- Finish booking, payment and delegation screens
- Finish the MCP layer and activity log
- Automated tests and CI
- Real payment provider, running days and cloud deployment

## Authors

- Kamble Aditya Balaji
- Yashshree Suryakant Sonavane

MCA, Anantrao Pawar College of Engineering & Research (APCOE&R), Pune. Affiliated to Savitribai Phule Pune University.

## License

Add a license (for example MIT) before making the repository public.
