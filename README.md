# Portrait Photography Website
Full-stack project: **Vue 3 + Vite + TailwindCSS** frontend and **FastAPI (Python) + MySQL** backend.

## Features
- Public pages: Home, About, Gallery, Contact
- Admin login (single admin) -> Admin Dashboard
- Admin can upload, edit, delete photos
- Photos stored on server in `backend/app/uploads/`, metadata in MySQL `gallery` table
- Password is hashed (bcrypt). Auth via JWT Bearer token
- CORS configured for `http://localhost:5173`

## Quick Start

### 1) MySQL (create DB)
Create database (adjust name if you like):
```sql
CREATE DATABASE portrait_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

> You may also run the SQL file at `backend/sql/init.sql` if you prefer raw SQL.

### 2) Backend (FastAPI)
```bash
cd backend
# (optional) create virtual env
# python -m venv venv && source venv/bin/activate  # on Windows: venv\Scripts\activate

pip install -r requirements.txt

# Copy env and edit DB credentials + secrets
cp .env.example .env
# Windows: copy .env.example .env

# Run API
uvicorn app.main:app --reload --port 8000
```

**Default admin (for first run):** `admin` / `admin123` (auto-created on startup if table empty).
Change it immediately from DB or create your own and delete the default.

API base URL (local): `http://127.0.0.1:8000`

### 3) Frontend (Vue + Tailwind)
```bash
cd frontend
npm install
# Copy env and set API URL to your backend
cp .env.example .env
# Windows: copy .env.example .env

npm run dev
```

Open `http://localhost:5173` in your browser.

### 4) Deploy (overview)
- Frontend: Vercel/Netlify (set `VITE_API_BASE_URL` to your backend URL)
- Backend: Railway/Render/VPS (expose port 8000); ensure `uploads` directory is persisted
- Database: MySQL on your host (update `.env` on backend)

---

## API Endpoints (summary)
- `POST /api/login` -> returns JWT token
- `GET /api/gallery` -> public list
- `POST /api/gallery` -> **admin only** (multipart: title, category, file)
- `PUT /api/gallery/{id}` -> **admin only** (metadata and/or new file)
- `DELETE /api/gallery/{id}` -> **admin only**
- Static files: `/uploads/*`

Enjoy!
