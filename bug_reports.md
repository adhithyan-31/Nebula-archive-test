# QA Bug Reports for Nebula Archive

Below are the documented intentional bugs found within the Nebula Archive application during manual exploratory testing.

---

## Bug ID: NA-001
**Title**: Application accepts invalid string formats in the Email field during Registration.
**Severity**: High (Data Integrity issue)
**Priority**: High
**Environment**: Windows 11, Chrome Version 118, Local Environment (http://127.0.0.1:5000)

**Description**:
The registration form lacks standard email address validation. It accepts plain text strings without the necessary `@` symbol or domain structure, allowing faulty data into the database.

**Steps to Reproduce**:
1. Navigate to the Explorer Registration page (`/register`).
2. Enter a valid Username (e.g., `testuser`).
3. Enter an invalid email format in the Email field (e.g., `not_an_email_address`).
4. Enter a password (e.g., `1234`).
5. Click the "Join" button.

**Expected Result**:
The application should display an error message stating "Please enter a valid email address" and prevent the user from registering.

**Actual Result**:
The application accepts the input, successfully registers the user, saves the invalid email to the database, and redirects the user to the access portal.

---

## Bug ID: NA-002
**Title**: Registration form allows multiple accounts to be created with the same email and username.
**Severity**: Critical (Security & Logic issue)
**Priority**: High
**Environment**: Windows 11, Chrome Version 118, Local Environment (http://127.0.0.1:5000)

**Description**:
The database and backend logic do not enforce unique constraints on the `username` or `email` fields. A user can create multiple accounts using the exact same credentials, creating database conflicts and security concerns.

**Steps to Reproduce**:
1. Navigate to the Explorer Registration page (`/register`).
2. Register a new user with Username: `voyager1` and Email: `voyager@space.com`.
3. Log out (if automatically logged in) and navigate back to the Registration page.
4. Attempt to register *again* using the exact same Username: `voyager1` and Email: `voyager@space.com`.
5. Click the "Join" button.

**Expected Result**:
The system should check the database, detect that the email/username is already in use, and display an error message like "Email is already registered."

**Actual Result**:
The system blindly inserts a duplicate row into the database and successfully registers the user a second time.
