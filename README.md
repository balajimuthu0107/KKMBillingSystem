# 🐟 KKM Sea Foodz — Billing & Customer Balance Management System

 URL= https://kkmbillingsystem.vercel.app/

A full-stack cloud billing web application for **KKM Sea Foodz** (Fish Commission Agent), built with **React + TypeScript + Vite**, **Node.js + Express**, and **MongoDB Atlas** for centralized cross-device synchronization across mobile phones, laptops, and desktop browsers.

---

## ✨ Key Features

- **Customer Management (Tamil & English):** Pre-configured and extensible customer directory with automatic previous balance lookup.
- **Invoice / Bill Generation:**
  - Multi-item fish billing (`Particulars`, `Qty (Box)`, `Rate (Rs.)`, auto-calculated `Amount`).
  - Automatic `Previous Balance (முன் பாக்கி)`, `Total Amount`, `Advance (வரவு)`, and `Balance (மீதி பாக்கி)` calculations.
  - Sequential per-customer `Bill No` tracking and `DD-MM-YYYY` date formatting with calendar picker.
- **Receive Payment (`💰 முந்தைய இருப்பு`):**
  - Reads pending balance strictly from the customer's **last bill** in MongoDB Atlas.
  - Deducts received payments directly from the last bill's `finalBalance` (and updates `Customer.balance`), clearing the previous balance automatically once settled.
- **Previous Bills History (`📜 Previous Bills`):**
  - Search bills by customer name, bill number, or date.
  - View/reload any past bill, delete bills (with automatic balance sync), or export all bills to **Excel / CSV**.
- **Print, Image & WhatsApp Sharing:**
  - Print / Save as PDF formatted invoice (`CASH / CREDIT BILL`).
  - Download bill preview as JPEG image (`html2canvas`).
  - Share itemized bill summary directly via WhatsApp.
- **Real-Time Cross-Device Sync:**
  - Centralized MongoDB Atlas database (`billing`) with auto-refresh polling and window-focus sync across devices.

---

## 🛠️ Tech Stack

- **Frontend:** React 19, TypeScript, Vite 8, `html2canvas`
- **Backend:** Node.js, Express 4, Mongoose 8, TypeScript (`tsx`)
- **Database:** MongoDB Atlas (`customers` and `bills` collections)
- **Deployment:** Vercel (`vercel.json` multi-service Express backend + Vite frontend)

---

## 📁 Project Structure

```text
Billing/
├── api/
│   └── index.ts                  # Serverless Express entry point
├── backend/
│   ├── src/
│   │   ├── db.ts                 # MongoDB Atlas connection helper
│   │   ├── index.ts              # Express app & server startup (port 8080)
│   │   ├── models/
│   │   │   ├── Bill.ts           # Mongoose Bill schema & model
│   │   │   └── Customer.ts       # Mongoose Customer schema & model
│   │   └── routes/
│   │       ├── bills.ts          # Bills CRUD & receive-payment routes
│   │       ├── customers.ts      # Customers CRUD & seed routes
│   │       └── health.ts         # Health & DB status route
│   ├── .env.example              # Backend environment template
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── App.tsx               # Main billing UI, modals & invoice preview
│   │   ├── api.ts                # API client & localStorage cache sync
│   │   ├── App.css
│   │   └── main.tsx
│   ├── vite.config.ts            # Vite dev server & /api proxy to :8080
│   └── package.json
├── vercel.json                   # Vercel services & rewrite configuration
└── package.json
```

---

## ⚙️ Environment Setup

### 1. Backend (`backend/.env`)
Copy [`backend/.env.example`](backend/.env.example) to `backend/.env` and set your MongoDB Atlas connection string:

```env
PORT=8080
MONGODB_URI=mongodb+srv://<db_username>:<db_password>@<cluster>.mongodb.net/billing?retryWrites=true&w=majority
```

### 2. Frontend (`frontend/.env`)
The frontend defaults to `/api` (proxied to `http://localhost:8080` in development via Vite, and routed to the backend service on Vercel):

```env
VITE_API_URL=/api
```

---

## 🚀 Running Locally

Open two terminals in the project root:

**Terminal 1 — Start Backend (Port `8080`):**
```bash
cd backend
npm install
npm run dev
```

**Terminal 2 — Start Frontend (Port `5173`):**
```bash
cd frontend
npm install
npm run dev
```

Open **`http://localhost:5173`** in your browser. Both terminals must be running locally so Vite can proxy `/api/*` requests to the Express backend.

---

## 📡 API Endpoints

### Customers
- `GET /api/customers` — List all customers (auto-seeds default list if empty)
- `GET /api/customers/:id` — Get a single customer by ID
- `POST /api/customers` — Create a new customer
- `PUT /api/customers/:id` — Update customer details or balance
- `DELETE /api/customers/:id` — Delete a customer

### Bills & Payments
- `GET /api/bills` — Get all saved bills from MongoDB Atlas
- `GET /api/bills/:id` — Get a single bill by ID or bill number
- `POST /api/bills` — Create a new bill and update customer `balance` & `lastBillNo`
- `POST /api/bills/receive-payment` — Deduct received payment from the customer's last bill & update balance
- `DELETE /api/bills/:id` — Delete a bill and resync customer balance to their remaining last bill

### Health
- `GET /api/health` — Check API uptime and MongoDB Atlas connection state

---

## ☁️ Deployment (Vercel)

[`vercel.json`](vercel.json) configures Vercel with two services:
- `backend` (`root: "backend"`, `framework: "express"`) handling `/api/(.*)`
- `frontend` (`root: "frontend"`, `framework: "vite"`) handling `/(.*)`

Ensure `MONGODB_URI` is configured in your Vercel project environment variables for production deployments.
