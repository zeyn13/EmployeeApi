# Employee API (.NET 8 Web API)

This project is a simple CRUD-based Web API built using **.NET 8**, **ASP.NET Core**, and **Entity Framework Core (InMemory Database)**.  
It was created for a technical assignment and includes complete API documentation via Swagger.

---

## Technologies Used
- .NET 8  
- ASP.NET Core Web API  
- Entity Framework Core (EF Core)  
- EF Core InMemory Provider  
- C#  

---

## Project Structure

```
EmployeeApi
├── Controllers
│   └── EmployeesController.cs
├── Data
│   └── AppDbContext.cs
├── Models
│   └── Employee.cs
├── Program.cs
├── appsettings.json
└── EmployeeApi.csproj
```

---

## Employee Entity

```csharp
public class Employee
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime DateOfBirth { get; set; }
    public string EducationLevel { get; set; }

    // Automatically calculated age
    public int Age => DateTime.Now.Year - DateOfBirth.Year;
}
```

**The `Age` property is read-only and is automatically calculated from the `DateOfBirth` value.**

---

## InMemory Database Configuration

Configured inside **Program.cs**:

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseInMemoryDatabase("EmployeeDb"));
```

---

## ▶️ How to Run the Project

### 1️ Install .NET 8 SDK  
Download: https://dotnet.microsoft.com/download/dotnet/8.0

### 2 Restore dependencies
```sh
dotnet restore
```

### 3️ Run the API
```sh
dotnet run
```

### 4️ Open Swagger UI  
http://localhost:5157/swagger

Swagger provides full API documentation and request testing.

---

## API Endpoints

### ➤ GET /api/employees  
Returns all employees including calculated age.

### ➤ GET /api/employees/{id}  
Returns a single employee by ID.

### ➤ POST /api/employees  
Creates a new employee.

Example JSON:
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "dateOfBirth": "1990-01-01",
  "educationLevel": "Bachelor"
}
```

### ➤ PUT /api/employees/{id}  
Updates an existing employee.

### ➤ DELETE /api/employees/{id}  
Deletes an employee by ID.

---

**Project is fully functional with CRUD operations and documented via Swagger.**
