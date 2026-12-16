# Task-32
Internship
# 💊 Multi-Store Pharmacy Expiry and Cold-Chain Management Dashboard

### Smart Inventory | Expiry Tracking | FEFO Transfers | Cold-Chain Monitoring

## 📌 Project Overview

The **Multi-Store Pharmacy Expiry and Cold-Chain Management Dashboard** is a full-stack practice application designed to help pharmacy businesses manage medicine inventory, monitor expiry dates, coordinate stock transfers between stores, and identify cold-chain temperature violations.

The system provides a centralized dashboard for five demo pharmacy stores.

It combines inventory management, automated expiry classification, FEFO-based stock movement suggestions, simulated temperature monitoring, and weekly inventory reporting.

**Project Type:** Full-Stack Web Application  
**Category:** Pharmacy Inventory and Cold-Chain Management  
**Frontend:** React + TypeScript + Tailwind CSS  
**Backend:** Python FastAPI  
**Database:** SQLite  
**Data:** Synthetic practice data only

---

## 🎯 Problem Statement

Pharmacy businesses operating multiple stores face challenges in managing medicine expiry dates, monitoring inventory, transferring excess stock, and maintaining appropriate storage temperatures.

Without a centralized system:

- Medicines may expire before being sold.
- Excess stock at one store may not reach another store that needs it.
- Manual expiry tracking can lead to errors.
- Temperature breaches may go unnoticed.
- Inventory reporting becomes time-consuming.
- Financial losses can increase due to poor stock coordination.

The project proposes a centralized dashboard to improve inventory visibility and reduce avoidable medicine wastage.

---

## 🎯 Project Objectives

- Manage inventory across five pharmacy stores.
- Identify expired and near-expiry medicines.
- Implement configurable expiry thresholds.
- Suggest stock transfers using FEFO logic.
- Prevent transfers beyond available stock.
- Require manager approval for completed transfers.
- Simulate cold-chain temperature monitoring.
- Generate ready-to-send WhatsApp alert messages.
- Generate weekly expiry reports.
- Support CSV import and export.

---

## ✨ Key Features

### 1. Multi-Store Dashboard

Provides an overview of inventory across five demo stores.

Dashboard metrics include:

- Total medicine stock.
- Expired stock.
- Near-expiry stock.
- Transfer requests.
- Cold-chain alerts.

Additional features:

- Store filtering.
- Medicine search.
- Expiry filtering.
- Status-based colour indicators.
- Inventory tables.

### 2. CSV Import and Validation

Supports importing billing software inventory data through CSV files.

Validation includes:

- Required column validation.
- Date format validation.
- Quantity validation.
- Duplicate batch detection.
- Invalid row reporting.

Invalid records are reported instead of being silently discarded.

**Sample CSV:** `data/sample_inventory.csv`

### 3. Batch and Expiry Management

Each medicine batch contains:

- Medicine name.
- Batch number.
- Store.
- Available quantity.
- Expiry date.
- Storage category.

Stock is classified into:

| Status | Description |
|---|---|
| Expired | Expiry date has passed |
| Near Expiry | Within configured expiry threshold |
| Safe | Outside the near-expiry threshold |

The application supports configurable expiry thresholds.

### 4. FEFO-Based Stock Transfers

The system follows **First Expiry, First Out (FEFO)** principles.

Features:

- Identify stores with excess stock.
- Identify stores requiring the same medicine.
- Suggest stock transfers.
- Prioritize batches with earlier expiry dates.
- Prevent transfers beyond available stock.
- Maintain transfer history.
- Require authorized manager approval.

Transfer statuses include:

- Pending.
- Approved.
- Rejected.
- Completed.

### 5. Cold-Chain Monitoring

Provides simulated temperature monitoring for vaccine and insulin storage refrigerators.

<text>**Normal temperature range: 2°C–8°C**</text>

Features:

- Temperature readings.
- Store identification.
- Fridge identification.
- Reading timestamps.
- Temperature breach detection.
- Cold-chain alert status.

**Important:** This module uses simulated temperature readings. It does not connect to physical IoT sensors or real refrigerator monitoring equipment.

### 6. WhatsApp Alert Demonstration

Provides a mock notification service with a WhatsApp outbox.

Alert categories:

- Near-expiry medicine alerts.
- Stock transfer requests.
- Cold-chain temperature breaches.

The application generates ready-to-send alert messages.

**Important:** Messages are not actually delivered through WhatsApp. No real WhatsApp credentials or external messaging services are connected.

A future production version could integrate an approved WhatsApp Business Platform API with secure credentials and delivery-status handling.

### 7. Weekly Reports

Generates weekly expiry summaries containing:

- Pharmacy store.
- Medicine name.
- Batch number.
- Stock quantity.
- Expiry date.
- Estimated stock value.
- Transfer status.

Additional functionality:

- Store-wise reporting.
- Medicine-wise reporting.
- CSV export.
- Inventory analysis.

Stock values must come from supplied synthetic or verified business data; the application does not assume actual medicine prices.

---

## 💰 Business Impact and Cost Calculation

The project brief provides the following reported business figures.

| Description | Amount |
|---|---:|
| Current monthly expiry loss | ₹1,20,000 |
| Target loss reduction | 50% |
| Target monthly expiry loss | ₹60,000 |
| Potential monthly savings | ₹60,000 |
| Historical fridge incident | ₹80,000 |

### Calculation

Current monthly loss:

₹1,20,000

Target reduction:

₹1,20,000 × 50% = ₹60,000

Target monthly loss:

₹1,20,000 − ₹60,000 = ₹60,000

Potential monthly savings:

**₹60,000**

The historical ₹80,000 fridge incident is treated as a separate one-time reported loss and is not included in the monthly calculation.

These are project-brief figures and targets, not independently verified client results.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Frontend | React |
| Programming Language | TypeScript |
| Styling | Tailwind CSS |
| Backend | Python |
| API Framework | FastAPI |
| Database | SQLite |
| ORM | SQLAlchemy |
| Data Import/Export | CSV |
| Backend Testing | Pytest |
| Frontend Testing | Vitest / React Testing Library |
| Icons | Lucide Icons |

The database layer is designed to support future migration to MySQL.

---

## 🏗️ System Architecture

```text
             PHARMACY STAFF
                    |
                    v
            REACT FRONTEND
         TypeScript + Tailwind
                    |
                    v
              FASTAPI REST
                    |
          ---------------------
          |         |         |
          v         v         v
       Inventory  Transfers  Alerts
          |         |         |
          ---------------------
                    |
                    v
                SQLALCHEMY
                    |
                    v
                SQLITE DB
                    |
          ---------------------
          |         |         |
          v         v         v
       Inventory  Temperature Reports
          Data     Readings    CSV
```

---

## 📁 Project Structure

```text
client-pharmacy-expiry/
│
├── README.md
├── problem.md
├── proposal.md
├── AI_USAGE.md
├── requirements.txt
├── .env.example
├── .gitignore
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models/
│   ├── schemas/
│   ├── routes/
│   └── services/
│
├── frontend/
│   ├── package.json
│   ├── index.html
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       ├── types/
│       └── App.tsx
│
├── data/
│   └── sample_inventory.csv
│
├── tests/
│   ├── test_csv_import.py
│   ├── test_expiry.py
│   ├── test_fefo.py
│   ├── test_transfers.py
│   ├── test_temperature.py
│   └── test_reports.py
│
└── screenshots/
```

*This is the intended structure; retain only files actually present in the repository.*

---

## ⚙️ Installation and Setup

### Prerequisites

Install:

- Python 3.10 or later.
- Node.js and npm.
- Visual Studio Code.
- Git.

### 1. Navigate to the Project

```bash
cd client-pharmacy-expiry
```

### 2. Backend Setup

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn backend.main:app --reload
```

Backend API documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal.

---

## 🧪 Testing

The project includes automated tests for important business operations.

Run backend tests:

```bash
pytest -v
```

Run frontend tests:

```bash
cd frontend
npm run test
```

### Test Scenarios

| Test | Expected Behaviour |
|---|---|
| CSV validation | Invalid rows are reported |
| Expiry classification | Correct expired, near-expiry and safe status |
| FEFO suggestions | Earlier-expiry batches prioritized |
| Transfer quantity | Cannot exceed available stock |
| Manager approval | Only authorized managers can approve |
| Temperature alerts | Breaches outside 2–8°C are flagged |
| Weekly reports | Quantities and stock values calculated correctly |

Refer to the actual test execution results before claiming successful verification.

---

## 🔐 Safety and Limitations

- Uses synthetic pharmacy inventory data.
- Does not connect to real pharmacy billing systems.
- Does not process real payments.
- Does not send actual WhatsApp messages.
- Does not integrate physical temperature sensors.
- Uses simulated temperature readings.
- Requires actual business data for real financial estimates.
- Requires production security, audit and operational validation before deployment.

This is a practice application and is not a certified pharmacy compliance or cold-chain monitoring system.

---

## 📸 Screenshots

Screenshots are intended to demonstrate:

1. Dashboard overview.
2. Store inventory.
3. Medicine expiry tracking.
4. CSV import.
5. FEFO transfer suggestions.
6. Transfer approval.
7. Cold-chain monitoring.
8. WhatsApp mock outbox.
9. Weekly expiry reports.

Only actual screenshots generated from the running application should be added to the `screenshots/` folder.

---

## 📈 Success Measurements

The proposed business targets are:

| Metric | Target |
|---|---|
| Monthly expiry loss | 50% reduction within three months |
| Cold-chain monitoring | No failure left unnoticed |
| Stock transfer | FEFO-based suggestions |
| Inventory data | Accurate batch-level tracking |
| Reporting | Weekly expiry summaries |

The targets must be validated using real operating data, actual monitoring hardware, and an agreed measurement baseline.

---

## 🤖 AI Usage Disclosure

AI assistance was used during project planning, architecture design, code development, debugging suggestions, test planning, and documentation preparation.

AI-generated code was reviewed before acceptance.

Important functionality requiring manual verification includes:

- Expiry classification.
- CSV validation.
- FEFO calculations.
- Transfer quantity restrictions.
- Manager approval.
- Temperature alert generation.
- Weekly report calculations.

AI suggestions are not automatically treated as correct.

Refer to `AI_USAGE.md` for the detailed AI assistance and verification record.

---

## 💡 What I Learned

Through this project, I learned:

1. How to develop a full-stack React and FastAPI application.
2. How to design a multi-store inventory system.
3. How to validate and import CSV files.
4. How to implement medicine expiry tracking.
5. How FEFO inventory management works.
6. How to manage stock transfers with approval workflows.
7. How to simulate cold-chain temperature monitoring.
8. How to generate notification messages.
9. How to calculate weekly inventory reports.
10. How to write automated backend tests.
11. How to use AI responsibly in software development.
12. Why real-world validation is necessary before deploying business software.

---

## 🏁 Conclusion

The Multi-Store Pharmacy Expiry and Cold-Chain Management Dashboard demonstrates how software can improve inventory visibility, reduce medicine wastage, coordinate stock between stores, and identify potential cold-chain problems.

By combining React, FastAPI, SQLite, CSV processing, FEFO logic, and simulated temperature monitoring, the project provides a practical foundation for a future pharmacy inventory management solution.

**Project:** Multi-Store Pharmacy Expiry and Cold-Chain Management Dashboard  
**Category:** Full-Stack Development  
**Focus:** Pharmacy Inventory | Expiry Management | Cold Chain | AI-Assisted Development  
**Data:** Synthetic Practice Data Only
