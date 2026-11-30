# FluxStock

A powerful, modular inventory management system built with Python and Flask, designed to streamline stock tracking, manage raw materials, semi-finished and finished goods, and enable efficient production workflows. Ideal for small to medium-scale manufacturers and distributors.

---

## 📊 Dashboard View
<img src="Images/dashboard.png" alt="Dashboard View" width="600"/>

## 📦 Inventory View
<img src="Images/Inventory.png" alt="Inventory View" width="600"/>

## 🧾 BOM View
<img src="Images/bom.png" alt="BOM View" width="600"/>

## 🏭 Production View
<img src="Images/production.png" alt="Production View" width="600"/>

## 🔧 Features

✅ User-Friendly Dashboard with real-time inventory summaries  
📁 Raw Material, Semi-Finished, and Finished Product Management  
🔄 Production Module based on BOM (Bill of Materials)  
🧮 Automatic SKU Generation  
⚙️ Stock In/Out Management  
🚨 BOM Validation and Inventory Check before production

---

## 🏗️ Tech Stack

- **Backend:** Python, Flask
- **Frontend:** HTML, Bootstrap, JavaScript, Jinja2
- **Data:** MySQL

---

## 📁 Folder Structure

- `backend/` — Business logic and inventory modules
- `templates/` — Jinja2 HTML pages
- `database/` — Database logic and SQL queries
- `app.py` — Flask application entry point

---

## 🚀 Upcoming Features

- Supplier and Sales Order Management
- Multi-location Inventory Tracking
- Barcode Integration
- Forecasting and Advanced Analytics
- Mobile/PWA support
- Exportable reports and inventory insights

---

## 📌 Getting Started

Visit the [online demo](https://inventory-management-system-fffl.onrender.com) (v1 Lite demo).

Or run locally:

```bash
pip install -r requirements.txt
python app.py