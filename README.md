<div align="center">

# 🚗 EGYmotor
### **Car Services Web Application**
**Request a technician for your car, track your request, and pay online — built solo as a college project**

<p align="center">
  <img src="https://img.shields.io/badge/ASP.NET_Core_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="ASP.NET Core 8" />
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
</p>

---

</div>

## 📌 About
EGYmotor is a web application for car services in Egypt. Users create an account, request a technician for their car, attach a photo of the problem, track their requests, and pay for the service — while an admin manages users, requests, feedback, and payments from a dashboard.

## ✨ Features
- **Accounts** — user registration and login with BCrypt-hashed passwords and session-based authentication.
- **Technician requests** — submit a service request with an image upload, view your own requests, and delete them.
- **Payments** — create payments and view your payment history.
- **Feedback** — leave feedback and manage your own entries.
- **Admin dashboard** — separate admin login, view all users and requests, manage feedback, review all payments, and track monthly profits.

## 🛠️ Tech Stack

<div align="center">

| Layer | Technologies |
| :--- | :--- |
| **Backend** | ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core_8_MVC-512BD4?style=flat-square&logo=dotnet&logoColor=white) |
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) Razor Views |
| **Database** | ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) Entity Framework Core 8 |
| **Security** | BCrypt.Net password hashing · Session-based authentication |

</div>

## 📁 Project Structure

```
EGYmotor/
├── Controllers/   # Admin, Login, Payment, Feedback, RequestTechnician, Services, Home
├── Models/        # Register, Request, Payment, Feedback, Admin, MonthlyProfit
├── Views/         # Razor views per controller
├── Data/          # EF Core DbContext
└── Migrations/    # EF Core migrations
```

## 🚀 Getting Started

1. Clone the repository.
2. Set the `EGYmotorContext` connection string in `EGYmotor/appsettings.json` to your SQL Server instance.
3. Apply the database migrations:

   ```bash
   cd EGYmotor
   dotnet ef database update
   ```

4. Run the app:

   ```bash
   dotnet run
   ```

---

<div align="center">

**Mohamed Samy** — [github.com/mhmd-samy](https://github.com/mhmd-samy)

</div>
