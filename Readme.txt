Smart Waste Management System
This is a Smart Waste Management System that helps improve waste collection and disposal using IoT and data analysis.

How to Run the Project
1. Install XAMPP
Download and install XAMPP from here. XAMPP includes Apache, MySQL, and PHP.

2. Set Up the Project
Move the project folder (smart_waste_management) to the htdocs folder in your XAMPP directory:

makefile
Copy
Edit
C:\xampp\htdocs\smart_waste_management\
3. Create the Database
Open phpMyAdmin by going to http://localhost/phpmyadmin/.

Create a database named smart_waste_management.

Import the smart_waste_management.sql file into the new database.

4. Configure Database Connection
Open the db.php file and make sure the database connection details are correct:

php
Copy
Edit
$servername = "localhost";
$username = "root";  // Default MySQL username in XAMPP
$password = "";      // Default MySQL password in XAMPP (empty)
$dbname = "smart_waste_management";  // Your database name
5. Start Apache and MySQL
Open XAMPP Control Panel and start Apache and MySQL.

6. Access the Project
Open your browser and go to:

arduino
Copy
Edit
http://localhost/smart_waste_management/index.php
Testing the Features
Register a User: Create a new account.

Submit a Waste Pickup Request: Test the waste request feature.

Check Notifications: See if you receive updates.

Leaderboard: Make sure the leaderboard works.

Technologies Used
Frontend: HTML, CSS, JavaScript

Backend: PHP

Database: MySQL

Server: Apache (via XAMPP)