# 🖥️ BuildMyRig

BuildMyRig is a web-based PC building and component management platform that allows users to configure custom PCs and enables administrators to manage components, orders, and analytics efficiently.

---

## 🚀 Features

### 👤 User Features
- User Registration & Login
- Custom PC Builder
- Browse Components by Category
- Place Build Orders
- Order Tracking

### 🛠️ Admin Features
- Add / Edit / Delete Components
- Bulk Upload Components via CSV
- Bulk Delete Components
- Image Upload for Components
- Dashboard with Analytics
- Revenue Tracking (₹)
- Completed & Pending Builds Tracking

---

## 🏗️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** PHP (MySQLi)
- **Database:** MySQL
- **Server:** Apache (XAMPP)
- **Authentication:** PHP Sessions + Password Hashing
- **Charts (Optional):** Chart.js

---

## 📂 Project Structure

```
BuildMyRig/
│
├── config.php
├── homepage.php
├── homepage.css
├── homepage.js
│
├── login.php
├── register.php
├── logout.php
│
├── admin/
│   ├── dashboard.php
│   ├── orders.php
│   ├── add_component.php
│   ├── edit_component.php
│   ├── admin_api.php
│
├── uploads/
│   └── components/
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
└── database/
    └── buildmyrig.sql
```

---

## ⚙️ Installation Guide

### 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/BuildMyRig.git
```

Move the folder into:

```
C:/xampp/htdocs/
```

---

### 2️⃣ Setup Database

1. Open **phpMyAdmin**
2. Create a database:

```
buildmyrig
```

3. Import:

```
database/buildmyrig.sql
```

---

### 3️⃣ Configure Database Connection

Edit `config.php`:

```php
<?php
$host = "localhost";
$user = "root";
$password = "";
$database = "buildmyrig";

$conn = new mysqli($host, $user, $password, $database);

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}
?>
```

---

### 4️⃣ Start XAMPP

- Start Apache
- Start MySQL
- Open:

```
http://localhost/BuildMyRig/
```

---

## 🗄️ Database Schema Overview

### Tables

- `users`
- `components`
- `categories`
- `brands`
- `build_orders`

### Relationships

- components → categories (FK)
- components → brands (FK)
- build_orders → users (FK)

---

## 🔐 Authentication

- Passwords stored using `password_hash()`
- Sessions managed securely
- Admin users identified via `is_admin` column

---

## 📊 Admin Dashboard Metrics

- Total Earnings (₹)
- Completed Builds
- Pending Builds
- Total Components
- Monthly Revenue Chart (Last 6 Months)

---

## 📦 Bulk Upload CSV Format

Required columns:

```
sku,name,category_id,brand_id,price,stock,description
```

---

## 🧪 Recommended Improvements (Future Scope)

- Payment Gateway Integration
- Real-time Compatibility Checker
- Advanced Filtering & Search
- REST API Version
- Docker Deployment
- Email Notifications
- JWT Authentication
- Order Invoice Generation (PDF)

---

## 👨‍💻 Author

Abhijith Anil  
Full Stack Developer | System Builder | Software Engineer

---

## 📄 License

This project is open-source and available under the MIT License.
