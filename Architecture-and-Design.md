<h2 data-pm-slice="1 3 []"><span>🏥 Veteran Health Management System – Architecture &amp; Design</span></h2><h3><span>🔷 Introduction</span></h3><p><span>The Veteran Health Management System is a digital platform designed to enhance the quality of care for elderly patients. It empowers nurses with an intuitive interface to log vital signs, manage medications, and maintain structured patient records. The system follows a robust three-tier architecture to ensure scalability, maintainability, and data integrity.</span></p><p><span>This system is built to support Hebrew-speaking users and is optimized for both mobile and desktop usage. User feedback and accessibility are core design priorities.</span></p><div><hr></div><h3><span>🧱 System Architecture – Three-Tier Model (Veteran System)</span></h3><pre><code><span>           👩‍⚕️ User (Nurse)
                │
      ┌─────────▼─────────┐
      │ Presentation Layer │ ← React-based Web App
      └─────────┬─────────┘
                │
      ┌─────────▼─────────┐
      │ Business Logic     │ ← Node.js / Express Server
      └─────────┬─────────┘
                │
      ┌─────────▼─────────┐
      │   Data Layer       │ ← Firebase (Cloud Firestore)
      └────────────────────┘</span></code></pre><ul data-spread="false"><li><p><span><strong>Presentation Layer:</strong></span><span> Enables nurses to interact with the system, view reports, and input patient data.</span></p></li><li><p><span><strong>Business Logic Layer:</strong></span><span> Processes use cases like daily test entries, medication checks, and follow-up management.</span></p></li><li><p><span><strong>Data Layer:</strong></span><span> Stores structured and unstructured health data using a scalable NoSQL schema.</span></p></li></ul><div><hr></div><h3><span>⚙️ Use Case Mapping (Veteran System)</span></h3>
Use Case | Presentation | Business Logic | Data Layer
-- | -- | -- | --
Login | ✅ | ✅ | ✅
Record Daily Tests | ✅ | ✅ | ✅
View Daily Medications | ✅ |   | ✅
Manage Follow-Up List | ✅ | ✅ | ✅
Manage Veteran Records | ✅ | ✅ | ✅
Mini-Mental Test | ✅ | ✅ | ✅

<div><hr></div><h3><span>🧠 Feature Implementation Strategy (Inventory System)</span></h3><ul data-spread="false"><li><p><span><strong>React.js</strong></span><span>: Hebrew-supporting UI for managers</span></p></li><li><p><span><strong>Node.js + Express</strong></span><span>: Routes, permissions, validations</span></p></li><li><p><span><strong>Firebase</strong></span><span>: Fast NoSQL storage &amp; sync</span></p></li></ul><div><hr></div><h3><span>🗃️ Database Design – Firebase (Inventory System)</span></h3><ul data-spread="false"><li><p><span><strong>Collections</strong></span></p><ul data-spread="false"><li><p><code><span>users</span></code><span> – Admins &amp; Managers</span></p></li><li><p><code><span>inventory</span></code><span> – Products</span></p></li><li><p><code><span>purchases</span></code><span> – Purchase logs</span></p></li><li><p><code><span>budgets</span></code><span> – Budget settings</span></p></li><li><p><code><span>expenses</span></code><span> – Usage &amp; cost records</span></p></li><li><p><code><span>shoppingLists</span></code><span> – Future needs</span></p></li></ul></li></ul><div><hr></div><h3><span>🎨 UI/UX Considerations (Inventory System)</span></h3><ul data-spread="false"><li><p><span>Color labels for low stock</span></p></li><li><p><span>Budget meter widgets</span></p></li><li><p><span>RTL UI in Hebrew</span></p></li><li><p><span>Minimal-click workflows</span></p></li></ul>