# Movex

Movex is a full-stack fitness tracking web app built on the MERN stack. It lets users log workouts, visualize consistency over time, browse exercises, and get AI-assisted coaching and nutrition analysis.

## Features

- **Workout Logging** — Full CRUD for workouts (create, edit, delete, view history).
- **Activity Heatmap** — GitHub-style contribution heatmap showing workout consistency, powered by MongoDB aggregation pipelines.
- **Exercise Library** — Browse exercises with accompanying **Coach's Notes** for form and technique guidance.
- **Sahay (सहाय)** — Bilingual AI chatbot (Hindi/English) powered by the Groq API running LLaMA, for fitness Q&A and guidance.
- **Sahay+** — Image-based food analysis: upload a photo of a meal and get estimated macros and calorie content.
- **Authentication** — Supabase Auth for signup/login/session management, with Supabase also used as the user data store.

## Tech Stack

| Layer          | Technology                              |
|----------------|------------------------------------------|
| Frontend       | React (MERN)                             |
| Backend        | Node.js, Express                         |
| Database       | MongoDB (Atlas), aggregation pipelines; Supabase for users |
| Auth           | Supabase Auth                            |
| AI / Chat      | Groq API (LLaMA) for Sahay & Sahay+      |
| Deployment     | Vercel (frontend), Render (backend)      |

## Architecture Overview

```
Client (React, Vercel)
   │
   ▼
Express API (Render)
   │
   ├── MongoDB Atlas ── workout data, aggregation for heatmap
   ├── Supabase ── auth + user data
   └── Groq API ── Sahay chatbot + Sahay+ food image analysis
```

## Getting Started

### Prerequisites
- Node.js (LTS recommended)
- npm or yarn
- A MongoDB Atlas connection string
- A Supabase project (URL + anon/service keys)
- A Groq API key

### Installation

```bash
git clone <your-repo-url>
cd movex

# Backend
cd server
npm install

# Frontend
cd ../client
npm install
```

### Environment Variables

Create a `.env` file in `/server` with:

```
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
SUPABASE_URL=your_supabase_project_url
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
GROQ_API_KEY=your_groq_api_key
CLIENT_URL=http://localhost:3000
```

Create a `.env` file in `/client` with:

```
VITE_API_URL=http://localhost:5000
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

> Adjust variable names to match your actual codebase if they differ.

### Running Locally

```bash
# From /server
npm run dev

# From /client (in a separate terminal)
npm run dev
```


## Deployment

- **Frontend**: Vercel
- **Backend**: Render
- **Database**: MongoDB Atlas



## Author

Built solo, end-to-end, by Devesh.

