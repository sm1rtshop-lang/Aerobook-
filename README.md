# AeroBook – Flight Reservation System

**Course:** CS312 – Modern Development Tools  
**Project:** AeroBook – Flight Reservation System  
**Platform:** Windows Desktop  
**Language:** C#  
**Framework:** .NET 8 Windows Forms

AeroBook is a Windows desktop flight reservation application. It provides flight search, seat selection, passenger and payment details, booking management, database reports, and an optional live TCP server that synchronizes seat availability between connected clients.

## 1. Problem Definition and Requirements

### Project Description
AeroBook provides a desktop interface for searching available flights, selecting seats, entering passenger information, recording payment details, and managing reservations. It also supports a multi-client mode in which connected application instances share live seat updates through a TCP server.

### Problem Definition
Managing flight reservations requires keeping flight, passenger, booking, payment, and seat information organized. When multiple users attempt to reserve seats at the same time, the application must prevent the same seat from being assigned more than once and keep connected clients informed about changes.

### Project Objectives
- Provide a graphical desktop application for flight reservations.
- Allow users to search flights and select available seats.
- Store passenger, booking, and payment information in SQL Server.
- Support creating, viewing, editing, and deleting booking records.
- Provide database summaries and booking reports.
- Synchronize seat availability between multiple clients through TCP.
- Keep the user interface responsive during network and background operations.
- Handle connection failures and invalid operations with user-facing error messages.

### Target Users and Main Actors
- **Passenger / Application User:** signs in or creates an account, searches flights, selects seats, and completes booking steps.
- **Booking / Database Operator:** uses the database management window to review, search, edit, and delete booking records and view reports.
- **Server Operator:** starts and stops the TCP server, monitors connected clients, sends announcements or chat messages, and runs the stress test.
- **Connected Client:** an AeroBook application instance connected to the server to receive live seat updates and use network features.

### Main Functional Requirements
- User login and registration.
- Flight search by origin and destination.
- Departure and return date selection and validation.
- Display of flight information and seat availability.
- Passenger information and payment steps.
- Booking confirmation and booking reference generation.
- Database booking search, filtering, editing, and deletion.
- Database reports and statistics.
- Boarding-pass image export and CSV index generation.
- Optional TCP connection to a central server.
- Live seat synchronization, booking/cancellation requests, chat, and announcements.
- Server-side protection against simultaneous duplicate seat bookings.

## 2. Main Project Modules and Features

| Module | Description |
|---|---|
| `WinFormsApp2/` | Main AeroBook Windows Forms client application. |
| `AeroBook.Server/` | Separate Windows Forms application used to operate the TCP server. |
| `Shared/Protocol.cs` | Shared text-based protocol used by the client and server. |
| Flight Search and Booking | Flight selection, seat map, passenger details, and payment workflow. |
| Database Management | Booking records, search/filtering, editing, deletion, and report views. |
| Dashboard | Booking overview and visual statistics. |
| Live Server | Client connection interface, live seat updates, chat, and announcements. |
| Boarding Pass Export | Exports boarding passes as PNG images and creates an `index.csv` file. |
| Server Stress Test | Simulates multiple clients attempting seat reservations concurrently. |

## 3. Technologies Used

- **C#** – application and server programming language.
- **.NET 8** – application framework.
- **Windows Forms** – graphical user interface.
- **Visual Studio 2022** – recommended IDE.
- **SQL Server LocalDB** – local relational database.
- **Microsoft.Data.SqlClient 5.2.2** – ADO.NET SQL Server connectivity.
- **TCP (`TcpListener` / `TcpClient`)** – client-server communication.
- **GDI+ (`System.Drawing`)** – custom graphics, seat map, charts, and boarding-pass rendering.
- **Tasks, async/await, Thread, Parallel.ForEach** – asynchronous and multithreaded operations.
- **CancellationToken / CancellationTokenSource** – cancellation of supported background operations.
- **IProgress<T> / Progress<T>** – reporting background task progress to the interface.

## 4. Build and Run Instructions

### Prerequisites
- Windows operating system.
- Visual Studio 2022 with the **.NET desktop development** workload.
- .NET 8 SDK.
- SQL Server LocalDB (`MSSQLLocalDB`).
- Internet connection for the first NuGet package restore, if the package is not already cached.

### Open and Build
1. Download or clone this repository.
2. Open `AeroBook.sln` in Visual Studio 2022.
3. Allow Visual Studio to restore NuGet packages.
4. Select **Build → Build Solution**.
5. Confirm that both `WinFormsApp2` and `AeroBook.Server` build successfully.

### Run Both Applications
1. In Solution Explorer, right-click the solution and select **Configure Startup Projects**.
2. Select **Multiple startup projects**.
3. Set both `AeroBook.Server` and `WinFormsApp2` to **Start**.
4. Press **F5**.
5. In the server window, click **Start**. The default TCP port is `5050`.
6. In the AeroBook client, log in or register an account.
7. Open **Live server**, enter the server address and port if required, and click **Connect**.

### Run More Than One Client
To test live synchronization, start another instance of `WinFormsApp2`:
- In Visual Studio, right-click `WinFormsApp2` and choose **Debug → Start New Instance**; or
- Run the built client executable again.

Connect both clients to the same server. For clients on different computers, use the server computer's LAN IP address and ensure Windows Firewall permits the server application through the network.

## 5. Database Setup Instructions

### Database Configuration
The application uses SQL Server LocalDB with the following configuration, defined in `WinFormsApp2/AeroDb.cs`:

- **SQL Server instance:** `(localdb)\MSSQLLocalDB`
- **Database name:** `AeroBookDb`
- **Authentication:** Windows Integrated Security
- **Connection encryption setting:** `Encrypt=False`
- **Connection timeout:** 15 seconds

### Automatic Database Creation
On application startup, AeroBook calls `AeroDb.TryEnsureCreated()`. If the database does not exist, the application creates `AeroBookDb`, creates the required tables and indexes, and inserts sample flight data when the flights table is empty.

The database creation SQL is defined in `WinFormsApp2/AeroDbScript.cs` and executed through ADO.NET. The project ZIP does not contain a separate standalone `.sql` setup file; the setup script is included in the C# source code.

### Database Tables
| Table | Purpose |
|---|---|
| `Flights` | Flight number, origin, destination, departure time, and price. |
| `Passengers` | Passenger name, passport number, phone, and optional email. |
| `Bookings` | Booking reference, flight, seat, passenger, departure date, and price. |
| `Payments` | Payment method, optional details, amount, and payment status. |

The database defines primary keys, foreign keys, unique constraints, and check constraints. In particular, a unique constraint on `(FlightNo, SeatRow, SeatCol)` prevents the same seat on a flight from being inserted twice.

### Database Operations
Database access is implemented in `WinFormsApp2/AeroDb.cs` using `Microsoft.Data.SqlClient` and ADO.NET. The implementation includes:
- Reading flight and booking data.
- Parameterized SQL commands for user-provided values.
- Creating bookings and associating passenger and payment records.
- Updating and deleting booking records.
- Searching and filtering booking data.
- Database summary methods, including booking counts, revenue, average ticket value, unpaid bookings, and busiest flights.
- A transaction for the passenger, booking, and payment creation workflow. If a step fails, the transaction is rolled back.

### Troubleshooting Database Setup
If the database connection fails:
1. Confirm that SQL Server LocalDB is installed.
2. Confirm that the `(localdb)\MSSQLLocalDB` instance is available.
3. Run the application using a Windows account with permission to access LocalDB.
4. Check the error message displayed by the application.

## 6. TCP Server Startup Instructions

1. Run the `AeroBook.Server` project.
2. In the server window, enter or keep the required port (default `5050`).
3. Click **Start**.
4. Confirm that the server status indicates it is listening.
5. Keep the server application running while clients are connected.

The server uses `TcpListener` and accepts multiple client connections. Its main implementation is in `AeroBook.Server/Core/AeroServer.cs`; the server user interface is in `AeroBook.Server/ServerForm.cs`.

The server operator can monitor connected clients, send announcements, communicate through server chat, disconnect a client, and run the stress test.

## 7. Client Connection Instructions

1. Start the AeroBook client (`WinFormsApp2`).
2. Sign in or register.
3. Open **Live server** from the application interface.
4. Enter the server host/IP address and port.
5. Click **Connect**.
6. When connected, select a flight to receive its current seat state from the server.

### Network Address and Port Configuration
- **Default TCP port:** `5050`, defined by `Protocol.DefaultPort` in `Shared/Protocol.cs`.
- **Same computer:** use `127.0.0.1` or `localhost` as the host.
- **Another computer on the same LAN/Wi-Fi:** use the LAN IPv4 address displayed by the server window.
- Ensure that the server computer's firewall allows inbound TCP traffic on the selected port.
- If the port is changed in the server window, clients must use the same port.

The shared protocol is defined in `Shared/Protocol.cs`. Messages are text lines separated by the `|` character. The protocol includes commands such as `HELLO`, `WATCH`, `BOOK`, `CANCEL`, `CHAT`, and `PING`, and server responses such as `WELCOME`, `SEATS`, `SEAT`, `RESULT`, `ONLINE`, `NOTICE`, and `PONG`.

## 8. Multithreading and Asynchronous Programming

AeroBook uses asynchronous and multithreaded programming to keep the Windows Forms interface responsive while performing network, export, and stress-test operations.

### Client
- `AeroClient.ConnectAsync` performs asynchronous connection setup.
- A dedicated background `Thread` runs the socket receive loop.
- `async`/`await` is used for network requests and reconnection operations.
- A heartbeat sends `PING` messages every 5 seconds. The connection is treated as inactive after 15 seconds without a message.
- Automatic reconnection is attempted after an unexpected connection loss.
- `SynchronizationContext.Post` is used to dispatch client events back to the UI thread.

### Server
- `AeroServer` uses `TcpListener` to accept incoming TCP clients.
- Each client session is handled asynchronously in its own task.
- A watchdog checks inactive client sessions.
- `lock` protects shared seat state and critical booking operations.
- `SemaphoreSlim` serializes asynchronous writes to a client socket.
- Server UI updates are marshalled through `InvokeRequired` and `BeginInvoke`.

### Export and Stress Test
- Boarding-pass export runs in the background using `Task.Run` and `Parallel.ForEach`.
- `Interlocked` and `lock` protect shared progress counters and output data.
- `IProgress<T>` / `Progress<T>` report progress to the UI.
- `CancellationToken` supports cancellation of the export and stress test.
- The server stress test creates multiple simulated clients to test concurrent booking attempts.

## 9. Network Application Features

The TCP client-server functionality is integrated with the booking application:

- **Live seat synchronization:** clients receive the current seat map and updates when seats are booked or cancelled.
- **Server-confirmed booking:** when connected, a booking request is sent to the server and confirmed or rejected before the client completes the booking.
- **Duplicate-seat protection:** the server protects seat booking operations with a lock, so simultaneous requests for the same seat are processed safely.
- **Live chat:** connected clients can exchange chat messages.
- **Announcements:** the server operator can broadcast announcements to connected clients.
- **Online client list:** clients can see the connected-user list.
- **Heartbeat and reconnection:** the client detects connection loss and attempts to reconnect.
- **Offline operation:** the client can still be used without the TCP server; live synchronization features require a server connection.

## 10. Reports, Statistics, and Export

The application includes a dashboard with visual booking/seat statistics. The database management area provides report information such as booking count, flight count, paid revenue, average ticket value, unpaid bookings, and busiest flights.

The boarding-pass export feature generates a PNG boarding-pass image for each exported booking and an `index.csv` file in the selected output folder. Export progress is displayed in the application, and the operation supports cancellation.

## 11. Exception Handling and Reliability

- Database operations use `try`/`catch` handling for SQL errors and display database error messages in the interface.
- SQL values supplied by users are passed through parameters rather than concatenated into SQL statements.
- Database transactions roll back the passenger/booking/payment workflow if a database step fails.
- Duplicate seat reservations are detected and reported.
- Network connection failures and unexpected disconnections are handled by the client connection logic.
- The client can continue in offline mode when the server is unavailable.
- Server and client socket operations handle disconnects and communication failures.

## 12. Important Source Files

| File | Responsibility |
|---|---|
| `AeroBook.sln` | Visual Studio solution. |
| `WinFormsApp2/WinFormsApp2.csproj` | Main Windows Forms client project and NuGet dependency. |
| `AeroBook.Server/AeroBook.Server.csproj` | TCP server Windows Forms project. |
| `WinFormsApp2/AeroDb.cs` | ADO.NET database operations. |
| `WinFormsApp2/AeroDbScript.cs` | Database and table creation SQL and sample flight data. |
| `WinFormsApp2/Net/AeroClient.cs` | TCP client, receive loop, heartbeat, and reconnection. |
| `AeroBook.Server/Core/AeroServer.cs` | TCP server and multi-client handling. |
| `AeroBook.Server/Core/StressTest.cs` | Concurrent client stress test. |
| `Shared/Protocol.cs` | Shared client-server message protocol. |
| `WinFormsApp2/Net/BoardingPassExporter.cs` | Background boarding-pass and CSV export. |
| `WinFormsApp2/Form1.Network.cs` | Integration of network features into the main client. |

## 13. Demonstration / Testing Scenario

1. Start the server on port `5050`.
2. Start two AeroBook client instances and connect both to the same server.
3. In both clients, search for the same flight (for example, `Cairo → Dubai`, flight `MS120`).
4. Book a seat in the first client and verify that the seat update appears in the second client.
5. Attempt to book the same seat from both clients and verify that the server rejects the duplicate reservation.
6. Test chat and send an announcement from the server window.
7. Run the server stress test and review its result for duplicate bookings.
8. Stop and restart the server, then verify the clients' connection status and reconnection behavior.
9. Open the database management window, review bookings and reports, and test boarding-pass export.

---

**Project:** AeroBook – Flight Reservation System  
**Course:** CS312 – Modern Development Tools
