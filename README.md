# Smart Tourist Safety & Assistance Platform - Backend

A production-ready FastAPI backend for real-time tourist safety monitoring, emergency SOS alerts, and authority dashboards.

## Features

- **JWT Authentication** – Secure login/signup with role-based access (tourist, authority, admin)
- **Tourist Profile Management** – Update profile, emergency contact, and phone number
- **Real-time Location Tracking** – Submit GPS coordinates, stored in history
- **Dynamic Geofencing** – Admin-managed danger zones; users get in-app alerts when entering restricted areas
- **Emergency SOS** – One-tap SOS that broadcasts live to admin dashboards via WebSocket
- **Incident Management** – Admins/Authorities can update incident status (pending → responding → resolved)
- **In-App Notifications** – Automatic notifications for SOS confirmations and geo-fence alerts
- **Trip Management** – Create and view personal trips
- **Admin Dashboard** – Summary stats, live tourist list, all incidents

---

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure Environment

Copy `.env.example` to `.env` and fill in your secrets:

```bash
copy .env.example .env
```

### 3. Run the Server

```bash
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`.
Interactive docs: `http://localhost:8000/docs`

---

## API Overview

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `POST` | `/signup` | Register a new tourist | ❌ |
| `POST` | `/login` | Login and get JWT token | ❌ |
| `GET` | `/me` | Get current user profile | ✅ |
| `PUT` | `/me` | Update profile | ✅ |
| `POST` | `/location` | Update GPS location + geo-fence check | ✅ |
| `GET` | `/notifications` | Get your in-app notifications | ✅ |
| `POST` | `/trips` | Create a new trip | ✅ |
| `GET` | `/trips/my` | List your trips | ✅ |
| `POST` | `/sos` | Trigger emergency SOS | ✅ |
| `PUT` | `/incidents/{id}/resolve` | Self-cancel an SOS | ✅ |
| `GET` | `/incidents/my` | List your incidents | ✅ |
| `GET` | `/dashboard/summary` | Admin summary stats | 🔒 Admin |
| `GET` | `/tourists/live` | All active tourists | 🔒 Admin |
| `GET` | `/incidents/all` | All incidents | 🔒 Admin |
| `POST` | `/incidents/{id}/status` | Update incident status | 🔒 Admin/Authority |
| `POST` | `/danger-zones` | Create a danger zone | 🔒 Admin |
| `GET` | `/danger-zones` | List all danger zones | ✅ |
| `PUT` | `/users/{id}/role` | Change user role | 🔒 Admin |
| `WS` | `/ws/alerts` | WebSocket for live SOS alerts | ❌ |

---

## Database

Uses **SQLite** by default (`tourist_safety.db`). For production, update `SQLALCHEMY_DATABASE_URL` in `database.py` or set the `DATABASE_URL` environment variable to a PostgreSQL connection string.

### Tables
- `users` – User accounts with roles
- `trips` – Tourist trip records
- `location_history` – GPS coordinates timeline
- `emergency_incidents` – SOS alerts and their status
- `danger_zones` – Admin-defined restricted areas
- `notifications` – In-app alerts for users

---

## Project Structure

```
smart-tourist-backend1/
├── main.py               # FastAPI app entry point
├── database.py           # SQLAlchemy engine and session
├── models.py             # Database table definitions
├── schemas.py            # Pydantic request/response models
├── auth.py               # JWT auth and password hashing
├── geofence.py           # Haversine distance + zone detection
├── websocket_manager.py  # WebSocket broadcast manager
├── routes_tourist.py     # Tourist endpoints
├── routes_emergency.py   # SOS and incident endpoints
├── routes_admin.py       # Admin dashboard endpoints
├── requirements.txt      # Python dependencies
└── .env                  # Environment variables (not committed)
```
