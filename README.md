# 🔐 Simple Authentication System – ASP.NET Core MVC (.NET 8)

A beginner-friendly authentication and authorization system built with **ASP.NET Core MVC**, **Entity Framework Core**, and **Identity**.  
This project demonstrates how to implement **user registration, login, logout**, and **role-based access** using **Visual Studio 2022** and **SQL Server LocalDB**.

---

## 🚀 Features

- 👤 User Registration and Login  
- 🔑 Role-Based Access (Admin / User)  
- 🧱 Built with ASP.NET Core 8 MVC  
- 💾 Database integration using Entity Framework Core  
- ⚙️ Identity-based authentication and authorization  
- 🎨 Responsive Razor Views with Bootstrap  
- 🧩 Extendable and clean architecture  

---

## 🧰 Tech Stack

- **Frontend:** Razor Pages (HTML, CSS, Bootstrap)  
- **Backend:** ASP.NET Core MVC  
- **Database:** SQL Server LocalDB  
- **ORM:** Entity Framework Core  
- **Authentication:** ASP.NET Core Identity  
- **IDE:** Visual Studio 2022  

---

## 🏗️ Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/AuthDemoApp.git
cd AuthDemoApp
2. Open in Visual Studio 2022

Open AuthDemoApp.sln

Build the solution (Ctrl + Shift + B)

3. Update Database

Open Package Manager Console and run:

Add-Migration InitialCreate
Update-Database

4. Run the Project

Press F5 or click Run in Visual Studio.
Navigate to https://localhost:5001.

👥 Default Roles and Admin User

The application automatically creates roles and a default admin account.

Role	Email	Password
Admin	admin@test.com
	Admin@123

Use this account to log in and access the Admin Dashboard (/Admin).

📁 Folder Structure
AuthDemoApp/
│
├── Areas/
│   └── Identity/        # Identity Pages (Login, Register, etc.)
│
├── Controllers/
│   ├── AdminController.cs
│   ├── DashboardController.cs
│   └── HomeController.cs
│
├── Data/
│   └── ApplicationDbContext.cs
│
├── Views/
│   ├── Admin/
│   ├── Dashboard/
│   └── Shared/
│
├── appsettings.json
└── Program.cs

🧠 Learning Objectives

Understand ASP.NET Core MVC architecture

Learn to use Entity Framework Core for data persistence

Implement secure authentication using ASP.NET Core Identity

Manage users and roles in an MVC application

Practice real-world web app deployment structure


💬 Author

Mohd Shariq Ali Khan
📧 sharqiqkhan435@gmail.com
🌐 https://github.com/shariqkhan74
