# Dynamic Portfolio + Admin Dashboard

A personal portfolio website built with the **MEAN stack** (MongoDB, Express, Angular, Node.js).
All of its content (profile, projects, skills, CV) lives in the database and is managed from an admin dashboard, so updating the site never means editing code.

## 🔗 Live Demo

Coming soon

## ✨ Features

### 🌐 Public website
- Home page with hero, about, skills and featured work sections
- Projects page with project cards (cover image, tech stack, live and GitHub links)
- Contact page with email, location and social links pulled from the profile
- "Available for work" status controlled from the dashboard
- Downloadable CV

### 🛠️ Admin dashboard
- **Profile:** edit name, job title, bio, about, location, contact email and social links; upload a profile image and a CV (PDF)
- **Projects:** create, edit and delete projects with a cover image upload; choose which projects are **published** and which appear **on the home page**
- **Skills:** add, edit and delete skills, and show or hide each one on the site
- Confirmation dialog before deleting

### ⚙️ Backend
- REST API with Express and Mongoose models for profile, projects and skills
- File uploads with Multer: type validation (JPEG / PNG / WebP for images, PDF for the CV) and a 5 MB size limit
- Replaced files are removed from disk automatically, so old uploads don't pile up
- Schema validation with clear error messages (required fields, max lengths)

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular 21 (standalone components, signals), TypeScript, RxJS |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| File uploads | Multer |

## 📁 Project Structure

```
.
├── Backend/
│   ├── Controllers/     # File helpers (save / remove uploads)
│   ├── middleware/      # Multer upload config and validation
│   ├── models/          # Profile, Project, Skill schemas
│   ├── routes/          # API routes
│   ├── uploads/         # Uploaded images and CV
│   └── app.js
└── Frontend/
    └── src/app/
        ├── core/                    # Models and services
        └── components/
            ├── public-layout/       # Public pages (home, projects, contact)
            └── dashboard-layout/    # Admin pages (profile, projects, skills)
```

## 🔌 API Overview

| Method | Route | Description |
|---|---|---|
| GET / PATCH | `/api/profile` | Get or update the profile (with image and CV upload) |
| GET / POST | `/api/projects` | List projects or create one (with cover image) |
| PATCH / DELETE | `/api/projects/:id` | Update or delete a project |
| GET / POST | `/api/skill` | List skills or add one |
| PATCH / DELETE | `/api/skill/:id` | Update or delete a skill |

Uploaded files are served from `/uploads`.

## ⚙️ Getting Started

**Prerequisites:** Node.js 20+, Angular CLI, and a MongoDB database (local or MongoDB Atlas).

### 1. Backend
```bash
cd Backend
npm install
```
Copy `.env.example` to `.env` and fill in your values:
```
PORT=3000
MONGODB_URL=your_mongodb_connection_string
```
Then run:
```bash
npm start
```
The API runs on `http://localhost:3000`.

### 2. Frontend
```bash
cd Frontend
npm install
ng serve
```
Open `http://localhost:4200` for the website and `http://localhost:4200/dashboard` for the admin dashboard.

## 🗺️ Roadmap
- [ ] Admin authentication (JWT) to protect the dashboard and write endpoints
- [ ] Deploy (frontend + backend + MongoDB Atlas)
- [ ] Cloud image storage (e.g. Cloudinary)
- [ ] Contact form that sends messages to email

## 👤 Author

**Bassam Mahmoud** · [GitHub](https://github.com/Bassam-WD) · [LinkedIn](https://www.linkedin.com/in/bassam-mahmoud-mohamed-marouf)
