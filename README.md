# Contacts Management System (CRUD) – 3-Tier Architecture

A simple CRUD application for managing contacts using **Windows Forms**, **C#**, and **SQL Server**, built with a clean **3-Tier Architecture** for maintainability and scalability.

---

## Features
- Add new contact  
- Update existing contact  
- Delete contact  
- Display all contacts in a list  
- Layered architecture (UI – Business Logic Layer – Data Access Layer)  
- ADO.NET for database operations  
- Simple and user-friendly interface

---

## Project Structure (3-Tier Architecture)
- UI → Windows Forms (Presentation Layer)  
- BusinessLayer → Logic & Validation  
- DataAccessLayer → Database Operations (ADO.NET)  
- Database → SQL Script (ContactsDB.sql)

---

## Technologies Used
- **C# (Windows Forms)**
- **SQL Server**
- **ADO.NET**
- **3-Tier Architecture**
- **Visual Studio**

---

## Database Setup

The project uses a SQL Server database named `ContactsDB`.  

- A SQL script (`ContactsDB.sql`) is provided in the `DatabaseScripts` folder to create the database and required tables.  
- Before running the application, you should execute this script using SQL Server Management Studio (SSMS) or any SQL client tool.  
- The connection string is set to use Windows Authentication and connect to the local server:

  ```csharp
  public static string ConnectionString = "Server=.;Database=ContactsDB;Integrated Security=True;";

