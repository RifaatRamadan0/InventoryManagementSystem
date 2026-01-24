# InventoryManagementSystem
A modern desktop application built with **C# (.NET Framework 4.8)** and **SQL Server**, designed for small and medium businesses to manage **sales, inventory, suppliers, and analytics**.  
Follows a clean **3-Tier Architecture (UI • BLL • DAL)** with **stored procedures** ensuring security, scalability, and performance.

## Video Demo
[https://youtu.be/ERwsPhN9V6A](https://www.youtube.com/watch?v=ERwsPhN9V6A)

## 📌 Features
  - 🔐 Login System with secure hashed passwords (SHA-256)
  - 👥 Role-Based Access: Admin and Cashier
  - 📦 Products & Categories Management
  - 🗂️ Categories Section to organize products and filter by group
  - 🧾 Sales Module with real-time transaction tracking
  - 📈 Dashboard KPIs & Charts
    - Total Sales, Revenue, Refunds
    - Filter by Day, Month, Year, Custom Range..
  - 📊 Charting for Sales Overview, Category Breakdown
  - 👤 Account Section for profile management, password change, and session security
  - 🧮 Inventory Stock Tracking
  - 🚚 Suppliers Management with contact info, supply history, and linked products
  - 🧍‍♂️ Users Management with password reset and permissions
  - 🔄 Refund Handling and stock update
  - ✅ Stored Procedures for all complex operations
  - 🔗 3-Tier Architecture (UI, BLL, DAL)

## 🖥️ Project Screenshots
### 📊 IMS Dashboard Overview
![IMS Dashboard](Screenshots/Dashboard.png)

### 🛍️ Product Management
![IMS Products](Screenshots/Products.png)

### 🗂️ Category Management
![IMS Category](Screenshots/Categories.png)

### 🚚 Supplier Management
![IMS Supplier](Screenshots/Suppliers.png)

### 🧾 Sales Interface
![IMS Sales](Screenshots/Sales.png)

### 📂 Reports
![IMS Reports](Screenshots/Reports.png)

## 👥 Account & User Management
![IMS User](Screenshots/Users.png)

## ⚙️ Tech Stack
- **Language:** C#  
- **Framework:** .NET Framework 4.8 (WinForms)  
- **Database:** SQL Server  
- **Architecture:** 3-Tier (Presentation, Business Logic, Data Access)  
- **Security:** PBKDF2 password hashing (HMAC-SHA256) with per-password salt, Role-Based Access (Admin/Cashier)  
- **Data Access:** ADO.NET, Stored Procedures, Triggers  
