# MarsMeta 🚀

A full-stack **Profile Directory** web app built with the MERN stack. Create, view, edit, and delete user profiles with social links and contact info — all in a clean card-based UI.

**Live Demo:** [marsmeta.onrender.com](https://marsmeta.onrender.com)

---

## ✨ Features

- 📋 View all profiles in a responsive card grid
- ➕ Add new profiles with contact & social details
- ✏️ Edit existing profiles
- 🗑️ Delete profiles with confirmation
- 💀 Skeleton loading animation while fetching data
- 🔗 Social links (LinkedIn, GitHub, Instagram)
- 📞 One-click Call & Email actions

---

## 🛠️ Tech Stack

**Frontend**
- React 19
- React Router v7
- Axios
- React Icons
- Vite 8
- Tailwind CSS

**Backend**
- Node.js
- Express 5
- MongoDB + Mongoose
- dotenv, cors

---

## 📁 Project Structure

```
MarsMeta/
├── client/                  # React frontend
│   └── src/
│       ├── api/             # Axios API calls
│       ├── components/      # ProfileCard component
│       ├── pages/           # ProfilePage, AddProfile, EditProfile
│       ├── styles/          # CSS files
│       ├── App.jsx
│       └── main.jsx
│
└── server/                  # Express backend
    ├── config/              # MongoDB connection
    ├── controller/          # Route handlers
    ├── models/              # Mongoose schemas
    ├── routes/              # API routes
    └── server.js
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js v18+
- MongoDB Atlas account (or local MongoDB)

### 1. Clone the repository

```bash
git clone https://github.com/your-username/MarsMeta.git
cd MarsMeta
```

### 2. Set up the backend

```bash
cd server
npm install
```

Create a `.env` file in the `server/` directory:

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

Start the server:

```bash
npm run dev
```

### 3. Set up the frontend

```bash
cd ../client
npm install
npm run dev
```

The app will be running at `http://localhost:5173`

> **Note:** The API base URL in `client/src/api/profileApi.jsx` is currently hardcoded to the production URL. For local development, update it to `http://localhost:5000/api/profiles`.

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/profiles` | Get all profiles |
| GET | `/api/profiles/:id` | Get a single profile |
| POST | `/api/profiles` | Create a new profile |
| PUT | `/api/profiles/:id` | Update a profile |
| DELETE | `/api/profiles/:id` | Delete a profile |

### Profile Schema

```json
{
  "name": "string (required)",
  "title": "string (required)",
  "description": "string (required)",
  "phone": "string (required)",
  "email": "string (required, unique)",
  "location": "string (required)",
  "photo": "string (URL, optional)",
  "linkedin": "string (optional)",
  "github": "string (optional)",
  "instagram": "string (optional)"
}
```

---

## 📦 Scripts

**Server**
```bash
npm start       # Run in production
npm run dev     # Run with nodemon (hot reload)
```

**Client**
```bash
npm run dev     # Start dev server
npm run build   # Build for production
npm run preview # Preview production build
```

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

[ISC](LICENSE)
