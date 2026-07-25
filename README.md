# 📸 Lumora Studio

### AI Photography Portfolio & Client Management CRM Platform

Lumora Studio is an ultra-premium, Apple/Linear-style monorepo SaaS web application designed for professional photographers. It unifies visual portfolios, client directories (CRM), booking calendars, dynamic PDF billing invoice generators, and AI-driven creative metadata assistants under a single luxurious interface.

---

## 🚀 Key Features

* **🔑 Secured Authentication:** Session-gated access using JWTs stored in secure, HttpOnly browser cookies. Complete with custom token verification email pipelines and password recovery.
* **🎨 High-End Landing Page:** Apple-style minimalist presentation displaying dynamic photography showcase grids with category filters, interactive likes counters, and copyable share links.
* **📊 Analytics Dashboard:** Interactive metrics charts (via Chart.js) depicting revenue collection ratios, upcoming appointments lists, and dynamic timelines.
* **📁 Dual-Storage Portfolio Curator:** Drag-and-drop file uploader (via Multer) connected to a dual-storage dispatcher. If Cloudinary credentials are missing, it automatically falls back to serving static uploads from the local disk.
* **👥 Client CRM System:** Professional CRM contact grids featuring statistics cards, search queries, and sliding panel drawer forms to easily register and manage client details.
* **📅 Booking Scheduler:** Pure CSS grid monthly calendar displaying booking highlights with color-coded status indicators (Pending, Confirmed, Completed, Cancelled). Includes conflict checker validations to prevent double-bookings.
* **📄 PDFkit Invoice Generator:** Backend layout engine utilizing `pdfkit` to compile print-ready PDF invoices (subtotal calculations, GST rates, discounts) and stream files directly to the browser.
* **🤖 AI Creative Suite:** Dynamic tagging suite that generates image captions, search tags, dominant color palettes, Instagram captions with hashtags, and client delivery email templates. Integrates OpenAI/HuggingFace API clients with a high-fidelity local mock engine fallback.
* **☁️ Cloud Deployments:** Single Page Application (SPA) vercel rewrites configuration and Render web service specs ready for instant live hosting.

---

## 🛠️ Technology Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | React (Vite), Tailwind CSS, Framer Motion, Chart.js, React Icons |
| **Backend** | Node.js, Express.js, Mongoose, Multer, PDFkit |
| **Database** | MongoDB (Atlas Cloud or Local Community Server) |

---

## 📁 Repository Directory Structure

```text
ai-photography-platform/
├── backend/
│   ├── config/                # Database connection helper
│   ├── controllers/           # API handlers (Auth, Photos, Clients, Bookings, Invoices, AI)
│   ├── middleware/            # JWT authentication and Multer file validation helpers
│   ├── models/                # Mongoose Database Schemas (User, Photo, Album, Client, Booking, Invoice)
│   ├── routes/                # Express routing structures
│   ├── services/              # PDFkit generator & AI processing clients
│   ├── uploads/               # Local fallback folder for uploaded photos (gitignored)
│   ├── .env.example           # Environment template settings
│   ├── render.yaml            # Render hosting specifications
│   ├── server.js              # Express main entry server file
│   └── package.json           # Backend dependency manifest
├── frontend/
│   ├── public/                # Static assets folder (Default showcase images)
│   ├── src/
│   │   ├── components/        # Shared components (Layout, ProtectedRoute, AI Modal)
│   │   ├── context/           # React Authentication state providers
│   │   ├── pages/             # Page views (Landing, Login, Dashboard, CRM, Portfolio, Bookings, Invoices)
│   │   ├── services/          # Axios api instances (configured withCredentials: true)
│   │   ├── App.jsx            # React main routes definition
│   │   └── main.jsx           # Vite entry react script
│   ├── vercel.json            # Vercel SPA router rewriter configurations
│   └── package.json           # Frontend dependency manifest
├── .gitignore                 # Workspace-wide Git ignore configurations
├── package.json               # Root monorepo script executor (concurrently runner)
└── README.md                  # Project documentation (this file)
```

---

## 💻 Local Installation & Setup

### Prerequisites
* [Node.js](https://nodejs.org/) (v18.0.0 or higher)
* [MongoDB](https://www.mongodb.com/try/download/community) (Local Server or MongoDB Atlas Cloud Account)

### Setup Steps

#### 1. Clone the repository
```bash
git clone https://github.com/your-username/lumora-studio.git
cd lumora-studio
```

#### 2. Install dependencies
Run the root workspace script to install all packages for root, backend, and frontend packages concurrently:
```bash
npm run install-all
```

#### 3. Configure environment variables
Create a `.env` file inside the `backend` directory (see `backend/.env.example` for details):
```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxx.mongodb.net/lumora_db?retryWrites=true&w=majority
JWT_SECRET=your_jwt_secret_key

# Optional: Add Cloudinary keys for cloud photo uploads
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Optional: Add OpenAI key for live image tagging
# OPENAI_API_KEY=your_openai_key
```

#### 4. Run the Dev Environment
Launch the concurrent developer runner script to start the frontend client (port 5173) and backend Node API (port 5000) at the same time:
```bash
npm run dev
```

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE details.
