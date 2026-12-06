# COVID-19 Vaccination & Contact Tracing Platform

A client–server desktop system in C# for registering users, booking COVID-19 vaccinations and reporting quarantine. Clients and server talk over TCP sockets, and the server stores data in SQL Server.

> Final project from the C# and SQL Server course at **Mikrosam Academy**, Prilep.

## Features

- **Registration and login** for users
- **Vaccination sign-up** with appointment booking, including reminders for the second dose
- **Quarantine reporting**: confirm an infection and notify close contacts to quarantine
- **Server-side storage** of users and records in SQL Server

## How it works

The solution has three parts:

| Project | Role |
|---|---|
| `Proekt` | Windows Forms **client**: login, registration, vaccination (`PrijavaVakcina`) and quarantine (`PrijavaKarantin`) forms |
| `ServerProekt` | Console **server**: listens on TCP port 8085, handles client requests and reads/writes the database |
| `ServerAplikacija` | Windows Forms **server UI** |

Messages are sent as plain text over `TcpClient` / `TcpListener` on `localhost:8085`, so everything runs on one machine or a local network.

## Tech stack

C#, .NET Framework, Windows Forms, TCP sockets, Microsoft SQL Server (ADO.NET).

## Running it

Requires Windows, Visual Studio and SQL Server.

1. Clone the repo:
   ```bash
   git clone https://github.com/petarpetreski24/COVID-19-Platform.git
   ```
2. Create a SQL Server database and set the connection string in the server projects (`ServerProekt`, `ServerAplikacija`).
3. Open `ServerProekt/ServerProekt.sln` and start the server.
4. Open `Proekt/Proekt.sln` and start the client.

## Project structure

```
Proekt/             # client application
ServerProekt/       # TCP server and database access
ServerAplikacija/   # server UI
```
