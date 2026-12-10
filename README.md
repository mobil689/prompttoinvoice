# PromptToInvoice

AI-Powered Invoice Generator for the US/Europe Market built with Next.js, Express, MongoDB, JWT Authentication, and Google Gemini AI.

## Features

- **AI-Powered Invoice Generation:** Turn plain-text job descriptions into structured invoices using Google Gemini (`@google/genai`), then save and edit them immediately.
- **JWT Authentication:** User registration, login, and protected API routes (`jsonwebtoken` + `bcryptjs`).
- **Invoice Management:** Create, view, edit, preview, filter, and delete invoices with line-item totals and tax calculation.
- **Business Profile & Branding:** Save company details, default tax percentage, logo, digital stamp, and digital signature.
- **Multi-Currency Support:** USD and EUR formatting.
- **Dashboard Analytics:** Overview KPIs and recent invoice activity.
- **Responsive Design:** Desktop collapsible sidebar and mobile navigation drawer.

## Tech Stack

**Frontend:**
- Next.js 16 (App Router) & React 19
- Tailwind CSS
- Custom JWT Auth Context (`frontend/context/AuthContext.jsx`)
- Lucide React icons

**Backend:**
- Node.js & Express 5
- MongoDB & Mongoose
- JWT (`jsonwebtoken`) & `bcryptjs`
- Multer (local image uploads for logo, stamp, and signature)
- Google Gemini AI (`@google/genai`)

## Quick Start

```bash
# 1. Install all dependencies (root, backend, and frontend)
npm run install:all

# 2. Configure backend/.env (see Environment Setup below)

# 3. Run both backend and frontend concurrently
npm run dev
```

Or run them separately:

```bash
# Terminal 1 - Backend
cd backend
npm start

# Terminal 2 - Frontend
cd frontend
npm run dev
```

- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:4000

## Environment Setup

Create `backend/.env` (you can copy `backend/.env.example`):

```env
JWT_SECRET=your_jwt_secret_here
MONGODB_URI=your_mongodb_connection_string_here
GEMINI_API_KEY=your_gemini_api_key_here
```

No `frontend/.env` file is required for local development.

### Getting API Keys

- **MongoDB:** Create a cluster at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) and copy your connection string into `MONGODB_URI`.
- **Google Gemini:** Create an API key in [Google AI Studio](https://aistudio.google.com) and add it to `GEMINI_API_KEY`.
- **JWT Secret:** Use any strong random string for `JWT_SECRET`.

## Project Structure

```text
PromptToInvoice/
├── backend/
│   ├── config/          # MongoDB connection
│   ├── controllers/     # Auth, invoice, and business profile handlers
│   ├── middleware/      # JWT authentication middleware (requireAuth)
│   ├── models/          # Mongoose schemas (User, Invoice, BusinessProfile)
│   ├── routes/          # Express API routes
│   ├── uploads/         # Uploaded logos, stamps, and signatures (gitignored)
│   ├── .env.example     # Environment variable template
│   └── server.js        # Express server entry point
├── frontend/
│   ├── app/             # Next.js App Router pages (/login, /signup, /app/*)
│   ├── assets/          # Styles and animated UI assets
│   ├── components/      # React UI components
│   ├── context/         # AuthContext (JWT session management)
│   └── lib/             # Client navigation state helpers
├── package.json         # Root scripts (install:all, dev)
└── README.md
```

## API Endpoints

### Auth (`/api/auth`)
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Log in and receive a JWT
- `GET /api/auth/me` - Get current authenticated user (requires `Authorization: Bearer <token>`)

### Invoices (`/api/invoices`, requires auth)
- `GET /api/invoices` - Get all invoices for the logged-in user
- `GET /api/invoices/:id` - Get a single invoice by ID or invoice number
- `POST /api/invoices` - Create an invoice
- `PUT /api/invoices/:id` - Update an invoice
- `DELETE /api/invoices/:id` - Delete an invoice

### Business Profile (`/api/businessProfile`, requires auth)
- `GET /api/businessProfile/me` - Get the user's business profile
- `POST /api/businessProfile` - Create business profile (multipart form-data for `logo`, `stamp`, `signature`)
- `PUT /api/businessProfile/:id` - Update business profile

### AI Generation (`/api/ai`, requires auth)
- `POST /api/ai/generate` - Generate structured invoice JSON from a text prompt

## Security Notes

- Never commit `.env` files to git (`**/.env` is in `.gitignore`).
- All invoice, business profile, and AI generation endpoints are protected by `requireAuth`.

## License

MIT
