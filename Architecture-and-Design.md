<html><head></head><body><h2>🏥 Veteran Health Management System – Architecture &amp; Design</h2>
<h3>🔷 Introduction</h3>
<p>The Veteran Health Management System is a digital platform designed to enhance the quality of care for elderly patients. It empowers nurses with an intuitive interface to log vital signs, manage medications, and maintain structured patient records. The system follows a robust three-tier architecture to ensure scalability, maintainability, and data integrity.</p>
<p>This system is built to support Hebrew-speaking users and is optimized for both mobile and desktop usage. User feedback and accessibility are core design priorities.</p>
<hr>
<h3>🧱 System Architecture – Three-Tier Model (Veteran System)</h3>
<pre><code>           👩‍⚕️ User (Nurse)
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
      └────────────────────┘
</code></pre>
<ul>
<li>
<p><strong>Presentation Layer:</strong> Enables nurses to interact with the system, view reports, and input patient data.</p>
</li>
<li>
<p><strong>Business Logic Layer:</strong> Processes use cases like daily test entries, medication checks, and follow-up management.</p>
</li>
<li>
<p><strong>Data Layer:</strong> Stores structured and unstructured health data using a scalable NoSQL schema.</p>
</li>
</ul>
<hr>
<h3>⚙️ Use Case Mapping (Veteran System)</h3>

Use Case | Presentation | Business Logic | Data Layer
-- | -- | -- | --
Login | ✅ | ✅ | ✅
Record Daily Tests | ✅ | ✅ | ✅
View Daily Medications | ✅ |   | ✅
Manage Follow-Up List | ✅ | ✅ | ✅
Manage Veteran Records | ✅ | ✅ | ✅
Mini-Mental Test | ✅ | ✅ | ✅


<hr>
<h3>🧠 Feature Implementation Strategy (Inventory System)</h3>
<ul>
<li>
<p><strong>React.js</strong>: Hebrew-supporting UI for managers</p>
</li>
<li>
<p><strong>Node.js + Express</strong>: Routes, permissions, validations</p>
</li>
<li>
<p><strong>Firebase</strong>: Fast NoSQL storage &amp; sync</p>
</li>
</ul>
<hr>
<h3>🗃️ Database Design – Firebase (Inventory System)</h3>
<ul>
<li>
<p><strong>Collections</strong></p>
<ul>
<li>
<p><code inline="">users</code> – Admins &amp; Managers</p>
</li>
<li>
<p><code inline="">inventory</code> – Products</p>
</li>
<li>
<p><code inline="">purchases</code> – Purchase logs</p>
</li>
<li>
<p><code inline="">budgets</code> – Budget settings</p>
</li>
<li>
<p><code inline="">expenses</code> – Usage &amp; cost records</p>
</li>
<li>
<p><code inline="">shoppingLists</code> – Future needs</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>🎨 UI/UX Considerations (Inventory System)</h3>
<ul>
<li>
<p>Color labels for low stock</p>
</li>
<li>
<p>Budget meter widgets</p>
</li>
<li>
<p>RTL UI in Hebrew</p>
</li>
<li>
<p>Minimal-click workflows</p>
</li>
</ul>
<hr>
<p><em>Designed for efficiency, transparency, and operational control.</em></p></body></html>