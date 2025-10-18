# TaskFlow

A modern task management web application. This repository contains the frontend (Next.js/React) and backend (NestJS + MongoDB) used for building and testing TaskFlow locally.

Contents
- `backend/` - NestJS API server
- `frontend/` - Next.js (React) user interface

Prerequisites
- Node.js 14 or newer
- npm (or yarn)
- MongoDB (local or Atlas)

Quick Start (PowerShell)

1) Backend
```powershell
cd "C:\Users\LENOVO\Desktop\API\TaskFlow\backend"
npm install
copy .env.example .env
# Edit .env and set MONGODB_URI (use Atlas or local MongoDB)
npm run start:dev
```

2) Frontend
```powershell
cd "C:\Users\LENOVO\Desktop\API\TaskFlow\frontend"
npm install
npm start
```

Notes
- The backend uses Mongoose. Make sure `backend/.env` has a valid `MONGODB_URI`.
- Default ports: backend (usually 3000), frontend (usually 3000 or 3001). If ports conflict, adjust in project configs or use `PORT` env.

Working locally
- Start the backend first so API routes are available to the frontend.
- Use the API endpoints under `http://localhost:<backend-port>/tasks`.

Contributing
- Fork the repo, create a branch, implement changes, and open a pull request.

License
- MIT

Author
- Gladwin Benjamin (ayerna)
