# Secure Full-Stack Authentication System with AJAX

A production-grade user authentication system demonstrating secure web development practices, modern frontend techniques, and database-driven user management. This project implements a complete login/registration workflow with session management, password security, and a member-only dashboard featuring an academic GPA calculator with persistent data storage.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Security Implementation](#security-implementation)
- [Technology Stack](#technology-stack)
- [Installation & Setup](#installation--setup)
- [Usage Guide](#usage-guide)
- [Project Structure](#project-structure)
- [API Endpoints](#api-endpoints)
- [Database Schema](#database-schema)
- [Limitations & Constraints](#limitations--constraints)
- [Learning Outcomes](#learning-outcomes)
- [License](#license)

## Overview

This project demonstrates a security-first approach to building web authentication systems. It showcases the integration of client-side JavaScript with server-side PHP to create a seamless, single-page-application-like experience without relying on frontend frameworks. The system is designed for educational purposes while following industry best practices for credential management, input validation, and secure session handling.

**Use Cases:**
- Academic projects demonstrating full-stack web development
- Learning resource for secure authentication patterns
- Foundation for building member-only web applications
- Reference implementation for AJAX-driven PHP applications

## Key Features

### Authentication & Security

- **Secure Password Storage**: Implements PHP's `password_hash()` with bcrypt algorithm (PASSWORD_DEFAULT), ensuring passwords are never stored in plain text
- **SQL Injection Prevention**: All database queries use MySQLi prepared statements with parameterized queries, eliminating SQL injection vulnerabilities
- **Session Security**: Session regeneration on successful login prevents session fixation attacks
- **XSS Protection**: Output escaping using `htmlspecialchars()` prevents cross-site scripting attacks
- **Authentication Gate**: Server-side session validation on protected pages redirects unauthorized users

### User Experience

- **AJAX-Driven Interface**: Form submissions use the Fetch API for asynchronous communication, providing instant feedback without page reloads
- **JSON API Communication**: Clean RESTful-style JSON responses enable structured client-server communication
- **Dynamic UI Feedback**: Real-time success/error messages with contextual styling
- **Password Visibility Toggle**: Click-and-hold functionality allows users to verify password entry
- **Form Mode Switching**: Seamless toggle between login and registration modes on a single page

### Data Persistence

- **User Profile Data**: Logged-in users can save academic data (CGPA and credits) to the database
- **Automatic Data Loading**: Saved user data is automatically retrieved and populated on login
- **GPA Goal Calculator**: Interactive tool calculates required semester GPA to achieve target CGPA
- **UPDATE Query Implementation**: Demonstrates database UPDATE operations for modifying existing user records

### Design & Interface

- **Modern Card-Based Layout**: Clean, centered authentication card with gradient background
- **Responsive Styling**: CSS Grid and Flexbox for adaptive layouts
- **Color-Coded Feedback**: Visual distinction between success (green) and error (red) states
- **Professional Typography**: System fonts (Segoe UI) for cross-platform consistency

## System Architecture

### Request Flow Diagram

```
┌─────────────┐          ┌──────────────┐          ┌──────────────┐
│   Browser   │          │  PHP Server  │          │   MySQL DB   │
│ (index.html)│          │  (auth.php)  │          │(login_project)│
└──────┬──────┘          └──────┬───────┘          └──────┬───────┘
       │                        │                         │
       │ 1. Form Submit (AJAX)  │                         │
       │───────────────────────>│                         │
       │                        │ 2. Validate Input       │
       │                        │                         │
       │                        │ 3. Query (Prepared Stmt)│
       │                        │────────────────────────>│
       │                        │                         │
       │                        │ 4. Result Set           │
       │                        │<────────────────────────│
       │                        │ 5. Password Verify      │
       │                        │                         │
       │                        │ 6. Session Create       │
       │                        │                         │
       │ 7. JSON Response       │                         │
       │<───────────────────────│                         │
       │ 8. Redirect to Dashboard                         │
       │───────────────────────────────────────────────────────>
       │                                                   │
       │                   welcome.php                     │
       │                        │                         │
       │                        │ 9. Load User Data       │
       │                        │<────────────────────────│
       │ 10. Render Dashboard   │                         │
       │<───────────────────────│                         │
```

### Component Interaction

**1. Authentication Layer** (`auth.php`)
- Handles login and registration requests via POST
- Routes requests based on `action` parameter
- Returns JSON responses for client consumption
- Manages session initialization and user ID storage

**2. Session Guard** (`welcome.php`, `save_gpa.php`)
- Validates session state before granting access
- Redirects unauthenticated users to login page
- Loads user-specific data from database

**3. Frontend Controller** (`script.js`)
- Intercepts form submissions to prevent page reload
- Sends AJAX requests with form data
- Processes JSON responses and updates UI
- Manages form mode toggling and password visibility

**4. Data Persistence Layer** (`save_gpa.php`)
- Accepts GPA update requests via POST
- Validates session and input data
- Executes UPDATE query to modify user record
- Returns JSON status response

## Security Implementation

### Password Hashing

```php
// Registration: Hash before storage
$password_hash = password_hash($_POST['password'], PASSWORD_DEFAULT);

// Login: Verify against stored hash
password_verify($_POST['password'], $user['password'])
```

The system uses PHP's built-in password hashing functions, which implement bcrypt with automatic salt generation. As of PHP 7.4+, `PASSWORD_DEFAULT` uses bcrypt with a cost factor of 10.

### SQL Injection Prevention

All database queries use prepared statements with bound parameters:

```php
$sql = "SELECT id, password FROM users WHERE username = ?";
$stmt = $conn->prepare($sql);
$stmt->bind_param("s", $_POST['username']);
$stmt->execute();
```

User input is never concatenated directly into SQL strings, preventing malicious SQL commands from being executed.

### Session Management

```php
session_regenerate_id();              // Prevent session fixation
$_SESSION['loggedin'] = TRUE;         // Authentication flag
$_SESSION['id'] = $user['id'];        // User identifier
$_SESSION['name'] = $_POST['username']; // Display name
```

Session IDs are regenerated upon successful login to prevent session fixation attacks. Protected pages verify the `loggedin` flag before rendering content.

### Input Validation

- **Client-Side**: HTML5 `required` attributes enforce field completion
- **Server-Side**: PHP validates presence of expected POST parameters
- **Output Escaping**: `htmlspecialchars()` prevents XSS when displaying user data

## Technology Stack

| Layer          | Technology                | Purpose                              |
|----------------|---------------------------|--------------------------------------|
| Frontend       | HTML5                     | Semantic structure and forms         |
|                | CSS3                      | Styling, gradients, flexbox/grid     |
|                | JavaScript (ES6+)         | DOM manipulation, Fetch API          |
| Backend        | PHP 7.4+                  | Server-side logic and validation     |
|                | MySQLi                    | Database connectivity and queries    |
| Database       | MySQL 5.7+                | User data and session storage        |
| Server         | Apache (XAMPP)            | Local development server             |
| API Pattern    | JSON REST-like            | Client-server communication          |

## Installation & Setup

### Prerequisites

- XAMPP (or equivalent LAMP/WAMP stack)
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Modern web browser (Chrome, Firefox, Edge, Safari)

### Step-by-Step Installation

**1. Install and Start XAMPP**

Download XAMPP from [https://www.apachefriends.org](https://www.apachefriends.org) and install it. Start the following services from the XAMPP Control Panel:
- Apache (web server)
- MySQL (database server)

**2. Create the Database**

Open phpMyAdmin by navigating to `http://localhost/phpmyadmin` in your browser.

- Click "New" in the left sidebar
- Enter database name: `login_project`
- Select collation: `utf8mb4_general_ci`
- Click "Create"

**3. Create the Users Table**

Select the `login_project` database, then click on the "SQL" tab. Execute the following SQL:

```sql
CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL,
  `password` varchar(255) NOT NULL,
  `current_cgpa` decimal(4,2) DEFAULT NULL,
  `credits_completed` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `username` (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**4. Deploy the Application**

Copy the project files to your XAMPP `htdocs` directory:

```
C:\xampp\htdocs\php-auth-project\    (Windows)
/opt/lampp/htdocs/php-auth-project/  (Linux)
/Applications/XAMPP/htdocs/php-auth-project/  (macOS)
```

**5. Verify Database Configuration**

Open `auth.php`, `welcome.php`, and `save_gpa.php` and confirm the database credentials match your setup:

```php
$server_name = "localhost";
$db_username = "root";
$db_password = "";           // Default XAMPP password is empty
$db_name = "login_project";
```

**6. Access the Application**

Open your browser and navigate to:

```
http://localhost/php-auth-project/
```

You should see the login/registration interface.

### Troubleshooting

| Issue | Solution |
|-------|----------|
| "Connection failed" error | Verify MySQL is running in XAMPP Control Panel |
| 404 Page Not Found | Check project folder is in `htdocs` directory |
| Blank page after login | Check PHP error log at `xampp/php/logs/php_error_log` |
| "Username already taken" | Username must be unique; try a different name |

## Usage Guide

### Registering a New Account

1. On the login page, click "Register here"
2. Enter a unique username (3-50 characters)
3. Enter a password (will be hashed before storage)
4. Re-enter password in "Confirm Password" field
5. Click "Register Now"
6. Upon success, you'll see "Registration successful! Please login."
7. Click "Login here" to return to login mode

### Logging In

1. Enter your registered username
2. Enter your password (use the eye icon to verify entry)
3. Click "Login"
4. Upon success, you'll be redirected to the dashboard

### Using the GPA Calculator

The dashboard features a GPA goal calculator that helps students determine what semester GPA they need to achieve their target CGPA.

**Calculation Formula:**

```
Required Semester GPA = (Target CGPA × Total Credits - Current CGPA × Completed Credits) / Current Semester Credits
```

**Example Scenario:**

- Current CGPA: 7.80
- Completed Credits: 90
- Target CGPA: 8.00
- Current Semester Credits: 20

Result: You need a semester GPA of **8.20** to reach your target.

**Steps:**

1. Enter your current CGPA (e.g., 7.80)
2. Enter total credits completed so far (e.g., 90)
3. Enter your target CGPA goal (e.g., 8.00)
4. Enter credits you're taking this semester (e.g., 20)
5. Click "Calculate Goal" to see the required semester GPA
6. Click "Save My New GPA" to persist the data

When you save, the system calculates your new CGPA (assuming you hit your target) and updates the form fields for future calculations.

### Logging Out

Click the "Logout" button in the top-right corner. This will:
- Destroy your PHP session
- Clear all session variables
- Redirect you to the login page

## Project Structure

```
php-auth-project/
│
├── index.html              # Main landing page with login/register forms
├── auth.php                # Authentication API endpoint (login & register)
├── welcome.php             # Protected dashboard with GPA calculator
├── save_gpa.php            # API endpoint for saving user GPA data
├── logout.php              # Session destruction and logout handler
├── script.js               # Frontend JavaScript (AJAX, form handling)
└── README.md               # This documentation file
```

### File Descriptions

| File | Lines | Purpose |
|------|-------|---------|
| `index.html` | 140 | Single-page authentication interface with embedded CSS |
| `auth.php` | 116 | Handles login/register requests, returns JSON responses |
| `welcome.php` | 239 | Session-protected dashboard with GPA calculator and inline JS |
| `save_gpa.php` | 54 | Processes GPA update requests, returns JSON status |
| `logout.php` | 14 | Destroys session and redirects to login |
| `script.js` | 96 | AJAX form submission, mode toggling, password visibility |

## API Endpoints

### POST `/auth.php`

Handles user authentication and registration.

**Request Parameters:**

| Parameter | Required | Description |
|-----------|----------|-------------|
| `action` | Yes | Either `login` or `register` |
| `username` | Yes | User's username |
| `password` | Yes | User's password |
| `confirm_password` | Conditional | Required when `action=register` |

**Response Format:**

```json
{
  "status": "success|error",
  "message": "Human-readable message",
  "redirect": "welcome.php"  // Only on successful login
}
```

**Example Login Request:**

```javascript
const formData = new FormData();
formData.append('action', 'login');
formData.append('username', 'john_doe');
formData.append('password', 'SecurePass123');

fetch('auth.php', { method: 'POST', body: formData })
  .then(response => response.json())
  .then(data => console.log(data));
```

**Example Success Response:**

```json
{
  "status": "success",
  "message": "Login successful! Redirecting...",
  "redirect": "welcome.php"
}
```

**Example Error Response:**

```json
{
  "status": "error",
  "message": "Incorrect username or password!"
}
```

### POST `/save_gpa.php`

Updates user's GPA data (requires active session).

**Request Parameters:**

| Parameter | Required | Description |
|-----------|----------|-------------|
| `new_gpa` | Yes | Updated CGPA value (decimal) |
| `new_credits` | Yes | Updated total credits (integer) |

**Response Format:**

```json
{
  "status": "success|error",
  "message": "Human-readable message"
}
```

**Authentication:** Requires valid session with `$_SESSION['loggedin'] === TRUE`

## Database Schema

### `users` Table

Stores user credentials and academic data.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT(11) | PRIMARY KEY, AUTO_INCREMENT | Unique user identifier |
| `username` | VARCHAR(50) | NOT NULL, UNIQUE | User's login name |
| `password` | VARCHAR(255) | NOT NULL | Bcrypt password hash |
| `current_cgpa` | DECIMAL(4,2) | NULL | Current cumulative GPA (0.00-10.00) |
| `credits_completed` | INT(11) | NULL | Total academic credits earned |

**Indexes:**
- Primary key on `id`
- Unique index on `username` (enforces username uniqueness)

**Storage Engine:** InnoDB (supports transactions and foreign keys)

**Character Set:** utf8mb4 (supports emoji and international characters)

**Example Record:**

```sql
INSERT INTO users (username, password, current_cgpa, credits_completed)
VALUES ('student123', '$2y$10$abcdefghijklmnopqrstuvwxyz', 8.25, 110);
```

## Limitations & Constraints

### Current Implementation Constraints

1. **Single-Server Architecture**: Designed for local development (XAMPP); not configured for production deployment
2. **No HTTPS**: Credentials transmitted over unencrypted HTTP in local environment
3. **No Email Verification**: Accounts are immediately active without email confirmation
4. **No Password Reset**: Users cannot recover forgotten passwords
5. **No Rate Limiting**: Vulnerable to brute-force attacks on login endpoint
6. **Session Storage**: Sessions stored in file system (default PHP behavior)
7. **No CSRF Protection**: Forms lack anti-CSRF tokens
8. **Basic Input Validation**: No regex validation for username/password strength
9. **Hard-Coded Credentials**: Database credentials stored in source code
10. **No Logging**: Authentication attempts and errors are not logged
11. **Single Database Connection**: No connection pooling or optimization
12. **No Account Management**: Users cannot update username or delete accounts

### Known Technical Debt

- **Database credentials** in multiple files (violates DRY principle)
- **No environment variables** for configuration management
- **Mixed concerns** in `welcome.php` (presentation and business logic)
- **No separation** between views and controllers
- **Inline CSS and JavaScript** in HTML files (violates separation of concerns)
- **No unit tests** or automated testing infrastructure

### Browser Compatibility

- **Requires ES6+ support** (arrow functions, const/let, Fetch API)
- **Minimum browser versions**: Chrome 42+, Firefox 39+, Safari 10.1+, Edge 14+
- **No polyfills** for older browsers

### Scalability Constraints

- **Single-user sessions**: No multi-device session management
- **No caching layer**: Database queried on every page load
- **Synchronous operations**: No queue system for background tasks
- **File-based sessions**: Performance degrades with many concurrent users

## Learning Outcomes

This project demonstrates the following web development concepts:

### Backend Development

- PHP session management and cookie handling
- Password hashing algorithms and cryptographic best practices
- Prepared statements and SQL injection prevention
- RESTful API design patterns with JSON responses
- Server-side input validation and sanitization
- Database CRUD operations (Create, Read, Update)

### Frontend Development

- Asynchronous JavaScript (AJAX) with Fetch API
- Promise-based programming and error handling
- DOM manipulation and event listeners
- Dynamic form validation and UI state management
- CSS Grid and Flexbox layout techniques
- Responsive design principles

### Security Principles

- Authentication vs. Authorization
- Session fixation and hijacking prevention
- XSS (Cross-Site Scripting) mitigation
- SQL injection attack vectors and prevention
- Password storage best practices
- Secure credential transmission considerations

### Full-Stack Integration

- Client-server communication patterns
- API contract design and versioning
- Error handling across technology layers
- State synchronization between frontend and backend
- Database-driven application architecture

## License

This project is intended for educational purposes. Feel free to use, modify, and distribute as needed for learning and teaching web development concepts.

---

**Project Metadata:**
- **Version**: 2.0
- **Last Updated**: November 2025
- **Maintained**: Educational purposes
- **Compatibility**: PHP 7.4+, MySQL 5.7+, Modern browsers

For questions, improvements, or issues, please refer to the project repository or contact the maintainer.
