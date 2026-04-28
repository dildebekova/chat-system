# LumiViva Chat

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)
![Backend](https://img.shields.io/badge/backend-PHP-777BB4.svg)
![Database](https://img.shields.io/badge/database-MySQL-4479A1.svg)

LumiViva Chat is a nostalgic instant messaging web app inspired by the classic MSN Messenger experience. It is built with plain HTML, CSS, JavaScript, and PHP, and includes real-time chat, user status, contact management, and a classic "Buzz" feature.

---

## Features

- **Instant Messaging** with asynchronous updates.
- **Buzz Feature** to send a classic attention notification.
- **Online Status** updates for active users.
- **Contact Management** to add friends by email.
- **Sound Notifications** for messages and buzzes.
- **Responsive Design** for mobile and desktop.

## Technology Stack

- Frontend: HTML5, CSS3, Vanilla JavaScript
- Backend: PHP
- Database: MySQL / MariaDB
- Architecture: PHP session-based authentication and REST-style API endpoints

## Setup Instructions

Follow these steps to run LumiViva Chat locally.

### Prerequisites

- PHP 7.4 or higher
- MySQL or MariaDB
- A local web server environment such as XAMPP, WAMP, or PHP built-in server

### Installation

1. Clone the repository:

```bash
git clone https://github.com/AngelSPerez/LumiViva-Chat.git
cd LumiViva-Chat
```

2. Start your MySQL service.

3. Create the database and import the schema:

- Open phpMyAdmin or your SQL client.
- Create a database named `lumiviva_chat`.
- Import the file `lumiviva_chat.sql` from the project root.

4. Configure database access in `proyect/twin/config.php`:

```php
$host = 'localhost';
$db   = 'lumiviva_chat';
$user = 'root';
$pass = '';
```

> Adjust the database user and password if your local MySQL setup uses different credentials.

5. Start a local PHP server from the `proyect/twin` folder:

```bash
php -S localhost:3000
```

6. Open the app in your browser:

```text
http://localhost:3000/index.html
```

## Test Accounts

Use these accounts to test the app quickly:

- Email: `angel@gmail.com` | Password: `123456`
- Email: `alex@gmail.com`  | Password: `123456`

## Project Structure

- `proyect/twin/index.html` — login page
- `proyect/twin/main.html` — main chat interface
- `proyect/twin/conversation.html` — conversation view
- `proyect/twin/script.js` — client-side app logic
- `proyect/twin/styles/` — CSS stylesheets
- `proyect/twin/api/` — backend API endpoints
- `proyect/twin/config.php` — database configuration and helpers
- `proyect/lumiviva_chat.sql` — database schema and seed data

## Contribution

Contributions are welcome. Please read `CONTRIBUTING.md` for guidelines and best practices.

## License

This project is licensed under the MIT License. See `LICENSE` for details.

---

Made with nostalgia for classic chat apps.
