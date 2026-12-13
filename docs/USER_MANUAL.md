# Equiply — System User Manual

**USTP Campus Equipment Borrowing & Peer-to-Peer Lending Portal**  
**Institution:** University of Science and Technology of Southern Philippines (USTP)  
**Version:** 1.0  
**Last Updated:** December 13, 2026  

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [User Roles & Access Matrix](#2-user-roles--access-matrix)
3. [Getting Started & Account Access](#3-getting-started--account-access)
4. [Guest Visitor Guide](#4-guest-visitor-guide)
5. [Student Borrower Guide](#5-student-borrower-guide)
6. [Peer Lender Guide (Student-Owned Equipment)](#6-peer-lender-guide-student-owned-equipment)
7. [Custodian Staff Guide](#7-custodian-staff-guide)
8. [Administrator Guide](#8-administrator-guide)
9. [Institutional Policies, Fees & Automated Rules](#9-institutional-policies-fees--automated-rules)
10. [Troubleshooting & Frequently Asked Questions](#10-troubleshooting--frequently-asked-questions)

---

## 1. System Overview

**Equiply** is the official campus equipment borrowing and peer-to-peer (P2P) lending portal designed for USTP students, facility custodians, and administrators. It provides:

- **Real-time equipment discovery** across Laboratory Attire, Computation, Electronics, and General categories with live WebSocket updates.
- **Atomic reservation locking** that prevents two students from booking the same physical item simultaneously.
- **Flat-rate borrowing in Philippine Peso (₱)** with transparent checkout receipts, a **24-hour maximum borrow cap**, and **30-minute pickup expiration** for unclaimed reservations.
- **Authorized collateral policies** replacing physical ID retention with **Academic Clearance Hold (Digital Guarantee)** or a **Refundable Cash Deposit**.
- **Peer-to-Peer (P2P) Lending** allowing verified student Peer Lenders to list idle academic gear under Custodian desk custody and track rental earnings.
- **Strict Segregation of Duties (SoD)** separating Student Borrowing, Custodian Operations, and Administrative Account Governance.

---

## 2. User Roles & Access Matrix

| Role | Gear Catalog & Specs | Reserve & Borrow | My Listings (P2P) | Custodian Desk & Loan History | Account Management |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Guest Visitor** | Yes | No | No | No | No |
| **Student Borrower** | Yes | Yes | No | No | No |
| **Peer Lender (Student)** | Yes | Yes *(except own items)* | Yes | No | No |
| **Custodian Staff** | Yes *(view only)* | No *(locked)* | No | Yes | No *(student enrollment at desk only)* |
| **Administrator** | Yes *(view only)* | No *(locked)* | No | No *(isolated)* | Yes |

---

## 3. Getting Started & Account Access

### 3.1 How Accounts Are Issued
Public self-registration is disabled to protect campus inventory. All student accounts are **issued in person at the Campus Facility Desk** upon presenting a valid USTP School ID. Once enrolled by a Custodian or Administrator, the student receives a welcome email containing their temporary credentials.

### 3.2 Signing In
1. Navigate to the Equiply portal URL in any desktop or mobile browser.
2. Enter your **10-digit USTP ID** (format: `YYYY######`, e.g., `2024300616`) **or** your registered **Email Address**.
3. Enter your **Password** (minimum 8 characters) and click **Sign In**.
4. Alternatively, click **Continue as Guest (Browse Catalog Only)** to inspect live availability without signing in.

![Equiply Split-Screen Login Portal](images/manual/01-login-portal.png)
*Figure 1: Equiply Split-Screen Authentication Portal displaying the 3-step campus borrowing guide, sign-in form, and Guest Mode option.*

### 3.3 Mandatory First-Login Password Change
If your account was newly enrolled at the Facility Desk, Equiply automatically prompts you to set a new personal password on your first sign-in. Your new password must be at least **8 characters** and different from the temporary password.

### 3.4 Forgot Password (OTP Reset)
1. Click **Forgot password?** on the Login Portal.
2. Enter your 10-digit USTP ID or registered email address to request a **6-digit One-Time Password (OTP)**.
3. Check your email inbox (the OTP expires after **15 minutes**).
4. Enter the 6-digit OTP and your new password to complete the reset. All previous active sessions are automatically signed out for security.

### 3.5 Profile & Appearance (Light / Dark Mode)
- Authenticated users can click their profile summary in the bottom-left sidebar to update their **Profile** details or change their password.
- Toggle **Light Mode / Dark Mode** from the sidebar footer; your preference is saved automatically in your browser.

---

## 4. Guest Visitor Guide

Guests can inspect real-time campus inventory before visiting the Facility Desk or signing in:

1. From the Login Portal, click **Continue as Guest (Browse Catalog Only)**.
2. Use the **search bar** to search by equipment name, item code (e.g., `EQ-CMP-001`), category, or tags.
3. Filter equipment using **Category pills** (*All*, *Laboratory Attire*, *Computation*, *Electronics*), **Availability** (*Available*, *Reserved*, *Rented*, *Maintenance*), and **Ownership** (*Facility* vs. *Peer-Owned*).

![Guest Gear Catalog](images/manual/02-guest-catalog.png)
*Figure 2: Real-Time Gear Catalog with category filters, availability status badges, and flat-rate pricing in Philippine Peso (₱).*

4. Click **Specs** on any equipment card to view full technical specifications, flat borrowing fee, and collateral requirements.

![Technical Specifications Modal](images/manual/03-specs-modal.png)
*Figure 3: Technical Specifications Modal showing item code, ownership type, flat fee, and detailed hardware/attire attributes.*

5. Clicking **Reserve** or **Sign In** redirects you to the Login Portal to authenticate with your student account.

---

## 5. Student Borrower Guide

### 5.1 Reserving Equipment
1. Sign in with your student account and browse the **Gear Catalog**.
2. Locate an item with a green **Available** badge and click **Reserve**.
3. In the **Reservation Modal**:
   - Review the **Flat Borrowing Fee (₱)** and item details.
   - Select your **Expected Return Time** (must be within the **24-hour maximum borrow cap**; defaults to 24 hours if unchanged).
   - Choose an **Authorized Collateral Mode**:
     - **Academic Clearance Hold (Digital Guarantee):** Tied digitally to your 10-digit USTP Student ID. No physical ID is surrendered.
     - **Refundable Cash Deposit:** Refundable physical cash bond held in facility desk custody until safe return.
4. Click **Confirm Equipment Reservation**.

![Student Reservation Modal](images/manual/04-student-reservation-modal.png)
*Figure 4: Equipment Reservation Modal displaying the flat fee summary, return schedule, and authorized collateral options.*

### 5.2 Pickup Pass & 30-Minute Pickup Window
- Immediately after reserving, Equiply assigns a unique **Rental Code** (e.g., `RNT-2026-X89J`) and sends a confirmation email.
- You have **30 minutes** to proceed to the Campus Facility Desk and present your **Pickup Pass** (accessible inside **My Borrowings**) to the Custodian.
- If unclaimed after 30 minutes, the reservation **automatically expires** and the item is released back to the catalog.

### 5.3 Managing Active Loans (My Borrowings)
1. Click **My Borrowings** in the left sidebar.
2. View all **Pending** reservations (with live pickup countdown), **Active** loans (with due time), and **Past** concluded rentals.
3. For **Pending** reservations not yet picked up, you may click **Cancel Reservation** to immediately release the item back to the catalog.
4. Once checked out by a Custodian, return the equipment to the Facility Desk before your due time to avoid overdue fees.

![Student My Borrowings View](images/manual/05-student-my-borrowings.png)
*Figure 5: Student "My Borrowings" dashboard showing active reservations, loan statuses, and rental history.*

---

## 6. Peer Lender Guide (Student-Owned Equipment)

Students granted **Verified Peer Lender** privileges by a Custodian or Administrator see an additional **My Listings** tab in their sidebar.

### 6.1 Registering Personal Gear for Lending
1. Navigate to **My Listings** in the left sidebar.
2. Review your summary metrics: **Total Listed Gear**, **Active Loans**, **Unclaimed Earnings**, and **Settled Payouts**.
3. Click **+ List Equipment with Facility** and fill in the equipment name, category, flat borrowing fee (₱), tags, and technical specs.
4. Newly submitted gear enters **`Pending Intake`** status. Bring the physical equipment to the **Campus Facility Desk** so a Custodian can inspect it and activate it in the public catalog.

![Peer Lender My Listings Portal](images/manual/06-peer-lender-my-listings.png)
*Figure 6: Peer Lender "My Listings" portal with summary KPIs, facility intake instructions, and personal gear inventory.*

### 6.2 Peer Lender Rules & Safeguards
- **Self-Borrowing Lockout:** Peer Lenders cannot reserve or borrow their own listings. On the Gear Catalog, your own items display a **`Your Equipment Listing`** badge instead of a Reserve button.
- **Rate Lock:** Once a listing is registered, its flat rental rate cannot be edited mid-lifecycle to ensure pricing fairness for borrowers.
- **Recalling Gear:** You may withdraw (`Recall`) an item only when it is **Available** or **Pending Intake**. Recall is locked while the item is **Reserved** or **Rented**.
- **Earnings & Payouts:** Completed P2P loans accrue under **Unclaimed Earnings** until you claim your payout at the Facility Desk, where a Custodian marks the payout as **Settled**.

---

## 7. Custodian Staff Guide

Custodians operate the physical Facility Desk and have exclusive access to **Custodian Desk** and **Loan History**. By policy, Custodians cannot borrow equipment or access Administrative Account Management.

### 7.1 Custodian Desk Operations
Navigate to **Custodian Desk** in the left sidebar. The workspace is organized into operational queues:

![Custodian Desk Workspace](images/manual/07-custodian-desk.png)
*Figure 7: Custodian Desk displaying live pending reservations, active loans, quick actions, and operational queue tabs.*

1. **Pending Pickups (Checkout Dispatch):**
   - Verify the student's **Rental Code / Pickup Pass** and selected collateral (Academic Clearance Hold or Refundable Cash Deposit).
   - Inspect the equipment, record any **Condition Out** note, and click **Dispatch / Checkout**.
   - The item transitions to **Rented**, the loan becomes **Active**, and an automated checkout email is sent to the borrower (and Peer Lender, if P2P).
2. **Active Loans (Return Check-In & Inspection):**
   - Click **Process Check-In Return** when the borrower returns the item.
   - Record the **Condition In** inspection notes.
   - If the item is returned late, Equiply automatically calculates the **Overdue Fee (₱15.00 per overdue hour, rounded up)**.
   - If the item is damaged, enter a **Damage Fee (₱)**, set **Collateral Status** (`Released`, `Withheld — Damage`, or `Clearance Hold Flagged`), and optionally check **Flag for Maintenance**.
   - Click **Complete Check-In** to finalize the receipt and send the return confirmation email.
3. **P2P Intake Queue:**
   - Review student-submitted P2P items awaiting physical drop-off (`Pending Intake`).
   - After inspecting the physical item at the desk, click **Verify & Activate Intake** to publish it as **Available** in the catalog.
4. **Maintenance & Repair Queue:**
   - Open the **Maintenance & Repair** tab to view items flagged as **Maintenance** along with their reported damage notes.
   - Once repaired or cleared, click **Resolve Maintenance**, enter repair/resolution notes, and restore the item to **Available**.
5. **Peer Lender Payout Settlement:**
   - For completed P2P rentals with unclaimed earnings, click **Settle Payout** once cash is disbursed to the student lender to move the ledger entry to **Settled**.
6. **In-Person Student Enrollment & Direct Inventory:**
   - Click **Enroll Student** to provision a verified `student` account in person (optionally granting Peer Lender privileges).
   - Click **Add Facility Gear** to register new university-owned equipment directly into the catalog.

### 7.2 Loan History & Audit Archive
Click **Loan History** in the left sidebar to inspect all concluded rentals (`Returned`, `Cancelled`, `Expired`). Filter by status or search by rental code, borrower name, or item name to review side-by-side **Condition Out vs. Condition In** logs, timestamps, and final fee totals.

![Custodian Loan History Archive](images/manual/08-custodian-loan-history.png)
*Figure 8: Custodian Loan History archive displaying KPI totals, search/status filters, and condition audit records.*

---

## 8. Administrator Guide

Administrators oversee campus account governance through **Account Management**. To maintain strict segregation of duties, Administrators do not have access to Custodian Desk dispatch or Student borrowing.

![Administrator Account Management](images/manual/09-admin-account-management.png)
*Figure 9: Administrator Account Management dashboard with account summary metrics, search/role filters, P2P toggles, and status controls.*

### 8.1 Enrolling Campus Accounts
1. Click **Account Management** in the left sidebar.
2. Click **+ Enroll Campus Account**.
3. Enter the user's **10-digit USTP ID**, full name, email, contact number, and temporary password (minimum 8 characters).
4. Select the account role: **Student**, **Custodian**, or **Admin**.
   - Peer Lender privileges can only be enabled when enrolling a **Student**.
5. Submit to provision the account and dispatch the welcome email.

### 8.2 Governance Controls & Anti-Lockout Safeguards
- **Search & Filter:** Filter users by name, 10-digit ID, email, role, status, or Peer Lender flag.
- **Suspend / Reactivate:** Toggle account status between `Active` and `Suspended`. Suspended users are immediately blocked from signing in or resetting passwords.
- **Peer Lender Toggle:** Grant or revoke `is_peer_lender` for `student` accounts with one click. Staff accounts (`custodian` / `admin`) are permanently locked out of P2P lending (`—`).
- **Role Immutability & Staff Transitions:**
  - `student` accounts render a static **`STUDENT`** badge and **cannot be promoted** to staff roles.
  - Staff accounts can transition only between **`CUSTODIAN` ↔ `ADMIN`**.
- **Anti-Lockout Traps:** Administrators are strictly prevented from suspending or demoting their own active account.

---

## 9. Institutional Policies, Fees & Automated Rules

| Policy | Rule / Specification |
| :--- | :--- |
| **Currency & Pricing Model** | Philippine Peso (**₱**), flat borrowing fee per checkout session. |
| **Maximum Borrow Duration** | **24 hours** maximum per flat-rate reservation. |
| **Pickup Expiration Window** | **30 minutes** from reservation confirmation; unclaimed reservations auto-expire and release gear. |
| **Overdue Penalty Rate** | **₱15.00 per hour** (rounded up to the next whole hour past `due_time`). |
| **Authorized Collateral** | **Academic Clearance Hold (Digital Guarantee)** or **Refundable Cash Deposit** only. Physical ID pawning is prohibited. |
| **Automated Email Alerts** | Welcome email on enrollment, reservation confirmation, checkout dispatch, 30-minute due-soon reminder, overdue alert, return receipt, and P2P lender lifecycle alerts. |
| **Real-Time Synchronization** | Live catalog availability, Custodian queue updates, and user notifications broadcast via WebSockets (Laravel Reverb). |

---

## 10. Troubleshooting & Frequently Asked Questions

- **"The login field must be 10 digits or a valid email address."**  
  Ensure your USTP ID contains exactly 10 numeric digits with no spaces or hyphens (e.g., `2024300616`), or use your full registered email address.
- **"Password must be at least 8 characters long."**  
  All Equiply passwords enforce a minimum length of 8 characters.
- **"Item is currently 'reserved' and cannot be reserved." (HTTP 409)**  
  Another student reserved that exact item moments earlier. Equiply's atomic lock prevents double-booking; select another available item or check back if the 30-minute pickup window expires.
- **"Account suspended. Please visit the Campus Facility Desk."**  
  Your account has been suspended by an Administrator (for example, due to an unresolved overdue or damaged item). Visit the Facility Desk to settle clearance and reactivate your account.
- **I did not receive my Welcome or OTP Reset email.**  
  Check your Spam/Junk folder, confirm the email address registered on your account at the Facility Desk, or wait 1 minute before requesting a new OTP.
- **Why can't I see the Reserve button when logged in as Custodian or Admin?**  
  By institutional Segregation of Duties policy, staff accounts are restricted to operations or governance and cannot borrow equipment.
