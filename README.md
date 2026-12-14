# ICC Bank ATM

A desktop ATM and internet-banking simulator written in Python. It has a dark-themed Tkinter interface on top of a small, tested SQLite core: open an account, sign in with a four-digit PIN, deposit, withdraw, transfer money to another account holder, check your balance and read a mini statement.

The app is a learning project, not a real banking system. All data stays on your own machine.

**Version:** 2.1.1

## Features

- **Account registration** with field-by-field checks: name, gender, age (minimum 10), date of birth (`DD/MM/YYYY`), 10-digit mobile, 12-digit Aadhar, unique username, and an 8-digit account number that can be typed or generated for you.
- **Automatic PIN issue.** A four-digit PIN is generated at registration, shown on screen once, and stored only as a salted `pbkdf2_sha256` hash (120,000 iterations).
- **Deposits, withdrawals and transfers** with validation: no zero or negative amounts, no overdrafts, no transfers to yourself or to an unknown user, and a guard against amounts too large for SQLite's integer range.
- **Live balance and mini statement.** The dashboard shows your balance; the statement lists your last ten ledger entries with a running balance, formatted the Indian way (`Rs.1,23,456`).
- **Change PIN** behind your current PIN, plus a logout that returns to the sign-in screen.
- **Login recovery file.** Every PIN the app creates or changes is also written to a plain-text file, so a forgotten login can be looked up. The forgot-PIN page shows the file's path and can open it.
- **Version 1 data migration.** If an older database with the `transaction_data` table is found, its plain-text ledger is parsed into the new ledger once, after taking a backup copy of the database.
- **No pop-up dialogs.** Every success and error message appears as an inline coloured strip on the page you are on.
- **87 automated tests** (45 for the core, 42 for the interface) that run without a display.

## Screens

| Screen          | What it does                                                                     |
| --------------- | -------------------------------------------------------------------------------- |
| Sign in         | Username and PIN, with a "Forgot your PIN?" link                                 |
| Forgot PIN      | Shows the recovery file path, opens it, and warns you to keep it private         |
| Registration    | Creates an account and reveals the generated PIN                                 |
| Dashboard       | Greeting, live balance, action tiles, recent activity, logout                    |
| Cash Deposit    | Amount field with quick-amount chips (`Rs.500`, `Rs.1000`, `Rs.2000`, `Rs.5000`) |
| Withdrawal      | Same form, refused if it would overdraw the account                              |
| Transfer        | Pay another account holder by username                                           |
| Balance Enquiry | Current balance                                                                  |
| Mini Statement  | Last ten ledger entries in a table                                               |
| Change PIN      | Current PIN, new PIN, confirmation                                               |

## Requirements

- Python 3.8 or newer
- Tkinter (bundled with the official Python installers on Windows and macOS; on Debian/Ubuntu install it with `sudo apt install python3-tk`)

There are no third-party packages. Everything the app uses comes from the Python standard library.

## Getting started

Clone the repository and run the app from the project folder:

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
python ATMmain.py
```

On Windows you can also double-click **`run.cmd`**, which runs `ATMmain.py` with the same Python on your PATH and keeps the window open if the app fails.

On first run the database and its tables are created automatically. Register an account, note the PIN shown on screen, and sign in.

## How to use it

1. On the sign-in screen choose **Create an account**.
2. Fill in the form. Leave the account number blank to have one generated, or type your own eight-digit number.
3. The PIN is shown once. Write it down; it is stored only as a hash and cannot be read back from the database. A copy also goes to the recovery file.
4. Sign in and use the dashboard tiles to deposit, withdraw, transfer, check your balance, view the statement or change your PIN.

## Project structure

```
ATMmain.py            Tkinter interface: screens, styling, form handling
atm_core.py           All rules and data access: validation, hashing, ledger, migration
test_atm_core.py      Unit tests for the core (45)
test_atm_gui.py       Tests for the screens, using a stub tkinter when headless (42)
ATMdatabase.db        SQLite database, created or opened on startup
run.cmd               Windows launcher
ATM_recovery_login_data.txt   Created on first registration; keep private
```

`ATMmain.py` imports everything it needs from `atm_core.py`; it holds no business rules of its own. That split is what lets the whole test suite run without opening a window.

## Data and storage

The database is a single SQLite file with four tables:

| Table               | Purpose                                                                              |
| ------------------- | ------------------------------------------------------------------------------------ |
| `schema_meta`       | Schema version and one-off migration flags                                           |
| `Registration_data` | Name, gender, age, date of birth, mobile, Aadhar, username, account number, PIN hash |
| `accounts`          | One balance row per username                                                         |
| `transactions`      | The append-only ledger: timestamp, kind, amount, balance after, counterparty         |

Ledger kinds are `opening`, `deposit`, `withdrawal`, `transfer_in`, `transfer_out` and `legacy`. The balance is written in the same transaction as its ledger entry, and the tests check that the two never drift apart.

### Configuration

Both settings are optional environment variables:

| Variable       | Default                                            | Meaning                         |
| -------------- | -------------------------------------------------- | ------------------------------- |
| `ATM_DB`       | `ATMdatabase.db` next to the code                  | Path of the SQLite database     |
| `ATM_RECOVERY` | `ATM_recovery_login_data.txt` next to the database | Path of the login recovery file |

```bash
ATM_DB=/tmp/atm.db python ATMmain.py
```

## Tests

Run both suites from the project folder:

```bash
python -m unittest test_atm_core -v
python -m unittest test_atm_gui -v
```

Each test builds its own temporary database, so nothing touches your real data. The interface tests detect whether a display is available; when there is none (CI, a headless server) they substitute a small stub `tkinter` module, so the whole suite still runs. Both suites pass on a clean checkout: 45 + 42 tests.

## Upgrading from version 1

Version 1 kept every transaction in one long text string inside a `transaction_data` table and stored PINs in plain text. On startup, if that table is present and has not been imported yet:

1. The database is copied once to `<database>.v1-backup`.
2. Each old entry is parsed into a row of the new `transactions` table, keeping its original wording.
3. Old plain-text PINs keep working and are replaced with a hash the first time they are used successfully.

The import is recorded in `schema_meta` and never runs twice.

## Security notes

This is a teaching project. It is honest about what it does and does not protect:

- PINs are salted and hashed with PBKDF2-HMAC-SHA256; the database never holds the PIN itself.
- The recovery file **does** hold PINs in plain text by design, so a forgotten login can be recovered. Anyone who can read that file can sign in to the account. Keep it out of version control and off shared machines.
- There is no encryption at rest, no network layer, no rate limiting and no lockout after wrong PIN attempts.
- The Aadhar number is stored as entered and is not masked anywhere.

## Limitations

- Single machine, single user at a time; no server or multi-user concurrency handling beyond SQLite's own locking.
- Amounts are whole rupees; there is no paise support.
- The interface is fixed at 1000 × 690 pixels and uses Segoe UI and Consolas, so it looks best on Windows.

## Disclaimer

ICC Bank is fictional. This software moves no real money and must not be used to store real account details. It exists to demonstrate a clean split between interface and core logic, with a test suite covering both.
