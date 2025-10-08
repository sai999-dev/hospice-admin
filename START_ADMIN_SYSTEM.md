# 🚀 How to Start Your Admin System

## ❌ Error You're Seeing

```
POST http://localhost:3001/api/auth/login net::ERR_CONNECTION_REFUSED
```

**Reason:** Backend server is not running!

---

## ✅ Quick Fix (3 Steps)

### Step 1: Start Backend

Open a terminal and run:

```bash
cd /Users/saisidhartha/Desktop/intern/hospiceDev/Admin/Jwt-update/backend
npm start
```

**What you should see:**
```
✅ Server running on http://localhost:3001
✅ Database connected
```

**Keep this terminal open!** Don't close it.

---

### Step 2: Start Frontend

Open a **NEW terminal** (keep the first one running) and run:

```bash
cd /Users/saisidhartha/Desktop/intern/hospiceDev/Admin/Jwt-update
npm run dev
```

**What you should see:**
```
VITE ready in XXX ms
➜ Local: http://localhost:5173/
```

---

### Step 3: Test Login

1. Open: http://localhost:5173/
2. Try logging in
3. ✅ Should work now!

---

## 🎯 The Problem Explained

Your Admin system has **TWO parts** that need to run:

```
┌─────────────────────────────────────────┐
│  FRONTEND (React + Vite)                │
│  Port: 5173                             │
│  Location: Admin/Jwt-update/            │
└──────────────┬──────────────────────────┘
               │
               │ Makes API calls to...
               │
               ▼
┌──────────────────────────────────────────┐
│  BACKEND (Express + PostgreSQL)          │
│  Port: 3001                              │
│  Location: Admin/Jwt-update/backend/     │
└──────────────────────────────────────────┘
```

**When backend is OFF:**
- Frontend: ✅ Works (but can't login)
- Backend: ❌ Not running
- Login: ❌ Fails with "CONNECTION_REFUSED"

**When backend is ON:**
- Frontend: ✅ Works
- Backend: ✅ Running on port 3001
- Login: ✅ Works!

---

## 🔧 Troubleshooting

### Problem: "Port 3001 already in use"

**Solution:**
```bash
# Find what's using port 3001
lsof -ti:3001

# Kill it
kill -9 $(lsof -ti:3001)

# Try starting backend again
npm start
```

---

### Problem: "Cannot find module"

**Solution:**
```bash
cd /Users/saisidhartha/Desktop/intern/hospiceDev/Admin/Jwt-update/backend
npm install
npm start
```

---

### Problem: "Database connection failed"

**Solution:**
1. Check PostgreSQL is running
2. Check `backend/config.env` file exists
3. Verify database credentials in `config.env`

---

## 💡 Pro Tip: Use Two Terminals

**Terminal 1 (Backend):**
```bash
cd Admin/Jwt-update/backend
npm start
# Keep this running!
```

**Terminal 2 (Frontend):**
```bash
cd Admin/Jwt-update
npm run dev
# Keep this running too!
```

**Both must be running at the same time!**

---

## ✅ How to Know It's Working

### Backend is running when you see:
```
Server running on http://localhost:3001
Connected to PostgreSQL
```

### Frontend is running when you see:
```
VITE ready in XXX ms
Local: http://localhost:5173/
```

### Login works when:
- No errors in browser console
- You can successfully login
- Dashboard loads after login

---

## 🎯 Quick Start Script

Save this as `start-admin.sh` (optional):

```bash
#!/bin/bash

echo "🚀 Starting Admin System..."
echo ""

# Start backend in background
cd backend
npm start &
BACKEND_PID=$!
echo "✅ Backend started (PID: $BACKEND_PID)"

# Wait a bit for backend to start
sleep 3

# Start frontend
cd ..
npm run dev

# When you Ctrl+C, kill backend too
trap "kill $BACKEND_PID" EXIT
```

Make it executable:
```bash
chmod +x start-admin.sh
./start-admin.sh
```

---

## 📊 Port Reference

| Service | Port | URL |
|---------|------|-----|
| Admin Backend | 3001 | http://localhost:3001 |
| Admin Frontend | 5173 | http://localhost:5173 |
| Landing Backend | 5001 | http://localhost:5001 |
| Landing Frontend | 3000 | http://localhost:3000 |

---

## 🆘 Still Not Working?

1. Check both terminals are running
2. Look for error messages in backend terminal
3. Check browser console (F12) for errors
4. Verify PostgreSQL is running
5. Check `config.env` exists in backend folder

---

**Now try starting the backend and logging in again!** ✨

