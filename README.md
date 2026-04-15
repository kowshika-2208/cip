# College Information Portal (CIP)

Professional MVC web application for college administration with role-based dashboards for Admin, Faculty, and Student.

## Tech Stack
- Node.js + Express
- MySQL (`mysql2`)
- EJS templates
- JWT authentication (cookie-based)
- `bcrypt` password hashing
- Chart.js analytics
- PDFKit for hall ticket download

## Project Structure
- `config/` MySQL connection
- `models/` Data access layer
- `controllers/` Business logic
- `routes/` Route layer
- `middleware/` Auth and validation
- `public/` CSS/JS assets
- `views/` EJS templates
- `sql/` Schema and seed script
- `app.js` Entry point

## Setup
1. Copy `.env.example` to `.env` and update DB credentials.
2. Create tables:
   - Run `sql/schema.sql` in MySQL.
3. Install dependencies:
   - `npm install`
4. Seed sample data:
   - `npm run seed`
5. Start app:
   - `npm run dev`

Open: `http://localhost:3000/login`

## Sample Logins
- Admin: `admin@cip.edu / Admin@123`
- Faculty: `faculty@cip.edu / Faculty@123`
- Student: `student@cip.edu / Student@123`

## Security Features
- JWT auth and role-based middleware
- Password hashing with bcrypt
- Input validation with `express-validator`
- SQL injection protection through parameterized queries
- Centralized error pages/handlers