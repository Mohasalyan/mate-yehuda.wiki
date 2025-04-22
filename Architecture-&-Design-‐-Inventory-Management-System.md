# Architecture

### This section describes the **three-tier architecture** of the Inventory Management Web Application, which is built using **Firebase** as the backend solution. The system is divided into the following layers:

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
### The database is implemented using Firebase, a NoSQL document-based database service.
