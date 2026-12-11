# EGYmotor

A web application for car services in Egypt, built solo as a college project. Users can create an account, request a technician for their car, attach a photo of the problem, track their requests, and pay for the service — while an admin manages users, requests, feedback, and payments from a dashboard.

## Features

- **Accounts** — user registration and login with BCrypt-hashed passwords and session-based authentication.
- **Technician requests** — submit a service request with an image upload, view your own requests, and delete them.
- **Payments** — create payments and view your payment history.
- **Feedback** — leave feedback and manage your own entries.
- **Admin dashboard** — separate admin login, view all users and requests, manage feedback, review all payments, and track monthly profits.

## Tech Stack

- **ASP.NET Core 8 MVC** (C#)
- **Entity Framework Core 8** with **SQL Server**
- **BCrypt.Net** for password hashing
- Razor views with session state

## Project Structure

```
EGYmotor/
├── Controllers/   # Admin, Login, Payment, Feedback, RequestTechnician, Services, Home
├── Models/        # Register, Request, Payment, Feedback, Admin, MonthlyProfit
├── Views/         # Razor views per controller
├── Data/          # EF Core DbContext
└── Migrations/    # EF Core migrations
```

## Getting Started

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

## Author

**Mohamed Samy** — [github.com/mohamed-samy7](https://github.com/mohamed-samy7)
