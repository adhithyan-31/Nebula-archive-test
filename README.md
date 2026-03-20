# Nebula Archive

A fascinating concept web application built with Python and Flask. Welcome to **Nebula Archive**, an interstellar thought organizer designed to log your cosmic observations and coordinates across the galaxy. 

*(Note: Under the hood, this project intentionally includes minor security vulnerabilities and validation flaws to serve as a playground for manual testing.)*

## Features
- **Data Registration**: Create an explorer account.
- **Access Portal**: Authenticate to your dashboard.
- **Cosmic Logs**: Add, view, and delete your observations.

## Known Anomalies (Intentional Flaws for Testing):
- Weak password validation (only checks if a password is provided).
- No email format validation (accepts any string).
- No unique checks during registration (allows duplicate emails and usernames).
- Unusually long session expiration (1 year).

## Prerequisites
- Python 3.8+

## Setup & Running Locally

1. **Clone or Download the Repository**

2. **Create a Virtual Environment**
   ```bash
   python -m venv venv
   ```

3. **Activate the Virtual Environment**
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Run the Application**
   ```bash
   python app.py
   ```
   *The SQLite database (`app.db`) will be automatically created on the first run.*

6. **Access the App**
   Open your browser and navigate to `http://127.0.0.1:5000`
