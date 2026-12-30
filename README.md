# 26BCY028
Student repository - MIRUDULAA.R.S - 26BCY028

---

# Cyberly

Mobile application built with **React Native + Expo + TypeScript**, **Python + FastAPI**, **Supabase (PostgreSQL + Auth)**, and **SQLite** for offline-first support.

## Project Structure

- `mobile/` — React Native + Expo + TypeScript client
- `backend/` — Python + FastAPI REST API
- `Source-Code/` — Original reference template

## Quick Start

### 1. Environment Variables
Copy `.env.example` to `.env` and fill in your Supabase credentials:
```bash
cp .env.example .env
```

### 2. Backend (FastAPI)
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 3. Mobile (Expo)
```bash
cd mobile
npm install
npx expo start
```
