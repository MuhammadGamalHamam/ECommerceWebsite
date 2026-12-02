# ECommerceWebsite

> An e-commerce website - an Angular admin panel and a customer store with a local cart, backed by an ASP.NET Web API - built with Angular 10 and .NET Framework 4.7.2.

![Angular](https://img.shields.io/badge/Angular-10-DD0031)
![ASP.NET](https://img.shields.io/badge/ASP.NET-Web_API-512BD4)
![Entity Framework](https://img.shields.io/badge/Entity_Framework-6.4.4-512BD4)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

An e-commerce website in three parts: an **Admin** Angular app for logging in and managing products, a **User** Angular app for browsing products with a local cart, and a **Project API** ASP.NET Web API back-end. All three parts point at `http://localhost:9299`.

## Features

- **Admin app** (`Admin/`, Angular app "admin"): login page, products list with Details / Update / Delete dialogs, guarded by `AuthorizeUserGuard` (`Login`, `Product`, `''` → `/Admin/Product`); Light Bootstrap Dashboard template embedded in assets
- **User app** (`User/`, Angular app "project"): home page loading all products via `getAllProducts()`, product cart reading/writing the `PrdsToCart` key in `localStorage` with price/quantity totals and a 20% discount, checkout dialog (`Home`, `''` → `/Home`, lazy `Product` module with `Cart`)
- **API** (`Project API/`, `FirstWebAPI.Web`): `ProductsController` with full CRUD (GetProducts, GetProduct, Put, Post, Delete), `EmployeeController` (one GET returning all employees), `AccountController` (registration only); login is the OAuth `/token` endpoint in `Startup.cs`

## Tech stack

| Layer | Technology |
|---|---|
| Admin front-end | Angular 10.2.1 (`@angular/core ~10.2.1`, CLI `^10.2.0`), Angular Material/CDK 9.2.4, hammerjs 2.0.8, RxJS 6.6.3, TypeScript 4.0.3 |
| User front-end | Angular 10.2.1, Angular Material/CDK 9.2.3, RxJS 6.6.3, TypeScript 4.0.3 |
| API | ASP.NET Web API 5.2.7 on .NET Framework 4.7.2, Entity Framework 6.4.4, ASP.NET Identity 2.2.3, Autofac 6.0.0, OWIN 4.1.1, Newtonsoft.Json 12.0.3 |
| Database | SQL Server (database `CompanyAPI`), Code First via `CompanyContext` (`IdentityDbContext`) |

## Getting started

Three parts, all pointed at `http://localhost:9299`:

```bash
git clone https://github.com/MuhammadGamalHamam/ECommerceWebsite.git
cd ECommerceWebsite
# API: open "Project API/FirstWebAPI.sln" in Visual Studio and run it (IIS Express, port 9299)
# Admin: cd Admin && npm install && ng serve
# User:  cd User  && npm install && ng serve
```

## Project structure

```
Admin/            # Angular admin app ("admin") - login + product management
User/             # Angular customer app ("project") - home + local cart
Project API/      # FirstWebAPI.Web - ASP.NET Web API (.NET Framework 4.7.2)
  FirstWebAPI.sln
  Controllers/    # ProductsController, EmployeeController, AccountController
  Data/           # CompanyContext, Employee/Department entities
  Models/         # ViewModels
  Services/       # DepartmentServices, EmployeeServices, ICompanyServices
  Migrations/     # Configuration.cs only - no actual migration files
  Web.config      # Connection string CompanyCS
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
