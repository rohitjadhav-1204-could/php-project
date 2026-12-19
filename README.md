# PHP Signup Form with MariaDB on AWS EC2

## Project Overview

This project is a PHP-based Signup Form hosted on an Amazon EC2 instance. It allows users to submit their personal information through an HTML form and stores the submitted data in a MariaDB database.

The project demonstrates PHP, database connectivity, and web server configuration on AWS.

## Technologies Used

- **Cloud Platform:** AWS
- **Compute Service:** Amazon EC2
- **Operating System:** Amazon Linux 2023
- **Web Server:** Nginx
- **Backend:** PHP 8.6.1
- **Database:** MariaDB
- **Database Driver:** MySQLnd
- **Version Control:** Git & GitHub

## Project Features

- User Signup Form
- Name and Email Input
- Website URL Input
- Comment Section
- Gender Selection
- PHP Form Processing
- MariaDB Database Connectivity
- Store User Information in Database
- Successful Form Submission Message

## AWS EC2 Configuration

1. Launched an Amazon EC2 instance.
2. Installed Nginx, MariaDB, PHP, and Git.
3. Started and enabled the required services.
4. Installed the PHP MySQLnd extension.
5. Cloned the PHP project from GitHub.
6. Configured the PHP application on the EC2 server.

## Database Configuration

**Database Name:** `FCT`

**Table Name:** `users`

| Column | Data Type |
|---|---|
| id | INT (Auto Increment, Primary Key) |
| name | VARCHAR(50) |
| email | VARCHAR(100) |
| website | VARCHAR(200) |
| comment | VARCHAR(500) |
| gender | VARCHAR(50) |

## Project Screenshots

### 1. Signup Form

<img width="952" height="540" alt="input_Screenshot 2026-12-19 105315" src="https://github.com/user-attachments/assets/87221c79-fe28-475b-8a62-4471aedc2fdf" />


### 2. Successful Form Submission

<img width="956" height="537" alt="Screenshot 2026-12-19 113624" src="https://github.com/user-attachments/assets/57c3395d-66c6-4dd7-a8ca-e8f4c83296dc" />


### 3. MariaDB Database Output

<img width="959" height="540" alt="sql_Screenshot 2026-12-19 114214" src="https://github.com/user-attachments/assets/b3e12c18-a7dc-499c-a8a9-3211da9287f3" />


## Project Workflow

1. User opens the Signup Form in a web browser.
2. User enters personal information.
3. The form submits the information to `submit.php`.
4. PHP processes the submitted data.
5. PHP connects to the MariaDB database.
6. User information is inserted into the `users` table.
7. A successful submission message is displayed.

## Installation and Setup

```bash
# Update the system
sudo yum update -y

# Install required packages
sudo yum install nginx mariadb105-server php git -y

# Start services
sudo systemctl start nginx mariadb php-fpm

# Enable services
sudo systemctl enable nginx mariadb php-fpm

# Install PHP MySQL extension
sudo yum install php8.6-mysqlnd -y

# Clone project
cd /usr/share/nginx/html/
sudo git clone https://github.com/rohitjadhav-1204-could/php-project.git
```

## Database Verification

```sql
USE FCT;

SELECT * FROM users;
```

The submitted user records can be verified in the MariaDB database.

## Learning Outcomes

- Learned how to deploy a PHP application on AWS EC2.
- Understood Nginx and PHP-FPM configuration.
- Learned MariaDB database and table creation.
- Implemented PHP and MariaDB database connectivity.
- Practiced Git and GitHub for project management.

## Author

**Rohit Jadhav**

GitHub: [rohitjadhav-1204-could](https://github.com/rohitjadhav-1204-could)

Repository: [PHP Project](https://github.com/rohitjadhav-1204-could/php-project)
