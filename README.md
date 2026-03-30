# Hospital Management System (Flask + MySQL)

A simple Hospital Management System web app built with **Flask** and **MySQL/MariaDB**. The project focuses on:

- **User authentication** (Doctor / Patient)
- **Doctor directory management**
- **Patient appointment booking management** (create / view / update / delete)
- **Database triggers** that automatically write an audit trail of patient booking changes

---

## Tech stack

- **Backend**: Python + Flask
- **ORM**: Flask-SQLAlchemy / SQLAlchemy
- **Auth**: Flask-Login
- **Database**: MySQL (MariaDB-compatible)
- **UI**: Jinja2 templates + Bootstrap 4

Entry point: `PROJECT/main.py`

Database dump (schema + triggers + sample data): `hms.sql`

---

## Features

### Authentication and roles

- **Signup**: create an account with a selected `usertype` (`Doctor` or `Patient`).
- **Login/Logout**: session-based login using Flask-Login.
- **Role-based navigation**:
  - **Doctor** sees links for doctor management, all bookings, and trigger/audit logs.
  - **Patient** sees links for booking a slot and viewing their own bookings.

### Doctor management

- Add doctors (name, email, department).
- Doctor departments are used to populate the patient booking department dropdown.

### Patient booking management

- Book a slot (patient details + slot + date/time + department + phone).
- View bookings:
  - Doctor: can see **all** patient bookings.
  - Patient: can see **only their own** bookings (filtered by logged-in email).
- Update booking (edit).
- Delete booking.

### Search

- Search on the home navbar checks whether a doctor exists by **department** or **doctor name**.

### Trigger/Audit log (SQL)

Every time a patient booking is inserted, updated, or deleted, MySQL triggers automatically add a row to the `trigr` table recording:

- `pid`, `email`, `name`
- `action` (e.g., `PATIENT INSERTED`, `PATIENT UPDATED`, `PATIENT DELETED`)
- `timestamp` (from `NOW()`)

This is displayed in the “Patients Details” page (`/details`).

---

## Database (SQL) — setup and schema

### 1) Create the database

Create a database named `hms`.

### 2) Import the SQL dump

Import `hms.sql` using any of:

- phpMyAdmin (Import tab)
- MySQL CLI
- MySQL Workbench

After import, you should have these tables:

- **`user`**: application users (Doctor/Patient)
- **`doctors`**: doctor directory (email, name, department)
- **`patients`**: patient appointment bookings
- **`trigr`**: audit log written by triggers on `patients`
- **`test`**: simple connectivity test table used by `/test`

### Tables overview

#### `user`

- `id` (PK, auto-increment)
- `username`
- `usertype` (`Doctor` or `Patient`)
- `email` (unique)
- `password`

#### `doctors`

- `did` (PK, auto-increment)
- `email`
- `doctorname`
- `dept`

#### `patients`

- `pid` (PK, auto-increment)
- `email` (patient email; used to filter bookings for Patients)
- `name`, `gender`, `slot`, `disease`
- `time` (TIME), `date` (DATE)
- `dept` (department)
- `number` (phone)

#### `trigr` (patient booking audit trail)

- `tid` (PK, auto-increment)
- `pid`, `email`, `name`
- `action`
- `timestamp` (DATETIME)

### Patient triggers (important)

`hms.sql` defines **three triggers on the `patients` table**:

- `patientinsertion` — AFTER INSERT
- `PatientUpdate` — AFTER UPDATE
- `PatientDelete` — BEFORE DELETE

Each trigger inserts a row into `trigr` capturing the affected patient booking and the action performed.

---

## Configure DB connection

The app is currently configured in `PROJECT/main.py` as:

- MySQL user: `root`
- Password: empty
- Host: `localhost`
- Database: `hms`

If your local MySQL credentials differ, update:

`app.config['SQLALCHEMY_DATABASE_URI']`

Example format:

`mysql://<username>:<password>@localhost/hms`

---

## Run the project locally (Windows)

### Prerequisites

- Python installed
- MySQL/MariaDB running locally
- The `hms` database imported from `hms.sql`

### Install dependencies

From the project root:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### Start the app

```bash
python PROJECT\main.py
```

Then open the URL printed by Flask (typically `http://127.0.0.1:5000/`).

---

## Routes (endpoints)

- `/` — Home
- `/signup` — Signup
- `/login` — Login
- `/logout` — Logout
- `/doctors` — Add doctors (intended for Doctor users)
- `/patients` — Create a patient booking (requires login)
- `/bookings` — View bookings (requires login; Doctor sees all, Patient sees own)
- `/edit/<pid>` — Edit a booking (requires login)
- `/delete/<pid>` — Delete a booking (requires login)
- `/details` — View trigger/audit log entries (requires login)
- `/search` — Search doctor by department/name (requires login)
- `/test` — Simple DB connectivity check

---

## Notes / limitations

- **Password handling**: the code currently stores and compares passwords as plain text in the login flow (even though hashing helpers are imported). For real deployments, passwords should be hashed (e.g., Werkzeug `generate_password_hash` / `check_password_hash`).
- **Authorization**: some routes are “intended” for Doctors but are not strictly restricted to Doctors in the backend (navigation hides them for Patients, but the URL may still be accessible).

