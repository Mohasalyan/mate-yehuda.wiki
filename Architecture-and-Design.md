## 🧩 Architecture & Design Overview
This page provides the full technical architecture and design documentation for two interconnected systems developed for community services:

- **🏥 Veteran Health Management System** – A platform supporting nurses in managing elderly patient data.
- **📦 Inventory Management System** – A digital solution to track stock, purchases, and budgets.

Both systems follow a shared architecture approach to maintain consistency, scalability, and maintainability across the organization.

---

## 🏥 Veteran Health Management System

### 🔷 Introduction
The Veteran Health Management System is a web-based application that enables nursing staff to manage patient vitals, medication routines, and follow-ups in an efficient, mobile-friendly environment. The interface is fully localized in Hebrew and optimized for medical workflows.

### 🧱 Architecture – Three-Tier Model
```
           👩‍⚕️ User (Nurse)
                │
      ┌─────────▼─────────┐
      │ Presentation Layer │ ← React.js
      └─────────┬─────────┘
                │
      ┌─────────▼─────────┐
      │ Business Logic     │ ← Node.js / Express
      └─────────┬─────────┘
                │
      ┌─────────▼─────────┐
      │   Data Layer       │ ← Firebase Firestore
      └────────────────────┘
```

### ⚙️ Main Use Cases
- Record daily test results (blood pressure, temperature, etc.)
- View daily medications
- Manage patient records
- Follow-up tracking
- Conduct cognitive assessments (Mini-Mental)

### 💻 Technologies
- **React.js** UI with RTL support
- **Node.js + Express** for API and logic handling
- **Firebase Firestore** for real-time database and authentication

### 🗃️ Database Collections
- `nurses`, `veterans`, `testRecords`, `medications`, `followUps`

### 🖼️ Submission Flow
![Veteran Flow](../assets/veteran_submission_flow.png)

---

## 📦 Inventory Management System

### 🔷 Introduction
The Inventory Management System is designed to manage medical or institutional stock through an intuitive interface that supports real-time collaboration, budget tracking, and procurement planning. All interfaces are Hebrew-enabled.

### 🧱 Architecture – Three-Tier Model
```
           👤 User (Admin / Inventory Manager)
                │
      ┌─────────▼─────────┐
      │ Presentation Layer │ ← React.js
      └─────────┬─────────┘
                │
      ┌─────────▼─────────┐
      │ Business Logic     │ ← Node.js / Express
      └─────────┬─────────┘
                │
      ┌─────────▼─────────┐
      │   Data Layer       │ ← Firebase Firestore
      └────────────────────┘
```

### ⚙️ Main Use Cases
- Set and manage budgets
- View and log purchases
- Add/edit inventory items
- Monitor expenses and low-stock alerts
- Create and manage shopping lists

### 💻 Technologies
- **React.js** front-end
- **Node.js + Express** middleware
- **Firebase Firestore** back-end

### 🗃️ Database Collections
- `users`, `inventory`, `purchases`, `budgets`, `expenses`, `shoppingLists`

### 🖼️ Submission Flow
![Inventory Flow](../assets/inventory_submission_flow.png)

---

_Both systems are built with scalability, usability, and institutional impact in mind. All features are tailored for Hebrew-speaking users in the field of public health and resource management._

