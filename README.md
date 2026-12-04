# Tradeguard

An ASP.NET Core MVC marketplace prototype. Users publish listings, save favourites, make proposals and exchange messages. Administrators validate listings and handle reports. The project also tracks purchases and user feedback.

## How it fits together

Razor views provide the interface, ASP.NET Core Identity handles sign-in, EF Core persists data in SQL Server and SignalR supports real-time interactions. The application is in `Tradeguard2/`.

## Build and run

Use the .NET 8 SDK and local SQL Server. Set the database connection and sensitive settings through environment variables or .NET user secrets.

```sh
dotnet restore Tradeguard2.sln
dotnet build Tradeguard2.sln
dotnet run --project Tradeguard2
```

Tradeguard is an academic prototype. A technical and security review would be needed before deployment with real users or data.
