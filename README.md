# Phone Store Management System

A comprehensive Windows Forms application built with .NET 8.0 for managing a phone store's operations, including inventory, sales, customer management, and reporting.

## 📋 Table of Contents

- [Features](#features)
- [Technologies](#technologies)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Database Setup](#database-setup)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### User Management
- **Login & Registration**: Secure user authentication system
- **Role-based Access**: Different access levels for staff and administrators

### Product Management
- Add, edit, and delete products
- Product categorization
- Real-time inventory tracking
- Product search and filtering

### Customer Management
- Customer database maintenance
- Customer information tracking
- Purchase history

### Inventory Management
- Warehouse operations
- Stock import tracking (Nhập hàng)
- Stock level monitoring
- Low stock alerts

### Sales & Billing
- Create new bills/invoices
- Print receipts
- Sales transaction tracking
- Multiple payment methods support

### Supplier Management
- Supplier database
- Supplier contact information
- Purchase history with suppliers

### Staff Management
- Employee records
- Staff information management
- Role assignment

### Statistical Reports
- Sales reports
- Inventory reports
- Revenue analytics
- Export reports to Excel
- Crystal Reports integration

## 🛠️ Technologies

- **Framework**: .NET 8.0 Windows Forms
- **Language**: C# 12.0
- **Database**: SQL Server
- **ORM/Data Access**: ADO.NET with Microsoft.Data.SqlClient
- **Reporting**: 
  - Crystal Reports
  - Microsoft Reporting Services (ReportViewer)
  - EPPlus for Excel exports
- **UI Components**: FontAwesome.Sharp for modern icons

## 📦 Prerequisites

Before running this application, ensure you have:

- **Windows OS** (Windows 10 or later recommended)
- **.NET 8.0 SDK** or later ([Download here](https://dotnet.microsoft.com/download/dotnet/8.0))
- **SQL Server** (SQL Server 2019 or later, Express edition is sufficient)
- **Visual Studio 2022** or later (Community edition is free)
- **SQL Server Management Studio (SSMS)** for database management

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd DemoCuaHangDT-master
```

### 2. Restore NuGet Packages

Open the solution in Visual Studio or run:

```bash
dotnet restore
```

### 3. Configure Database Connection

Edit the connection string in `app/Models/DataProvider.cs`:

```csharp
private string connectionSTR = @"Data Source=YOUR_SERVER_NAME;Initial Catalog=QL_CUAHANGDT;Integrated Security=True;Trust Server Certificate=True";
```

Replace `YOUR_SERVER_NAME` with your SQL Server instance name (e.g., `localhost` or `.\SQLEXPRESS`).

### 4. Build the Solution

```bash
dotnet build
```

## 🗄️ Database Setup

### 1. Create Database

Open SQL Server Management Studio and run:

```sql
CREATE DATABASE QL_CUAHANGDT;
```

### 2. Create Tables

Execute the following SQL scripts to create the necessary tables:

```sql
USE QL_CUAHANGDT;

-- Users/Accounts Table
CREATE TABLE Account (
    AccountID INT PRIMARY KEY IDENTITY(1,1),
    Username NVARCHAR(50) UNIQUE NOT NULL,
    Password NVARCHAR(255) NOT NULL,
    Role NVARCHAR(20) NOT NULL,
    CreatedDate DATETIME DEFAULT GETDATE()
);

-- Products Table
CREATE TABLE Product (
    ProductID INT PRIMARY KEY IDENTITY(1,1),
    ProductName NVARCHAR(100) NOT NULL,
    Category NVARCHAR(50),
    Price DECIMAL(18,2) NOT NULL,
    Quantity INT DEFAULT 0,
    Description NVARCHAR(500),
    SupplierID INT
);

-- Customers Table
CREATE TABLE Customer (
    CustomerID INT PRIMARY KEY IDENTITY(1,1),
    CustomerName NVARCHAR(100) NOT NULL,
    Phone NVARCHAR(20),
    Email NVARCHAR(100),
    Address NVARCHAR(255)
);

-- Staff Table
CREATE TABLE Staff (
    StaffID INT PRIMARY KEY IDENTITY(1,1),
    StaffName NVARCHAR(100) NOT NULL,
    Phone NVARCHAR(20),
    Email NVARCHAR(100),
    Position NVARCHAR(50),
    HireDate DATE
);

-- Suppliers Table
CREATE TABLE Supplier (
    SupplierID INT PRIMARY KEY IDENTITY(1,1),
    SupplierName NVARCHAR(100) NOT NULL,
    Phone NVARCHAR(20),
    Email NVARCHAR(100),
    Address NVARCHAR(255)
);

-- Bills Table
CREATE TABLE Bill (
    BillID INT PRIMARY KEY IDENTITY(1,1),
    CustomerID INT,
    StaffID INT,
    BillDate DATETIME DEFAULT GETDATE(),
    TotalAmount DECIMAL(18,2),
    FOREIGN KEY (CustomerID) REFERENCES Customer(CustomerID),
    FOREIGN KEY (StaffID) REFERENCES Staff(StaffID)
);

-- Bill Details Table
CREATE TABLE BillDetail (
    BillDetailID INT PRIMARY KEY IDENTITY(1,1),
    BillID INT,
    ProductID INT,
    Quantity INT NOT NULL,
    UnitPrice DECIMAL(18,2) NOT NULL,
    FOREIGN KEY (BillID) REFERENCES Bill(BillID),
    FOREIGN KEY (ProductID) REFERENCES Product(ProductID)
);

-- Import Orders Table
CREATE TABLE ImportOrder (
    ImportOrderID INT PRIMARY KEY IDENTITY(1,1),
    SupplierID INT,
    ImportDate DATETIME DEFAULT GETDATE(),
    TotalAmount DECIMAL(18,2),
    FOREIGN KEY (SupplierID) REFERENCES Supplier(SupplierID)
);
```

### 3. Insert Sample Data (Optional)

```sql
-- Insert admin account (password: admin123)
INSERT INTO Account (Username, Password, Role) 
VALUES ('admin', 'admin123', 'Admin');

-- Insert sample staff
INSERT INTO Staff (StaffName, Phone, Email, Position, HireDate)
VALUES ('John Doe', '0123456789', 'john@phonestore.com', 'Sales Manager', GETDATE());
```

## 💻 Usage

### Running the Application

1. **Using Visual Studio**: Press F5 or click Start
2. **Using Command Line**:
   ```bash
   cd app
   dotnet run
   ```

### Default Login

- **Username**: admin
- **Password**: admin123

### Main Features Access

After logging in, you'll see the main menu with access to:

1. **Dashboard (Home)**: Overview of store operations
2. **Products**: Manage product inventory
3. **Customers**: Manage customer database
4. **New Bill**: Create sales transactions
5. **Import Goods**: Record stock imports
6. **Warehouse**: View and manage inventory
7. **Suppliers**: Manage supplier information
8. **Staff**: Manage employee records
9. **Statistics**: Generate reports and analytics

## 📁 Project Structure

```
DemoCuaHangDT-master/
│
├── app.sln                      # Visual Studio Solution file
├── README.md                    # Project documentation
│
└── app/                         # Main application folder
    ├── app.csproj              # Project configuration
    ├── Program.cs              # Application entry point
    │
    ├── Forms/                  # Windows Forms UI
    │   ├── FormLogin.cs        # Login form
    │   ├── FormRegister.cs     # Registration form
    │   ├── FormMainMenu.cs     # Main menu
    │   ├── FormHome.cs         # Dashboard
    │   ├── FormProduct.cs      # Product management
    │   ├── FormCustomer.cs     # Customer management
    │   ├── FormStaff.cs        # Staff management
    │   ├── FormSupplier.cs     # Supplier management
    │   ├── FormWarehouse.cs    # Warehouse management
    │   ├── FormNewBill.cs      # Bill creation
    │   ├── FormNhapHang.cs     # Import orders
    │   └── FormStatistical.cs  # Reports and statistics
    │
    ├── Models/                 # Data models and database layer
    │   ├── DataProvider.cs     # Database connection and queries
    │   ├── Account.cs          # User account model
    │   ├── UserAccount.cs      # User session management
    │   └── Product.cs          # Product model
    │
    ├── Properties/             # Application properties
    │   └── Resources.resx      # Application resources
    │
    └── bin/Debug/              # Compiled output
```

## 📸 Screenshots

_Add screenshots of your application here to showcase the UI and features._

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 Development Guidelines

- Follow C# coding conventions
- Use meaningful variable and method names
- Comment complex logic
- Test thoroughly before committing
- Update documentation for new features

## 🐛 Known Issues

- Crystal Reports may require additional runtime installation
- Connection string needs manual configuration

## 🔮 Future Enhancements

- [ ] Add barcode scanning support
- [ ] Implement backup and restore functionality
- [ ] Add email notification system
- [ ] Create mobile companion app
- [ ] Add cloud database support
- [ ] Implement advanced analytics dashboard
- [ ] Add multi-language support

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Authors

- Your Name - Initial work

## 🙏 Acknowledgments

- FontAwesome for the icon library
- Microsoft for the .NET Framework
- Crystal Reports for reporting capabilities

## 📞 Support

For support and questions, please contact:
- Email: support@phonestore.com
- Issues: Open an issue in the repository

---

**Note**: This is a demonstration project for educational purposes. For production use, implement proper security measures including password hashing, SQL injection prevention, and secure connection strings.
