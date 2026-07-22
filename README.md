Personal Expenses Tracker:

A  A Full Stack Web Application developed by using Python, Flask, MySQL, HTML, CSS, and Javscript. 
This application allows users to securely register, log in, and manage their personal expenses. 
Each user's expense data is completely authenticated by providing the security.

1.Features:

* User Registration
* Secure Password Hashing using Flask-Bcrypt
* User Login
* Dashboard management
* Logout

2.Technologies Used:

Front end:
* HTML5
* CSS3
* JavaScript

Backend:
* Python
* Flask
* Flask-Bcrypt
* Flask-CORS

Database:
* MySQL

3.Project Structure:
├── app.py
│
└── static/
    ├── login.html
    ├── register.html
    ├── dashboard.html
    ├── expenses.html
    ├── style.css
    └── script.js

4.Required Python Packages

pip install flask
pip install flask-bcrypt
pip install flask-cors
pip install mysql-connector-python

Or install everything together:

pip install flask flask-bcrypt flask-cors mysql-connector-python

5.MySQL Database Setup

Create Database:

CREATE DATABASE expense_tracker;
USE expense_tracker;

Create Users Table:

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

Create Expenses Table:

CREATE TABLE expenses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    title VARCHAR(100) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    category VARCHAR(50) NOT NULL,
    date DATE NOT NULL,
    note VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id)
        REFERENCES users(id)
        ON DELETE CASCADE
);

6. Database Connection (app.py)

db = mysql.connector.connect(
    host="localhost",
    user="root",
    password="YOUR_PASSWORD",
    database="expense_tracker"
)

7.Run the Project

Start the Flask server:
python app.py

Open your browser:
http://127.0.0.1:5000


