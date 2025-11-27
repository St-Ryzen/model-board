# Model Board

> **Professional Chatter Management System for Maloum.com Model Accounts**

Model Board is a complete control system for managing multiple Maloum.com model accounts with integrated AI translation, earnings tracking, and browser automation. Built for agencies and model managers to efficiently handle multiple chatters across different model accounts.

![License](https://img.shields.io/badge/license-Proprietary-red.svg)
![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![Flask](https://img.shields.io/badge/flask-3.0+-green.svg)

## ✨ Features

### 🔐 Account Management
- **Secure Credential Storage** - Fernet encryption for model account passwords
- **Role-Based Access Control** - Admin and Chatter user roles
- **Multi-Account Support** - Manage unlimited model accounts from one dashboard
- **Browser Automation** - Selenium-based auto-login with persistent profiles
- **Account Assignment** - Assign specific chatters to specific model accounts

### 🌐 Browser Extension (Linguana AI Translator)
- **Real-Time Translation** - AI-powered message translation for international chatters
- **Earnings Monitor** - Automatic transaction detection on earnings pages
- **Google Sheets Sync** - Real-time earnings data synchronization
- **Emoji Picker** - Custom keyboard layout for quick emoji access
- **Cache Management** - Optimized API request caching

### 📊 Earnings Tracking
- **Transaction Detection** - Monitors Maloum.com payout page for new transactions
- **Google Sheets Integration** - Automatic sync with customizable spreadsheet
- **Duplicate Prevention** - Transaction ID-based deduplication
- **Real-Time Updates** - 60-second polling interval (configurable)

### 🔄 Auto-Update System
- **Startup Check** - Automatically checks for new versions on launch
- **Beautiful Notifications** - Glassmorphic update banner on login page
- **One-Click Install** - Download and install updates with a single click
- **Automatic Restart** - App restarts after successful update

### 🛡️ Security Features
- **Password Encryption** - Fernet symmetric encryption for stored passwords
- **CSRF Protection** - Flask-WTF CSRF tokens on all forms
- **Session Management** - Flask-Login for secure user sessions
- **Input Validation** - Sanitization and validation on all user inputs
- **Activity Logging** - Complete audit trail in Supabase database

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- Google Chrome browser
- Supabase account (free tier works)
- Git (for cloning the repository)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/St-Ryzen/model-board.git
   cd model-board
   ```

2. **Set up the backend:**
   ```bash
   cd app
   pip install -r requirements.txt
   ```

3. **Configure environment variables:**
   ```bash
   # Copy the example .env file
   cp .env.example .env

   # Edit .env with your Supabase credentials
   # SUPABASE_URL=your_supabase_project_url
   # SUPABASE_KEY=your_supabase_anon_key
   ```

4. **Set up the database:**
   - Go to your Supabase SQL Editor
   - Run the SQL schema files in order:
     ```
     setup_database.sql
     add_assigned_by_columns.sql
     ```
   - See `SETUP.md` for detailed database setup instructions

5. **Run the application:**

   **Windows:**
   ```bash
   # Double-click server-for-windows.bat
   # OR run:
   python app.py
   ```

   **macOS/Linux:**
   ```bash
   python app.py
   ```

6. **Access the application:**
   - Open your browser to: `http://127.0.0.1:5000`
   - Default admin credentials:
     - Username: `admin`
     - Password: `admin123`
   - **⚠️ Change the default password immediately!**

## 📁 Project Structure

```
model-board/
├── app/                          # Flask backend application
│   ├── app.py                    # Main Flask application
│   ├── updater.py                # Auto-update functionality
│   ├── requirements.txt          # Python dependencies
│   ├── VERSION                   # Current version number
│   ├── .env.example              # Environment variables template
│   ├── templates/                # Jinja2 HTML templates
│   │   ├── base.html
│   │   ├── login.html
│   │   ├── dashboard.html
│   │   ├── model_accounts.html
│   │   └── ...
│   ├── browser_profiles/         # Chrome profiles (gitignored)
│   ├── logs/                     # Application logs (gitignored)
│   └── *.sql                     # Database schema files
├── extension/                    # Browser extension
│   └── Linguana-v2.4.0/          # AI Translator extension
│       ├── manifest.json
│       ├── background.js
│       ├── content.js
│       ├── earnings-monitor.js
│       ├── google-sheets-sync.js
│       └── ...
├── README.md                     # This file
├── LICENSE                       # MIT License
├── .gitignore                    # Git ignore rules
└── server-for-windows.bat        # Windows launcher script
```

## 🎯 Usage Guide

### For Admins

1. **Add Model Accounts:**
   - Navigate to "Model Accounts" → "Setup Accounts"
   - Enter model username, actual login username, and password
   - Test login to verify credentials
   - Browser opens for extension installation

2. **Assign Chatters:**
   - Go to "Model Accounts" tab
   - Click the assign button (user icon) next to an account
   - Select "Assign to Chatter" and choose a chatter
   - Multiple chatters can be assigned to one account

3. **Create Chatter Users:**
   - Navigate to "User Management"
   - Click "Add User"
   - Enter username and password
   - Uncheck "Admin" for regular chatters

4. **Monitor Activity:**
   - View activity logs in Supabase dashboard
   - Check earnings sync status in "Earnings Sync" tab

### For Chatters

1. **View Assigned Accounts:**
   - Log in to your dashboard
   - See only accounts assigned to you

2. **Launch Account:**
   - Click "Launch Account" button
   - Browser opens with auto-login
   - Linguana extension provides translation and earnings tracking

3. **Account Status:**
   - Green indicator: Account is ready
   - Orange indicator: Account in use by someone else
   - Cannot launch accounts that are locked by other users

## 🔧 Configuration

### Google Sheets Integration

1. **Create a Google Cloud Project:**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project
   - Enable Google Sheets API

2. **Create Service Account:**
   - Create service account credentials
   - Download JSON key file

3. **Configure in Extension:**
   - Click Linguana extension icon
   - Paste service account credentials
   - Enter Google Sheet ID
   - Click "Save Settings"

### Earnings Monitoring

The extension automatically:
- Detects when you visit `/payout` page on Maloum.com
- Scans for new transactions every 60 seconds
- Syncs to Google Sheets with columns:
  - Model Name
  - Transaction ID
  - Date/Time
  - Type
  - Customer
  - Net Amount
  - Gross Amount
  - Platform Fee
  - Synced At

## 🔄 Updating Model Board

Model Board includes an automatic update system:

1. **Automatic Detection:**
   - App checks for updates on startup
   - Update banner appears on login page if available

2. **Manual Update:**
   - Click "Update Now" on the banner
   - Confirm the update
   - Files download and install automatically
   - App restarts with new version

3. **Manual Installation:**
   - Download latest release from [GitHub Releases](https://github.com/St-Ryzen/model-board/releases)
   - Extract ZIP file
   - Copy files over existing installation (preserves `.env`, `secret.key`, `browser_profiles`)

## 🛠️ Tech Stack

- **Backend:** Flask 3.0+, Python 3.8+
- **Database:** Supabase (PostgreSQL)
- **Authentication:** Flask-Login
- **Forms:** Flask-WTF with CSRF protection
- **Encryption:** Cryptography (Fernet)
- **Browser Automation:** Selenium WebDriver
- **Extension:** Chrome Extension (Manifest V3)
- **AI Translation:** External API integration
- **Sheets API:** Google Sheets API v4

## 📝 Database Schema

### Users Table
- `id` (BIGINT) - Primary key
- `username` (VARCHAR) - Unique username
- `password_hash` (TEXT) - Bcrypt hashed password
- `is_admin` (BOOLEAN) - Admin flag

### Model Accounts Table
- `id` (BIGINT) - Primary key
- `model_username` (VARCHAR) - Display name
- `actual_username` (VARCHAR) - Login username
- `encrypted_password` (BYTEA) - Encrypted password
- `assigned_chatter_ids` (INTEGER[]) - Array of assigned chatter IDs
- `assigned_by_admin_id` (BIGINT) - Admin who assigned
- `assigned_by_admin_name` (TEXT) - Admin username
- `assigned_at` (TIMESTAMP) - Assignment timestamp
- `created_at` (TIMESTAMP) - Creation timestamp
- `last_session_update` (TIMESTAMP) - Last session update

### Activity Logs Table
- `id` (BIGINT) - Primary key
- `timestamp` (TIMESTAMP) - Log timestamp
- `user_id` (BIGINT) - User ID
- `action` (VARCHAR) - Action type
- `details` (JSONB) - Additional details
- `ip_address` (INET) - IP address

## 📄 License

This project is proprietary software. All rights reserved by Noel Periarce (St-Ryzen / Creator Side).

**Copyright © 2025 Noel Periarce. All rights reserved.**

Unauthorized copying, distribution, modification, or use of this software is strictly prohibited. See the [LICENSE](LICENSE) file for full details.

For licensing inquiries or permissions, please contact via GitHub.

## 🐛 Known Issues

- ChromeDriver version must match installed Chrome version
- Supabase query timeouts on large datasets (retry logic implemented)
- Extension requires manual installation in each browser profile

## 🔮 Roadmap

- [ ] Multi-language support for UI
- [ ] Advanced analytics dashboard
- [ ] Mobile app for account monitoring
- [ ] Automated chatter scheduling
- [ ] Integration with more platforms
- [ ] Advanced reporting features

## 💬 Support

For questions, issues, or feature requests:
- Open an issue on [GitHub Issues](https://github.com/St-Ryzen/model-board/issues)
- Check existing issues for solutions

## 👏 Acknowledgments

- **Maloum.com** - Platform integration
- **Supabase** - Database and backend services
- **Flask** - Web framework
- **Selenium** - Browser automation

## ⚠️ Disclaimer

This project is for educational and management purposes only. Users are responsible for complying with Maloum.com's terms of service and all applicable laws and regulations.

---

**Made with ❤️ by Creator Side**

**Version:** 1.0.9
