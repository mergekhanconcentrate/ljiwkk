> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# Myanmar Bean Trading Weight & Settlement System

A bean trading settlement system for Myanmar farmers — Phase 1

## 🔗 Live Demo

**[https://beancalculator.vercel.app](https://beancalculator.vercel.app)**

| Account | |
|---|---|
| Username | `admin` |
| Password | `admin123` |

## 📸 Screenshots

### Dashboard

![Dashboard](screenshots/01-dashboard.png)

### Invoice Creation

![Invoice](screenshots/02-invoice.png)

### Calculator

![Calculator](screenshots/03-calculator.png)

### Invoice History

![History](screenshots/04-history.png)

### Bean Types

![Beans](screenshots/05-beans.png)

## 🛠 Tech Stack

| Layer | Stack |
|-------|-------|
| **Frontend** | React 18 + Vite + TailwindCSS + Recharts |
| **Backend** | Node.js + Express (Vercel Serverless) |
| **Storage** | In-memory (dev) / Upstash Redis (production) |
| **Auth** | JWT + bcrypt (single admin) |
| **Deployment** | Vercel |

## 🚀 Local Setup

### 1. Clone

```bash
git clone https://github.com/builtby-ap/beancalculator.git
cd beancalculator
```

### 2. Server

```bash
cd server
npm install
npm run dev
```

Runs on `http://localhost:3001`

### 3. Client

```bash
cd client
npm install
npm run dev
```

Runs on `http://localhost:5173`

## 📖 How to Use

1. **Sign in** — log in with admin / admin123
2. **Bean Types** — view and edit the standard weights for 37 bean varieties
3. **Invoice Creation** — enter the farmer's name, bean type, weight and deductions, then issue the invoice
4. **Calculator** — a handy tool for rough price estimates
5. **Invoice History** — search, filter and delete any invoice record
6. **Dashboard** — charts and tables, deduction breakdown, bean price trends, and the farmer payment ledger

## 🧮 How the Calculation Works

```
value            = total_viss × price ÷ standard_weight
final_amount     = value - total_deductions

နုတ်ယူငွေများ:
  အလုပ်ခ / အိတ်ခ / ကားခ / အခြား  = per_bag_amount × total_bags
  ပွဲခ                               = value × percentage ÷ 100
```

## 🔒 Authentication

- JWT token (7-day expiry)
- bcrypt password hashing
- All API routes protected except `/api/auth/login`
- Session restored on page refresh

## 📄 License

MIT

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
