# 💰 MoneyTrack - Salary & Expense Tracker

A full-stack web app to track your daily, weekly, monthly, and yearly expenses with Khmer & English language support.

---

## 📁 Project Structure

```
salary-tracker/
├── backend/                          # Node.js + Express + MongoDB
│   ├── config/                       # (add db.js if you want separate config)
│   ├── controllers/                  # Business logic
│   │   ├── salaryController.js       # Salary CRUD
│   │   ├── savingController.js       # Saving CRUD
│   │   ├── expenseController.js      # Expense CRUD + stats
│   │   ├── dashboardController.js    # Dashboard summary
│   │   └── crudController.js         # Generic factory for Trip/Goal/Giving/Other
│   ├── middleware/
│   │   ├── errorHandler.js           # Global error handling
│   │   └── validate.js               # Request validation
│   ├── models/                       # Mongoose schemas
│   │   ├── Salary.js
│   │   ├── Saving.js
│   │   ├── Expense.js
│   │   ├── Trip.js
│   │   ├── Goal.js
│   │   ├── Giving.js
│   │   └── Other.js
│   ├── routes/                       # Express routers
│   │   ├── salaryRoutes.js
│   │   ├── savingRoutes.js
│   │   ├── expenseRoutes.js
│   │   ├── tripRoutes.js
│   │   ├── goalRoutes.js
│   │   ├── givingRoutes.js
│   │   ├── otherRoutes.js
│   │   └── dashboardRoutes.js
│   ├── server.js                     # Main entry point
│   ├── package.json
│   └── .env.example                  # Copy to .env and fill in
│
├── frontend/                         # React + Tailwind CSS
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── layout/
│   │   │   │   └── Layout.js         # Sidebar + Topbar
│   │   │   ├── modals/
│   │   │   │   ├── ExpenseModal.js   # Add/Edit expense
│   │   │   │   ├── SalaryModal.js    # Add/Edit salary & saving
│   │   │   │   ├── PlanModal.js      # Add/Edit trips/goals/givings/others
│   │   │   │   ├── CalendarModal.js  # Daily/Weekly/Monthly/Yearly calendar
│   │   │   │   └── DeleteModal.js    # Confirm delete
│   │   │   └── PlanPage.js           # Reusable page for plans
│   │   ├── context/
│   │   │   └── AppContext.js         # Language, theme, currency state
│   │   ├── locales/
│   │   │   └── translations.js       # EN + KH translations
│   │   ├── pages/
│   │   │   ├── Dashboard.js          # Main dashboard
│   │   │   ├── ExpensesPage.js       # Expenses list + filters
│   │   │   ├── SalaryPage.js
│   │   │   ├── SavingsPage.js
│   │   │   ├── TripsPage.js
│   │   │   ├── GoalsPage.js
│   │   │   ├── GivingsPage.js
│   │   │   └── OthersPage.js
│   │   ├── styles/
│   │   │   └── globals.css           # Custom CSS + Tailwind
│   │   ├── utils/
│   │   │   └── api.js                # Axios API calls
│   │   ├── App.js
│   │   └── index.js
│   ├── package.json
│   ├── tailwind.config.js
│   └── postcss.config.js
│
├── MoneyTrack-API.postman_collection.json   # Postman collection
└── README.md
```

---

## 🚀 Quick Setup

### Prerequisites
- Node.js v18+
- MongoDB (local or MongoDB Atlas)
- npm or yarn

---

### 1️⃣ Backend Setup

```bash
cd salary-tracker/backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env
```

Edit `.env`:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/salary_tracker
NODE_ENV=development
```

> **Using MongoDB Atlas (Cloud)?**
> Replace MONGODB_URI with:
> `MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/salary_tracker`

```bash
# Start development server
npm run dev

# Or production
npm start
```

✅ Server runs at: `http://localhost:5000`

---

### 2️⃣ Frontend Setup

```bash
cd salary-tracker/frontend

# Install dependencies
npm install

# Start React app
npm start
```

✅ App runs at: `http://localhost:3000`

---

## 🧪 Testing API with Postman

### Import Collection
1. Open Postman
2. Click **Import** (top left)
3. Select file: `MoneyTrack-API.postman_collection.json`
4. Click **Import**

### Set Base URL
1. After import, click the collection **MoneyTrack API**
2. Go to **Variables** tab
3. Set `baseUrl` = `http://localhost:5000/api`

### Test Workflow (Step by Step)

#### Step 1: Check server
```
GET http://localhost:5000/api/health
```
Expected: `{ "status": "OK", "message": "Salary Tracker API is running" }`

#### Step 2: Add your salary
```
POST http://localhost:5000/api/salaries
Body: {
  "month": "March",
  "year": 2026,
  "amount": 320,
  "currency": "USD",
  "exchangeRate": 4100,
  "noted": "Monthly salary"
}
```

#### Step 3: Add your saving goal
```
POST http://localhost:5000/api/savings
Body: {
  "month": "March",
  "year": 2026,
  "amount": 100,
  "currency": "USD"
}
```

#### Step 4: Add an expense
```
POST http://localhost:5000/api/expenses
Body: {
  "itemName": "Coffee",
  "category": "coffee",
  "quantity": 1,
  "date": "2026-03-01",
  "amount": 2.50,
  "currency": "USD",
  "paymentMethod": "cash"
}
```

#### Step 5: Add QR payment expense
```
POST http://localhost:5000/api/expenses
Body: {
  "itemName": "Lunch",
  "category": "food",
  "quantity": 1,
  "date": "2026-03-01",
  "amount": 8000,
  "currency": "KHR",
  "exchangeRate": 4100,
  "paymentMethod": "qr",
  "imageQr": "data:image/png;base64,BASE64_STRING_HERE"
}
```

#### Step 6: View dashboard
```
GET http://localhost:5000/api/dashboard/summary
```
Returns: salary, saving, expense stats, category breakdown

---

## 📋 Full API Reference

### Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description | Params |
|--------|----------|-------------|--------|
| GET | `/health` | Health check | - |
| GET | `/dashboard/summary` | Full dashboard data | - |
| GET | `/salaries` | List salaries | `?year=2026` |
| POST | `/salaries` | Create salary | body |
| PUT | `/salaries/:id` | Update salary | body |
| DELETE | `/salaries/:id` | Delete salary | - |
| GET | `/savings` | List savings | `?year=2026` |
| POST | `/savings` | Create saving | body |
| PUT | `/savings/:id` | Update saving | body |
| DELETE | `/savings/:id` | Delete saving | - |
| GET | `/expenses` | List expenses | `?month=3&year=2026&category=food&date=2026-03-01&paymentMethod=cash` |
| GET | `/expenses/stats` | Expense stats | - |
| POST | `/expenses` | Create expense | body |
| PUT | `/expenses/:id` | Update expense | body |
| DELETE | `/expenses/:id` | Delete expense | - |
| GET | `/trips` | List trips | `?status=planned` |
| POST | `/trips` | Create trip | body |
| PUT | `/trips/:id` | Update trip | body |
| DELETE | `/trips/:id` | Delete trip | - |
| GET | `/goals` | List goals | `?status=ongoing` |
| POST | `/goals` | Create goal | body |
| PUT | `/goals/:id` | Update goal | body |
| DELETE | `/goals/:id` | Delete goal | - |
| GET | `/givings` | List givings | - |
| POST | `/givings` | Create giving | body |
| PUT | `/givings/:id` | Update giving | body |
| DELETE | `/givings/:id` | Delete giving | - |
| GET | `/others` | List others | - |
| POST | `/others` | Create other | body |
| PUT | `/others/:id` | Update other | body |
| DELETE | `/others/:id` | Delete other | - |

---

## 📊 Data Models

### Expense Categories
`food` | `coffee` | `water` | `transport` | `clothing` | `health` | `entertainment` | `education` | `utilities` | `shopping` | `other`

### Payment Methods
`cash` | `qr` | `card` | `transfer`

### Trip/Goal Status
`planned` | `ongoing` | `completed` | `cancelled`

### Giving/Other Status
`ongoing` | `completed`

---

## 🌐 Features

- ✅ **Bilingual**: English & Khmer (ភាសាខ្មែរ)
- ✅ **Dual currency**: USD & KHR with exchange rate
- ✅ **QR code payments**: Upload QR image with expense
- ✅ **Dark/Light/System theme**
- ✅ **Calendar view**: Daily, Weekly, Monthly (01-31), Yearly (Jan-Dec)
- ✅ **Dashboard stats**: Real-time expense breakdown
- ✅ **Budget tracking**: Salary - Saving = Spendable
- ✅ **Category emojis**: Visual expense categories
- ✅ **Responsive**: Mobile to desktop
- ✅ **Modal delete**: No window.alert, beautiful confirm modals
- ✅ **Salary history**: Track salary changes month by month

---

## 🔧 Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `5000` | Backend server port |
| `MONGODB_URI` | `mongodb://localhost:27017/salary_tracker` | MongoDB connection |
| `NODE_ENV` | `development` | Environment |

---

## 📱 Supported Devices

- iPhone SE (375px) to 4K displays
- Responsive sidebar that collapses on mobile
- Touch-friendly modals and buttons
