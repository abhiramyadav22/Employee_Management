# Employee Management System

## Project Overview
The Employee Management System is a simple, beginner-friendly RESTful Web API built to manage employee records. It demonstrates core backend concepts including CRUD (Create, Read, Update, Delete) operations, database interactions, and API routing.

This project is built to serve as proof of work for learning the fundamentals of ASP.NET Core 8 Web API and Entity Framework Core.

## Technologies Used
- **C#** 
- **ASP.NET Core 8 Web API**
- **Entity Framework Core (EF Core)** - Code First approach
- **SQL Server LocalDB** - Database
- **Swagger UI** - For API documentation and testing

## Features
- **Add Employee:** Create a new employee record.
- **Get All Employees:** Retrieve a list of all employees in the database.
- **Get Employee By ID:** Fetch a specific employee's details using their unique ID.
- **Update Employee:** Modify an existing employee's information.
- **Delete Employee:** Remove an employee record from the database.

## Folder Structure
```text
EmployeeManagementSystem
├── Controllers/
│   └── EmployeesController.cs    # Handles HTTP requests and API endpoints
├── Models/
│   └── Employee.cs               # Entity class with data validation rules
├── Data/
│   └── AppDbContext.cs           # EF Core database context
├── Program.cs                    # Application configuration and dependency injection
├── appsettings.json              # Configuration settings including the database connection string
├── README.md                     # Project documentation
└── .gitignore                    # Specifies intentionally untracked files to ignore
```

## How to Run the Project

### Prerequisites
- [Visual Studio 2022](https://visualstudio.microsoft.com/) (with ASP.NET and web development workload)
- [.NET 8.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

### Database Setup Steps
To create the SQL Server LocalDB database using EF Core Code First, follow these steps:
1. Open the project in Visual Studio 2022.
2. Go to `Tools` > `NuGet Package Manager` > `Package Manager Console`.
3. Run the following command to create the migration files:
   ```powershell
   Add-Migration InitialCreate
   ```
4. Run the following command to apply the migration and create the database:
   ```powershell
   Update-Database
   ```

*(Alternatively, via the .NET CLI in the project folder)*:
```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

### Running the API
1. Press `F5` or click the **Start** button in Visual Studio to launch the application.
2. The browser will automatically open the Swagger UI page at `https://localhost:<port>/swagger`.

## API Endpoints
| HTTP Method | Endpoint | Description | Status Codes |
|-------------|----------|-------------|--------------|
| GET | `/api/Employees` | Gets all employees | 200 OK |
| GET | `/api/Employees/{id}` | Gets a specific employee | 200 OK, 404 Not Found |
| POST | `/api/Employees` | Creates a new employee | 201 Created, 400 Bad Request |
| PUT | `/api/Employees/{id}` | Updates an existing employee | 204 No Content, 400 Bad Request, 404 Not Found |
| DELETE | `/api/Employees/{id}` | Deletes an employee | 204 No Content, 404 Not Found |

## Example Screenshot Placeholders
*(You can replace these with actual screenshots later)*
- `[Screenshot of Swagger UI showing all endpoints]`
- `[Screenshot of a successful GET request returning JSON data]`
- `[Screenshot of the SQL Server database showing the Employees table]`

## Brief Explanation
When the API receives a request, the `EmployeesController` processes it and uses the `AppDbContext` to interact with the database. Entity Framework Core automatically translates C# LINQ queries into SQL commands. The `Employee` model enforces required fields like `FullName` and `Email` using Data Annotations, ensuring bad data cannot be saved to the database.
