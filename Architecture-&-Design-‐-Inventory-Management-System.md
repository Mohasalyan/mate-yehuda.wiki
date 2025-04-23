# Architecture

This section describes the **three-tier architecture** of the Inventory Management Web Application, which is built using **Firebase** as the backend solution. The system is divided into the following layers:

![Architecutre](https://github.com/user-attachments/assets/17993162-46a1-45dc-b766-b0eb8ced2ffc)

## 🎨 Presentation Layer

The **Presentation Layer** represents the user interface where all interactions begin. It includes UI components that are accessed by two main user roles:

- **Admin**
- **Inventory Manager**

### Responsibilities:
- Admins can:
  - Log in
  - Set budgets
  - View spending reports

- Inventory Managers can:
  - Log in
  - Manage inventory and shopping lists
  - Register new purchases
  - Track product usage
  - View budget spending

This layer is typically delivered through a web browser interface, optimized for ease of use and clarity in managing inventories and financial data.

---

## 🔧 Business Logic Layer

The **Business Logic Layer** is the core of the application. It contains the logic that powers the application's functionality. Each action initiated by a user on the Presentation Layer is handled here before passing requests to the Data Layer.

### Key Modules:
- **Authentication Module** – Handles login validation for Admin and Inventory Manager.
- **Budget Management** – Logic for setting and comparing budgets against expenditures.
- **Inventory Management** – Handles inventory tracking, updating, and product information.
- **Shopping List Handling** – Adds, updates, and removes items from shopping lists.
- **Purchase Recording** – Registers new purchases and processes purchase invoices.
- **Usage Tracking** – Logs product usage over time.
- **Report Generation** – Produces views for spending and usage statistics.

This layer acts as a secure and organized gateway between users and data.

---

## 💾 Data Layer

The **Data Layer** is where all persistent data is stored and retrieved. The system uses **Firebase** for its real-time database capabilities, offering scalability, synchronization, and security.

### Responsibilities:
- Storing:
  - User credentials
  - Inventory data
  - Budget and spending reports
  - Purchase and usage logs
- Retrieving:
  - Inventory items
  - Shopping lists
  - Historical spending data

All communication between this layer and the Business Logic Layer is managed through secure API calls and Firebase SDK integrations.

---
# Design
The database is implemented using Firebase, a NoSQL document-based database service.

![Design](https://github.com/user-attachments/assets/6c148ccd-8a86-46f8-aa4b-db699928014a)
---

- ### User:
   The base class for system users with authentication information (id, email, password) and basic user operations like login and logout. Users have assigned roles determining their system permissions.

- ### Role:
   An enumeration class defining user permission levels: ADMIN and INVENTORY_MANAGER. This controls access to different system functions.

- ### Admin:
   This class represents system administrators who have elevated privileges. Admins can set budgets and view spending reports, likely for financial oversight of the inventory management system.

- ### InventoryManager:
   A specialized user role responsible for inventory operations, including managing shopping lists, registering purchases, tracking product usage, and reviewing budget spending.

- ### Budget:
   Tracks financial limitations for purchasing, containing budget amount and modification date. This class is set by Admins and affects Purchases.

- ### Product:
   Represents individual items in inventory with details like name, category, quantity, and price. Includes functionality to check if the product quantity is running low.

- ### Inventory:
   The central repository of product information with methods to add, remove, update, and query products. This is the main data store for the system.

- ### ShoppingList:
   A collection of products intended for purchase. Users can manage items in their shopping list, view contents, and clear the list when finished.

- ### Purchase:
   Represents a completed purchase transaction with identifiers, cost information, date, and receipt URL. Purchases are associated with shopping lists and trigger inventory updates.

- ### Report:
   The Report class contains information about system-generated reports, including metadata such as who generated it, when it was created, and the type of report. Reports appear to be used for tracking budget and inventory metrics.

- ### ReportType:
   An enumeration class defining different report categories: BUDGET, PURCHASE, and LOW_STOCK_ALERT. This provides standardized report classification.
