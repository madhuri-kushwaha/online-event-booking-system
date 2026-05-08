# Online Event Booking and Management System (TCS iON Case Study)

A full-stack responsive web application for managing event bookings.

## Tech Stack
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Backend**: Node.js, Express
- **Database**: MySQL
- **Authentication**: JWT (JSON Web Token) with bcrypt hashing

## System Architecture
### User Roles
- **Guest**: Browse events.
- **User**: Register, login, book events (JWT required).
- **Organizer**: Create & manage events (Pending admin approval).
- **Admin**: Full control over users, bookings, and event approvals.

### Booking Logic
- Ticket ID Format: `TKT + event_id + user_id + short_timestamp`
- Seat availability check before each booking.

## Setup Instructions

1. **Database**:
   - Execute `database/schema.sql` in your MySQL server.
2. **Environment**:
   - Update `.env` with your `DB_USER`, `DB_PASSWORD`, and a `JWT_SECRET`.
3. **Install & Run**:
   ```bash
   npm install
   node server/app.js
   ```
   Server runs on `http://localhost:5000`.




