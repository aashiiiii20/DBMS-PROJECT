# DBMS Project — Hotel Management System (MySQL + Python)

This project is a **menu-driven Hotel Management System** written in **Python** that stores and retrieves records from a **MySQL** database.

The main program is `Aashi.py`. It:
- registers customer details
- stores booking check-in/check-out dates
- calculates and stores bills for room rent, restaurant, gaming, and fashion store
- generates a final total bill and can fetch old bills by customer ID

## Tech stack
- **Python** (CLI application)
- **MySQL** (database named `HMS`)
- **mysql-connector-python** (Python → MySQL driver)

## Files
- `Aashi.py`: the application (CLI)
- `mysqlfb.sql`: MySQL schema for the `HMS` database (tables used by the app)

## Database tables (high level)
The app uses these tables:
- `C_DETAILS`: customer master details (keyed by `CID`)
- `BOOKING_RECORD`: check-in / check-out dates
- `ROOM_RENT`: stored room rent calculations
- `RESTAURENT`: stored restaurant bills
- `GAMING`: stored gaming bills
- `FASHION`: stored fashion store bills
- `TOTAL`: final bill totals (and “old bill” lookups)

## Setup (Windows)

### 1) Install requirements
- Install **MySQL Server 8.x**
- Install **Python 3.10+**

Install the Python dependency:

```bash
pip install mysql-connector-python
```

If you already have a virtual environment in this folder (`.venv`), you can activate it first:

```powershell
.\.venv\Scripts\Activate.ps1
pip install mysql-connector-python
```

### 2) Create the database schema
Option A (recommended): import the provided SQL file:

```bash
mysql -u root -p < mysqlfb.sql
```

Option B: let the program create tables automatically.
`Aashi.py` will create the `HMS` database and tables if they do not exist, but using `mysqlfb.sql` gives a cleaner schema (keys + constraints).

### 3) Run the project

```bash
python Aashi.py
```

When prompted:
- enter your **MySQL username** (example: `root`)
- enter your **MySQL password**

The app connects to:
- host: `localhost`
- database: `HMS`

## How to use (menu)
After starting, choose options 1–10:
- **1**: Enter Customer Details
- **2**: Booking Record
- **3**: Calculate Room Rent
- **4**: Calculate Restaurant Bill
- **5**: Calculate Gaming Bill
- **6**: Calculate Fashion Store Bill
- **7**: Display Customer Details (search by `CID`)
- **8**: Generate Total Bill Amount
- **9**: Generate Old Bill (search in `TOTAL` by `CID`)
- **10**: Exit

## Notes / assumptions
- MySQL must be running locally on `localhost`.
- The script stores some numeric fields as text in a few tables because the current program inserts them as strings; `TOTAL` and `ROOM_RENT` store key amounts as integers.

