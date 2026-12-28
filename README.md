# lab10_PMS_API

ASP.NET Core Web API for Product Management System (Lab 10), structured in standard Visual Studio solution format.

## Structure

```text
lab10_PMS_API.sln
.gitignore
lab10_PMS_API/
  Controllers/
    ProductsController.cs
    WeatherForecastController.cs
  Data/
    AppDbContext.cs
  Models/
    Product.cs
  Properties/
    launchSettings.json
  appsettings.json
  appsettings.Development.json
  lab10_PMS_API.csproj
  lab10_PMS_API.http
  Program.cs
  WeatherForecast.cs
```

## Fixes Applied

1. **Target Framework & Packages (`lab10_PMS_API.csproj`)**: Updated from `net10.0` (unsupported by installed SDK `9.0.201`) to `net9.0` with compatible EF Core `9.0.2`, OpenAPI `9.0.2`, and Swashbuckle `7.3.1`.
2. **Model Validation on Upload (`Models/Product.cs`)**: Added `[ValidateNever]` to `Product.Image` so `POST`/`PUT` multipart/form-data requests sending `photo` do not fail with `400 Bad Request: The Image field is required.` while preserving `[Required]` for EF Core.
3. **Static Files Middleware (`Program.cs`)**: Added `app.UseStaticFiles();` so uploaded images under `/uploads/...` are served properly.
4. **File Cleanup Safety (`Controllers/ProductsController.cs`)**: Updated `CreateProduct`, `UpdateProduct`, and `DeleteProduct` so image files are only deleted after `SaveChangesAsync()` succeeds (and rolled back if saving fails).
5. **LocalDB SSL Setting (`appsettings.json`)**: Changed `Trust Server Certificate=False` to `Trust Server Certificate=True` for LocalDB development connections.
6. **Swagger Launch Profile (`Properties/launchSettings.json`)**: Enabled `launchBrowser` and set `launchUrl` to `swagger` for Visual Studio F5 debugging.
7. **Visual Studio Format**: Added `lab10_PMS_API.sln` and `.gitignore`.

## How to Run in Visual Studio

1. Open `lab10_PMS_API.sln` in Visual Studio.
2. Restore NuGet packages (automatic on open/build).
3. In **Package Manager Console**, run:
   ```powershell
   Add-Migration InitialCreate
   Update-Database
   ```
4. Press **F5** to start the API and open Swagger UI (`/swagger`).
