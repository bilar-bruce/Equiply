# Equiply — USTP Campus Equipment Borrowing & Peer-to-Peer Lending Portal

**Equiply** is a full-stack campus equipment borrowing and peer-to-peer (P2P) lending management system built for the **University of Science and Technology of Southern Philippines (USTP)**. It enables students to discover and reserve laboratory attire, computation devices, and electronics in real time, allows verified student Peer Lenders to monetize idle academic gear under facility custody, and gives Custodians and Administrators strict role-segregated operational and governance consoles.

---

## Key Features

- **Real-Time Equipment Catalog & Live Updates:** Browse facility and peer-owned gear with instant category/availability/ownership filters, keyword search, technical specs modal, and live WebSocket updates powered by **Laravel Reverb**.
- **Atomic Double-Booking Protection:** Reservations execute inside **MongoDB Atlas multi-document ACID transactions**, preventing concurrent double-bookings (`HTTP 409 Conflict`).
- **Institutional Policy Compliance:**
  - **Flat-Rate Borrowing Fees in Philippine Peso (₱)** with a **24-hour maximum borrow cap** per reservation and **₱15.00/hour** automatic overdue fee calculation.
  - **30-Minute Pickup Window:** Unclaimed reservations automatically expire and release gear back to the catalog via scheduled and lazy expiry sweeps.
  - **Authorized Collateral Policy:** Replaces physical ID pawning with **Academic Clearance Hold (Digital Guarantee)** or **Refundable Cash Deposit**.
- **Peer-to-Peer (P2P) Lending & Payout Ledger:** Verified student Peer Lenders can register personal gear, bring it to the Facility Desk for physical intake verification, recall idle items, and track unclaimed vs. settled rental earnings.
- **Strict Role-Based Access Control (RBAC) & Segregation of Duties:**
  - **Guest Visitor:** Browse catalog and inspect technical specifications.
  - **Student Borrower:** Reserve gear, view digital Pickup Pass, manage active borrowings, and cancel pending reservations.
  - **Peer Lender (Student):** All borrower permissions plus the **My Listings** portal (with self-borrowing lockout).
  - **Custodian Staff:** Dedicated **Custodian Desk** (Checkout, Check-in with damage/overdue inspection, P2P Intake Queue, Maintenance Queue, Peer Payout settlement, Student Enrollment) and **Loan History** archive. Strictly excluded from borrowing gear or managing staff roles.
  - **Administrator:** Dedicated **Account Management** console (enroll students/staff, suspend/reactivate accounts, toggle P2P lending privileges for students, transition staff roles with self-demotion and self-suspension lockouts).
- **Hardened Authentication & Lifecycle Emails:** 10-digit USTP ID (`YYYY######`) or email sign-in, in-person desk provisioning (public self-registration disabled), mandatory first-login password change, OTP-based Forgot Password reset, and automated lifecycle emails (Resend / SMTP).

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | PHP 8.2+, Laravel 12, Laravel Sanctum (Bearer Token Auth), Laravel Reverb (WebSockets) |
| **Database** | MongoDB Atlas (`mongodb/laravel-mongodb` v5.x with Replica Set ACID Transactions) |
| **Frontend** | React 19, Vite 7, Tailwind CSS 4, Lucide React, Laravel Echo / Pusher JS |
| **Email** | Resend (`resend/resend-laravel`) or SMTP with automatic failover |
| **Testing** | PHPUnit 11 (66 automated feature & unit tests, 482 assertions) |

---

## Local Setup & Installation

### Prerequisites
- PHP 8.2+ with the `mongodb` PHP extension enabled
- Composer 2.x
- Node.js 20+ & npm
- A MongoDB Atlas cluster (or local MongoDB Replica Set)

### 1. Clone & Install Dependencies
```bash
git clone <your-repository-url>
cd Equiply
composer install
npm install
```

### 2. Environment Configuration
```bash
cp .env.example .env
php artisan key:generate
```
Update `.env` with your MongoDB Atlas URI (`DB_URI`), database name (`DB_DATABASE=equiply_db`), mail credentials (`RESEND_KEY` or `MAIL_*`), and Reverb keys (`REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`).

### 3. Initialize Database Indexes & Seed Demo Data
```bash
php artisan mongo:ping
php artisan mongo:init-indexes
php artisan db:seed
```

### 4. Run the Application (Development)
Run all services concurrently (Laravel server, queue worker, Reverb WebSocket server, and Vite dev server):
```bash
composer run dev
```
Or build production frontend assets:
```bash
npm run build
php artisan serve
```

---

## Seeded Demo Accounts

| Role | Name | 10-Digit USTP ID | Email | Password |
| :--- | :--- | :--- | :--- | :--- |
| **Student (Borrower)** | Alex Rivera | `2024300616` | `alex.rivera@campus.edu` | `password123` |
| **Student (Peer Lender)** | Jordan Lee | `2024301824` | `jordan.lee@campus.edu` | `password123` |
| **Custodian Staff** | Maria Santos | `2019100041` | `custodian@campus.edu` | `custodian123` |
| **Administrator** | System Administrator | `2015100001` | `admin@campus.edu` | `admin123` |

---

## Running Automated Tests

```bash
php artisan test
```
The test suite includes **66 tests (482 assertions)** covering RBAC segregation, adversarial input/NoSQL injection hardening, ACID double-booking concurrency, 24-hour borrow caps, 30-minute reservation expiry, overdue & damage fee computation, maintenance resolution, P2P intake & payout settlement, email/OTP auth lifecycle, and Reverb real-time broadcasting.

---

## Documentation

- **[User Manual](docs/USER_MANUAL.md)** — Complete role-by-role operational guide with screenshots.
- **[Data Schema & Collection Specifications](docs/SCHEMA.md)** — MongoDB collections, embedded documents, enums, and indexes.
- **[System & Database Testing Guide](docs/SYSTEM_TESTING_GUIDE.md)** — Automated test commands and manual verification scenarios.
- **[Production Deployment & Scheduler Guide](docs/DEPLOYMENT.md)** — Environment setup, Reverb, queue workers, and Laravel Scheduler configuration.
