# 🚀 SwiftShip — Courier Booking & Tracking System

A full-stack courier booking and shipment tracking system built with **Next.js**, **TypeScript**, **Tailwind CSS**, **Node.js**, **Express.js**, and **MongoDB**.

---

## 📦 Tech Stack

| Layer      | Technology                              |
|------------|-----------------------------------------|
| Frontend   | Next.js 14, TypeScript, Tailwind CSS    |
| Backend    | Node.js, Express.js, TypeScript         |
| Database   | MongoDB, Mongoose ODM                   |
| Auth       | JSON Web Tokens (JWT), bcryptjs         |
| HTTP Client| Axios                                   |

---

## ✨ Features

### Customer
- 🔐 Register & Login with JWT authentication
- 📦 Create courier bookings (Sender, Receiver, Package)
- 📋 View all personal bookings in a dashboard table
- 🔍 Track shipments using tracking number

### Admin
- 👁 View all customer bookings
- ✅ Approve bookings → auto-generates tracking number (TRK-1001, TRK-1002...)
- ❌ Reject bookings
- 🔄 Update shipment status: Approved → In Transit → Delivered

### Tracking
- 🌐 Public tracking page (no login required)
- 📍 Shows: Tracking number, Current status, Created date
- ⭐ **Bonus**: Activity timeline with full status history

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- MongoDB (local or Atlas)
- npm

### 1. Backend Setup

```bash
cd backend
npm install
```

Edit `.env` with your MongoDB URI and JWT secret, then:

```bash
npm run dev
# API runs at http://localhost:5000/api
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
# App runs at http://localhost:3000
```


---

## 📝 Booking Status Flow

```
Pending → Approved → In Transit → Delivered
        ↘ Rejected
```




### `frontend/.env.local`
```
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

See [API_DOCS.md](./API_DOCS.md) for full API reference.
