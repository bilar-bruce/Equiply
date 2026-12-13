# Equiply Data Schema & Collection Specifications

Equiply uses **MongoDB Atlas** (`equiply_db`) via `mongodb/laravel-mongodb` with Replica Set multi-document ACID transactions. Unique and query-performance indexes are provisioned via `php artisan mongo:init-indexes`.

---

## 1. `users` Collection

Stores all campus accounts (Students, Peer Lenders, Custodians, and Administrators). Public self-registration is disabled; accounts are provisioned in person at the Campus Facility Desk.

| Field | Type | Notes |
| :--- | :--- | :--- |
| `_id` | `ObjectId` | Primary key |
| `id_number` | `String` | **Unique index.** Standardized 10-digit USTP ID (`YYYY######`, e.g., `"2024300616"`) |
| `name` | `String` | Full name |
| `email` | `String` | **Unique index.** Campus or verified email address |
| `password` | `String` | Bcrypt-hashed password (minimum 8 characters; hidden from JSON responses) |
| `role` | `String` (enum) | `student`, `custodian`, `admin` |
| `is_peer_lender` | `Boolean` | Default `false`. Only `student` accounts may be granted peer lending privileges |
| `contact_number` | `String \| Null` | Mobile contact number (e.g., `"+639171234567"`) |
| `status` | `String` (enum) | `active`, `suspended`, `pending_verification` (default: `active`) |
| `must_change_password` | `Boolean` | Default `false`; set to `true` on desk enrollment so new users change their temporary password on first login |
| `email_verified_at` | `DateTime \| Null` | Timestamp when account completed first-login verification |
| `verification_code` | `String \| Null` | Hashed temporary verification code (hidden; cleared after verification) |
| `password_reset_otp` | `String \| Null` | Hashed 6-digit OTP for forgot-password flow (hidden; cleared after use) |
| `password_reset_expires_at` | `DateTime \| Null` | Expiration timestamp for `password_reset_otp` (15 minutes) |
| `created_at` | `DateTime` | Record creation timestamp |
| `updated_at` | `DateTime` | Last update timestamp |

---

## 2. `items` Collection

Stores both official facility inventory and student-owned peer-to-peer (P2P) equipment.

| Field | Type | Notes |
| :--- | :--- | :--- |
| `_id` | `ObjectId` | Primary key |
| `item_code` | `String` | **Unique index.** Asset barcode/serial (e.g., `"EQ-LAB-001"`, `"EQ-P2P-001"`) |
| `name` | `String` | Equipment display name |
| `category` | `String` | **Indexed.** e.g., `"Laboratory Attire"`, `"Computation"`, `"Electronics"`, `"General"` |
| `owner_type` | `String` (enum) | `facility`, `student` (default: `facility`) |
| `owner_user_id` | `ObjectId \| Null` | Reference to `users._id` when `owner_type === 'student'`, otherwise `null` |
| `rental_rate_flat` | `Double` | Flat borrowing fee per checkout session in Philippine Peso (₱). Default `30.0` |
| `rental_rate_hr` | `Double` | Backward-compatible mirror of `rental_rate_flat` |
| `deposit_required` | `Boolean` | Whether a refundable cash deposit is flagged as required (default: `false`) |
| `availability_stat` | `String` (enum) | **Indexed.** `available`, `reserved`, `rented`, `maintenance`, `pending_intake`, `recalled`, `lost` |
| `tags` | `Array<String>` | Searchable keywords (e.g., `["chemistry", "safety", "size-m"]`) |
| `specs` | `Object` | Polymorphic technical specifications and maintenance logs (see below) |
| `created_at` | `DateTime` | Record creation timestamp |
| `updated_at` | `DateTime` | Last update timestamp |

### Embedded `specs` Examples
- **Laboratory Attire:** `{ "size": "M", "gender": "Unisex", "material": "100% Cotton Drill", "closure": "Snap Buttons" }`
- **Computation / Electronics:** `{ "model": "fx-991CW", "power": "Solar/Battery", "approved_exams": true }`
- **Maintenance Audit Keys (added when flagged/resolved):**
  - `last_damage_note`: `String` — Condition note recorded during damaged check-in
  - `last_damage_at`: `ISO-8601 String` — Timestamp when flagged for maintenance
  - `last_maintenance_resolution`: `String` — Repair/clearance note recorded by Custodian upon resolving maintenance
  - `last_maintenance_resolved_at`: `ISO-8601 String` — Timestamp when restored to `available`

---

## 3. `rentals` Collection

Stores the full lifecycle of every equipment reservation, active loan, return inspection, overdue/damage penalty, and peer lender payout status.

| Field | Type | Notes |
| :--- | :--- | :--- |
| `_id` | `ObjectId` | Primary key |
| `rental_code` | `String` | **Unique index.** Human-readable pass code (e.g., `"RNT-2026-X89J"`) |
| `item_id` | `ObjectId` | **Indexed.** Reference to `items._id` |
| `borrower_id` | `ObjectId` | **Indexed.** Reference to `users._id` (must have `role === 'student'`) |
| `custodian_id` | `ObjectId \| Null` | Reference to `users._id` of the Custodian who dispatched checkout |
| `status` | `String` (enum) | **Indexed.** `pending`, `active`, `returned`, `overdue`, `cancelled`, `expired`, `disputed` |
| `schedule` | `Object` | Embedded schedule & expiry metadata (see below) |
| `item_snapshot` | `Object` | Immutable snapshot of item context at reservation time |
| `condition_logs` | `Object` | Checkout and check-in physical inspection notes |
| `financials` | `Object` | Flat fee, overdue/damage penalties, collateral state, and P2P payout ledger |
| `reminder_sent_at` | `DateTime \| Null` | Idempotency marker for the 30-minute due-soon email reminder |
| `overdue_alert_sent_at` | `DateTime \| Null` | Idempotency marker for the overdue email alert |
| `created_at` | `DateTime` | Record creation timestamp |
| `updated_at` | `DateTime` | Last update timestamp |

### Embedded Sub-Documents in `rentals`

- **`schedule`:**
  - `requested_at`: `ISO-8601 String` — When the student placed the reservation
  - `expires_at`: `ISO-8601 String` — 30-minute pickup deadline for unclaimed `pending` reservations
  - `due_time`: `ISO-8601 String` — Expected return deadline (capped at `Rental::MAX_BORROW_HOURS = 24` hours)
  - `checked_out_at`: `ISO-8601 String \| Null` — Timestamp when Custodian dispatched the item
  - `returned_time`: `ISO-8601 String \| Null` — Timestamp when Custodian completed return check-in
  - `expired_at`: `ISO-8601 String \| Null` — Timestamp if auto-expired after the 30-minute window
  - `is_overdue`: `Boolean` — Computed on check-in (`returned_time > due_time`)
  - `overdue_hours`: `Integer` — Rounded-up whole overdue hours (`ceil(overdueSeconds / 3600)`)
- **`item_snapshot`:**
  - `name`: `String` — Equipment name at time of booking
  - `owner_type`: `String` (`facility` or `student`)
  - `owner_id`: `ObjectId \| Null` — Peer Lender's `users._id` (if P2P)
- **`condition_logs`:**
  - `condition_out`: `String` — Physical condition recorded at checkout release
  - `condition_in`: `String \| Null` — Physical condition recorded at return inspection
- **`financials`:**
  - `total_fee`: `Double` — Base flat borrowing fee in ₱
  - `collateral_held`: `String` — Authorized guarantee (e.g., `"Academic Clearance Hold: 2024300616"` or `"Refundable Cash Deposit: ₱200.00"`)
  - `collateral_status`: `String` (enum) — `released`, `withheld_damage`, `clearance_hold_flagged` (set on check-in)
  - `overdue_hours`: `Integer` — Overdue hours charged on check-in
  - `overdue_rate_per_hour`: `Double` — `15.00` (`Rental::OVERDUE_RATE_PER_HOUR`)
  - `overdue_fee`: `Double` — `overdue_hours * 15.00`
  - `is_overdue`: `Boolean`
  - `damage_fee`: `Double` — Custodian-assessed damage fee in ₱ (default `0.00`)
  - `final_total`: `Double` — `total_fee + overdue_fee + damage_fee`
  - `payout_status`: `String` (enum, P2P items only) — `unclaimed`, `settled`
  - `payout_settled_at`: `ISO-8601 String \| Null` — Timestamp when Custodian marked the peer lender's earnings as paid

---

## 4. `personal_access_tokens` Collection

Managed by Laravel Sanctum (`App\Models\PersonalAccessToken` extending `MongoDB\Laravel\Eloquent\Model`) for Bearer token authentication. Tokens are automatically revoked on logout, account suspension, or password reset.
