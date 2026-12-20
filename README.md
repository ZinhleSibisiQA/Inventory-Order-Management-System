Inventory & Order Management System

Status: In Progress

1. Project Overview

The Inventory & Order Management System is a web application developed using C# and ASP.NET Core. It aims to help small businesses manage their products, monitor stock levels, process customer orders, and track sales.

The application addresses common inventory management challenges, including inaccurate stock records, overselling, and difficulties tracking customer orders.

2. Problem Statement

Many small businesses rely on manual records or spreadsheets to manage inventory. This can result in:

Incorrect stock quantities.

Selling products that are out of stock.

Poor order tracking.

Difficulty identifying low-stock products.

Inaccurate sales records.

This application aims to provide a centralised system for managing inventory and customer orders.


3. Project Objectives

Develop a user-friendly inventory management application.

Implement product management functionality.

Track available stock quantities.

Manage customer orders.

Automatically identify low-stock products.

Generate basic sales reports.

Practise software development and quality assurance.

4. Planned Features

User registration and authentication.

Add, view, update, and delete products.

Product search and filtering.

Stock quantity management.

Low-stock notifications.

Customer order management.

Order status tracking.

Sales reporting.

5. Technologies

Technology

Purpose

C#

Programming language

ASP.NET Core Web API

Backend development

HTML, CSS, JavaScript

Frontend development

SQL Server

Database

Entity Framework Core

Database operations

NUnit

Unit and API testing

Playwright for .NET

UI automation

Git and GitHub

Version control

GitHub Actions

CI/CD

6. Quality Assurance & Testing

Testing will be performed throughout development.

Planned testing activities:

Functional testing.

Unit testing.

API testing.

Integration testing.

Database testing.

Positive and negative testing.

UI automation testing.

Regression testing.

Bug reporting and documentation.

7. Project Structure

The project will be organised into separate application and testing components to support maintainability and testability.

See the project directory structure in the repository documentation.

8. Getting Started

Prerequisites:

.NET SDK.

SQL Server.

Visual Studio Code or Visual Studio.

Git.

Installation and execution instructions will be added as development progresses.

9. Running Tests

Automated tests will be executed using NUnit and Playwright.

Test execution instructions will be documented once the test projects are implemented.

10. Future Improvements

Dashboard analytics.

Exportable sales reports.

Improved inventory notifications.

Deployment to a cloud platform.

11. Author

Developed as a portfolio project to demonstrate C# development, database management, API development, and software testing skills.

Project focus: Software Development | Quality Assurance | Test Automation


inventory-order-management-dotnet/
│
├── src/
│   ├── Inventory.Api/
│   │   ├── Controllers/
│   │   ├── Models/
│   │   ├── DTOs/
│   │   ├── Services/
│   │   ├── Data/
│   │   └── Program.cs
│   │
│   └── Inventory.Web/
│       ├── css/
│       ├── js/
│       └── pages/
│
├── tests/
│   ├── Inventory.UnitTests/
│   ├── Inventory.ApiTests/
│   └── Inventory.UITests/
│
├── docs/
│   ├── requirements.md
│   ├── test-plan.md
│   ├── test-cases.md
│   └── bug-reports.md
│
├── .github/
│   └── workflows/
│       └── dotnet.yml
│
├── .gitignore
├── README.md
└── InventoryManagement.sln