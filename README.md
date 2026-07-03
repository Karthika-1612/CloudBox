 #  CloudBox - Cloud File Storage System

##  Project Overview

CloudBox is a web-based cloud file storage application developed using Python Flask. It allows users to securely register, log in, upload files, view uploaded files, download files, and delete files. User information and file details are stored in an SQLite database.

---

##  Features

- User Registration
- User Login
- Secure Password Hashing
- Session Management
- Upload Files
- View Uploaded Files
- Download Files
- Delete Files
- SQLite Database Integration
- Responsive User Interface

---

##  Technologies Used

### Programming Language
- Python 3

### Backend Framework
- Flask

### Frontend
- HTML5
- CSS3

### Database
- SQLite

### Python Libraries
- Flask
- Werkzeug
- sqlite3
- os

### Development Tools
- Visual Studio Code
- Git
- GitHub

---

##  Project Structure

```
CloudBox/
│
├── app.py
├── database.db
├── requirements.txt
├── README.md
├── .gitignore
│
├── static/
│   └── style.css
│
├── templates/
│   ├── home.html
│   ├── register.html
│   ├── login.html
│   ├── dashboard.html
│   └── upload.html
│
└── uploads/
```

---

##  Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Karthika-1612/CloudBox.git
```

### 2. Navigate to the Project Folder

```bash
cd CloudBox
```

### 3. Install Required Packages

```bash
pip install flask werkzeug
```

or

```bash
pip install -r requirements.txt
```

---

## How to Run the Project

### Step 1

Open the project folder in Visual Studio Code.

### Step 2

Open the terminal.

### Step 3

Run the application.

```bash
py app.py
```

or

```bash
python app.py
```

### Step 4

Open your web browser and visit:

```
http://127.0.0.1:5000
```

---

##  Database

The project uses **SQLite** as the database.

### Users Table

- id
- fullname
- email
- password

### Files Table

- id
- filename
- filepath
- uploaded_by
- upload_date

---

##  Application Workflow

1. Register a new account.
2. Log in with your credentials.
3. Upload files.
4. View uploaded files on the dashboard.
5. Download files.
6. Delete files.
7. Logout.

---

##  Future Enhancements

- File Search
- Folder Management
- File Sharing
- Cloud Deployment
- Email Verification
- Password Reset
- Profile Management
- Storage Usage Dashboard

---

##  Developed By

**Karthika R**

BCA Graduate | Python & Web Development Enthusiast

GitHub: https://github.com/Karthika-1612