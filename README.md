# Company Management System API (Database First)

ASP.NET Core Web API on .NET 9, EF Core 9 (Database First), SQL Server, JWT Bearer authentication, role-based authorization (Admin / User).

## Setup
1. Open `CompanyManagementAPI.sln` in Visual Studio and restore NuGet packages (right click the solution, Restore NuGet Packages).
2. Connection string: `CompanyManagementAPI/appsettings.json` > `ConnectionStrings:DefaultConnection` (default: LocalDB, database `CompanyDB`). Use `Server=.;Database=CompanyDB;Trusted_Connection=True;TrustServerCertificate=True;` for a full SQL Server instance.
3. Database: the SQL script is `CompanyManagementAPI/Database/CompanyDB.sql` (schema, constraints and sample data). The database is the source of truth, there are no EF migrations.
   - Automatic: on startup, if `CompanyDB` does not exist, the API runs this script once.
   - Manual: open the script in SSMS or Visual Studio (SQL Server Object Explorer > New Query), then execute it.
4. Press F5. Swagger opens at `/swagger` (http://localhost:5057).

## Database First scaffolding
The classes in `Models` follow the output of:

    Scaffold-DbContext "Server=(localdb)\MSSQLLocalDB;Database=CompanyDB;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -Context CompanyContext -Force

Run it after the database exists to regenerate the models. If it adds an `OnConfiguring` method, delete it because the context is registered with `AddDbContext` in `Program.cs`.

## Test users (development only, created by the SQL script)
| Username | Password | Role |
|----------|----------|------|
| admin | Admin@123 | Admin |
| user | User@123 | User |

Passwords are stored as ASP.NET Core PasswordHasher hashes, never as plain text.

## Get a JWT
1. `POST /api/auth/login` with `{ "username": "admin", "password": "Admin@123" }`.
2. Copy `token` from the response.
3. Send it as `Authorization: Bearer {token}`. In Swagger click Authorize and paste the token only.

## JWT configuration
`appsettings.json` > `Jwt` (`Issuer`, `Audience`, `Key`, `ExpiryMinutes`). The key in the repository is a development placeholder. For real use, override it with user secrets or the `Jwt__Key` environment variable.

## Authorization
- Anonymous: `POST /api/auth/login` only (other endpoints return 401).
- User: read only (GET). Create, update and delete return 403.
- Admin: full access.
- A department that still has employees cannot be deleted (400).

## Postman
Import `CompanyManagementAPI.postman_collection.json` and `CompanyManagementAPI.postman_environment.json`, select the environment, and run the collection in order.
