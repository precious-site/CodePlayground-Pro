# CodePlayground-Pro
# Code Learning Platform

> A full-stack student-instructor coding platform built for structured assignment submission, grading, and code review workflows.

🌐 **Live Demo:** [codeacademy.free.nf](http://codeacademy.free.nf)

---

## Overview

DevIntake Pro is a production-ready educational platform that bridges the gap between students learning to code and instructors guiding them. It provides a complete, structured workflow — from assignment creation to submission, grading, and revision — all within a single unified system.

The platform supports three distinct user roles, each with a tailored dashboard and set of capabilities, making it scalable for individual instructors as well as larger institutions.

---

## Features

### 👨‍🎓 Student Dashboard
- Submit coding assignments with file uploads or direct code entry
- View assignment briefs, deadlines, and requirements
- Track submission history and current grading status
- Receive instructor feedback and act on revision requests
- Resubmit revised work with full iteration history preserved

### 👨‍🏫 Instructor Panel
- Create and manage assignments with descriptions, deadlines, and marking criteria
- Review, annotate, and grade student submissions
- Provide structured written feedback per submission
- Request revisions and track resubmission cycles
- Monitor class-wide progress at a glance

### 🛠️ Admin Dashboard
- Manage all users: students, instructors, and admins
- Create and oversee courses and assignment categories
- View platform-wide analytics and submission data
- Handle account approvals, suspensions, and role assignments

### 🧠 Core Platform Features
- **Integrated Code Editor** — syntax-highlighted in-browser code editor for direct code submission
- **Role-Based Authentication** — secure login with strict access controls per role
- **Notification System** — automated alerts for new assignments, submissions, and grading events
- **Revision Workflow** — full iteration history between student and instructor
- **Performance Optimisation** — query caching and lazy loading for fast page loads

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP (custom MVC-inspired architecture) |
| Database | MySQL |
| Frontend | JavaScript (ES6+), HTML5, CSS3 |
| Auth | Session-based authentication with role enforcement |
| API | Internal REST API for dynamic UI interactions |
| Hosting | Shared hosting with Cloudflare CDN |

---

## Project Structure

```
codeplayground/
├── admin/              # Admin panel pages and controllers
├── instructor/         # Instructor dashboard and grading views
├── student/            # Student dashboard and submission views
├── api/                # Internal REST API endpoints
├── assets/             # CSS, JS, images
├── config/             # Database connection and app config
├── includes/           # Shared PHP components (auth, helpers)
├── uploads/            # Student submission files
└── index.php           # Application entry point
```

---

## Database Overview

Key tables in the system:

- `users` — all accounts with role field (`student`, `instructor`, `admin`)
- `courses` — course records linked to instructors
- `assignments` — assignment briefs with deadlines, linked to courses
- `submissions` — student submissions with status and file references
- `grades` — grading records with score, feedback, and timestamps
- `notifications` — event-driven notification log per user

---

## Setup & Installation

### Requirements
- PHP 7.4+
- MySQL 5.7+
- Web server (Apache/Nginx) with `.htaccess` support
- Cloudflare (optional, recommended for CDN and caching)

### Steps

1. **Clone or upload** the project files to your web server root.

2. **Create the database:**
   ```sql
   CREATE DATABASE codeplayground_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

3. **Import the schema:**
   ```bash
   mysql -u your_user -p codeplayground_db < database/schema.sql
   ```

4. **Configure the connection** in `config/db.php`:
   ```php
   define('DB_HOST', 'localhost');
   define('DB_NAME', 'codeplayground_db');
   define('DB_USER', 'your_db_user');
   define('DB_PASS', 'your_db_password');
   ```

5. **Set the upload directory permissions:**
   ```bash
   chmod 755 uploads/
   ```

6. **Create the first admin account** by running the seed script or inserting directly:
   ```sql
   INSERT INTO users (name, email, password, role)
   VALUES ('Admin', 'admin@yourdomain.com', 'hashed_password', 'admin');
   ```

7. Visit your domain and log in with your admin credentials.

---

## Security Considerations

- All user inputs are sanitised and validated server-side before database interaction
- Passwords are hashed using `password_hash()` with `PASSWORD_BCRYPT`
- Sessions use regenerated IDs on login to prevent session fixation
- File uploads are restricted by type and size, stored outside the web root
- SQL queries use prepared statements throughout to prevent injection

---

## Author

**Precious James** — Full-Stack Web Developer
- 🌐 [preciousjames.42web.io](https://precioujames.42web.io)
- 💼 [LinkedIn](https://www.linkedin.com/in/precious-james-818451321)
- 🐙 [GitHub](https://github.com/precious-site)
- ✉ chigozirimprecious372@gmail.com
