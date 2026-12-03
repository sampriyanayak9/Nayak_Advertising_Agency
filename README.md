# Nayak Advertise Agency

A web-based advertising agency management project developed to connect clients with advertising agencies. The application provides web pages and PHP-based forms for client and agency registration, login, advertisement-type information, advertisement booking, and contact/feedback handling. MySQL is used to store the application data.

> **Project type:** Academic web application / local PHP-MySQL project  
> **Main application folder:** `adagencyweb/`

## 1. Project Overview

The purpose of this project is to make it easier for clients to explore advertising services and submit advertisement booking requests, while advertising agencies can register, sign in, manage advertisement-type information, and view relevant booking or feedback information through the available pages.

Instead of handling every enquiry manually, the website provides online forms and database-backed pages to collect and display information in one place.

## 2. Main Objectives

- Provide a website to present advertising agency and advertisement information.
- Allow clients to register and sign in.
- Allow advertising agencies to register and sign in.
- Provide pages for advertisement types and related details such as size and cost.
- Allow users to submit advertisement booking details, including a requested date and description.
- Store contact messages and feedback in the database.
- Provide PHP pages to retrieve and display booking, agency, and feedback information.

## 3. Main Modules and Features

### A. Public Website

- Provides the website's main entry page and information pages.
- Displays advertising-related content and available navigation options.
- Uses HTML, CSS, Bootstrap and JavaScript/jQuery for the user interface.

### B. Client Registration and Login

- A client can submit registration information such as client ID, name, email, mobile number, password and address details.
- Registration information is inserted into the `clientregister` database table.
- The client login form checks the submitted email and password against the client records.
- On successful login, the application starts a PHP session and opens the client dashboard.

### C. Agency Registration and Login

- An advertising agency can submit agency ID, agency name, email, mobile number, password and address details.
- Agency registration information is stored in the `registration` table.
- Registered agencies can sign in through the agency login page.
- After successful login, the application starts a PHP session and opens the agency-side pages.

### D. Advertisement Type Management

- The project contains pages for adding and displaying advertisement types.
- Advertisement information includes fields such as advertisement type, size and cost.
- The PHP code handles different advertisement categories, including event branding, radio, film, outdoor and point-of-sale advertising.
- Advertisement type information is stored in the MySQL database and can be displayed by the related pages.

### E. Advertisement Booking

- The booking pages collect information such as advertisement type, agency reference, booking date and description.
- The booking-related PHP scripts save submitted information in the booking table.
- Client booking pages retrieve and display booking details, including the available status field.
- The project also contains booking action scripts for processing booking-related actions.

### F. Contact and Feedback

- Visitors can submit contact or feedback details such as name, email, mobile number and message.
- The PHP form handler saves submitted messages in the `databasecontact` table.
- Feedback pages retrieve and display stored messages for review.
- Related scripts provide feedback display and deletion functionality.

## 4. How the Project Works

1. A visitor opens the website's main page.
2. A client or agency selects the appropriate registration page and submits the required details.
3. PHP receives the form data and communicates with MySQL through the database connection file.
4. The registration data is stored in the corresponding database table.
5. The registered user signs in through the relevant login form.
6. PHP checks the submitted login details. When the details match, a session is started and the user is redirected to the relevant dashboard or page.
7. Advertisement information can be added and displayed through the advertisement-type pages.
8. A client can submit an advertisement booking request by providing the required booking details.
9. Booking information is saved in the database and can be retrieved by the related booking pages.
10. Contact messages and feedback are submitted through forms, stored in MySQL and displayed through the feedback pages.

### Basic Application Flow

```text
             Website Home Page
                     |
          +----------+----------+
          |                     |
     Client Module         Agency Module
          |                     |
    Registration             Registration
          |                     |
        Login                   Login
          |                     |
   Client Dashboard       Agency Pages
          |                     |
   View Ad Information   Manage Ad Type Details
          |
   Submit Booking Request
          |
       MySQL Database
          |
  Booking / Feedback / Contact Records
```

## 5. Technologies Used

| Technology | Purpose in the project |
|---|---|
| HTML5 | Creates the structure of website pages and forms. |
| CSS3 | Controls layout, colours, fonts and page styling. |
| Bootstrap | Helps create responsive layouts and interface components. |
| JavaScript | Adds client-side interactions. |
| jQuery | Supports JavaScript-based page interactions and included plugins. |
| PHP | Handles form submissions, sessions, login checks and database operations. |
| MySQL | Stores client, agency, advertisement, booking and feedback information. |
| MySQLi | Connects PHP scripts to the MySQL database and executes queries. |
| XAMPP | Can provide the local Apache and MySQL environment for running the project. |
| phpMyAdmin | Can be used to create the database and import the SQL file. |
| Visual Studio Code | Code editor used to view and modify project files. |

## 6. Database Details

The project includes SQL export files:

- `adagencyweb/database.sql`
- `adagencyweb/Dataagency/adagency.sql`

The SQL files define tables used by the application. Tables present in the supplied database script include:

- `clientregister` – client registration details.
- `registration` – agency registration details.
- `adverisebook` – advertisement booking records (table spelling as used in the project).
- `example` and `example2` – advertisement-type or related advertisement information.
- `advertise`, `advertisetype` and `adtypedatabase` – advertisement-related records.
- `databasecontact` and `contact` – contact or feedback-related records.
- `clientlogin` and `logindatabase` – login-related records.

The exact table usage depends on the PHP page being executed. The project contains more than one SQL export, so check which export matches the version of the application you are running.

## 7. Software Requirements

- Windows, Linux or macOS computer.
- XAMPP or another PHP and MySQL local server environment.
- PHP version compatible with the installed XAMPP package.
- MySQL or MariaDB.
- Web browser such as Chrome, Firefox or Edge.
- Visual Studio Code (recommended for editing).

## 8. Installation and Setup (Localhost)

1. Install and open XAMPP.
2. Start the **Apache** and **MySQL** services.
3. Copy the `adagencyweb` folder into the XAMPP `htdocs` directory. For example: `C:\xampp\htdocs\adagencyweb`.
4. Open phpMyAdmin at `http://localhost/phpmyadmin`.
5. Create a database named `adagency` (or use the database name expected by the connection file).
6. Select the database and import `database.sql`. If that SQL file does not match the application version, inspect and import the matching `Dataagency/adagency.sql` export instead. Do not import both blindly into the same database.
7. Open `con.php` and check the database host, username, password and database name. The supplied configuration currently uses `localhost`, `root`, an empty password and database name `adagency`, which is a common local XAMPP setup only.
8. Open the project in a browser, for example: `http://localhost/adagencyweb/`.
9. Navigate through the available registration, login, advertisement, booking and feedback pages to test the application.

## 9. Important Files and Folders

| File / Folder | Description |
|---|---|
| `index.html` | Main website entry page. |
| `con.php` | Contains the MySQL connection function used by several PHP pages. |
| `clientregister.php` | Handles client registration form submissions. |
| `clientloginform.php` | Handles client login and session creation. |
| `agencyregistration.php` | Handles agency registration. |
| `agencylogin.php` | Handles agency login and session creation. |
| `adtypes.php` | Handles advertisement-type form submissions. |
| `adtypedisplay.php` | Related advertisement-type display page. |
| `clientbooking.php` | Handles and displays client booking information. |
| `booking-actions.php` | Contains booking-related action handling. |
| `contact123.php` | Handles contact/feedback form submissions. |
| `feedback.php` | Retrieves and displays feedback records. |
| `database.sql` | MySQL database export. |
| `Dataagency/` | Contains an additional SQL export. |
| `css/`, `js/`, `img/` | Stylesheets, JavaScript files and image assets. |

## 10. Repository Structure

```text
Nayak-Advertise-Agency/
├── adagencyweb/                  # Website source code
│   ├── css/                      # Stylesheets
│   ├── js/                       # JavaScript files
│   ├── img/                      # Image assets
│   ├── Dataagency/               # Additional SQL export
│   ├── index.html                # Main page
│   ├── con.php                   # Database connection
│   ├── clientregister.php        # Client registration
│   ├── agencyregistration.php    # Agency registration
│   ├── clientbooking.php         # Booking pages/logic
│   ├── feedback.php              # Feedback display
│   └── database.sql              # Database export
├── README.md                     # Project documentation
├── Final Report AdAgency-sampriya.docx
└── myppt.pptx
```

## 11. Security and Deployment Notes

This repository documents an academic project and should be reviewed before public or production deployment.

- The supplied PHP files include a local database configuration. Do not publish real database passwords or production credentials.
- The supplied login code appears to compare password values directly. A production version should store password hashes using PHP's `password_hash()` and verify them with `password_verify()`.
- Review SQL queries and use prepared statements consistently to reduce SQL injection risk.
- Add server-side validation, authorization checks and secure session handling to all protected pages.
- Do not commit real client information, private database exports or sensitive files to a public repository.
- A GitHub repository stores source code; it does not automatically host or run this PHP/MySQL application. Use a PHP/MySQL hosting service to deploy it.

## 12. Future Enhancements

- Improve password security and role-based access control.
- Add stronger validation for all registration and booking forms.
- Improve booking status tracking and notifications.
- Add search, filtering and reporting for advertisement bookings.
- Improve the mobile-responsive design and accessibility.
- Add secure image/document upload handling if required.
- Deploy the application on a suitable PHP and MySQL hosting platform.

## 13. Project Purpose

Nayak Advertise Agency demonstrates how a PHP and MySQL web application can support basic advertising-service workflows. It brings together client and agency registration, advertisement information, booking requests and feedback handling in a single website. The project can be used as an academic demonstration of frontend development, server-side PHP programming, database connectivity and form-based web application development.

---

**Note:** This documentation describes functionality and technologies identified in the supplied project files. Individual pages and database operations should be tested in the local XAMPP environment before presenting the application as fully operational.
