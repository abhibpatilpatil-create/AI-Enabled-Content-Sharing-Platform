# 🩸 Akatsuki's Draft — AI-Enabled Content Sharing Platform

> Backend REST API built for **Nodevember 4.0**.
> Users write posts, admins moderate them, and Google Gemini AI helps improve the content.

---

## ✨ Features

- 🔐 **Authentication** — Register / login with JWT, passwords hashed with bcrypt
- 👥 **Role-based access** — `user` and `admin` roles
- 📝 **Post management** — Create drafts, submit for approval, update, delete
- ✅ **Admin moderation** — Review pending posts, approve or reject them
- 🤖 **AI content improvement** — Improve a post's content using Google Gemini
- 🖼️ **File uploads** — Handled with Multer, served from `/uploads`
- ☁️ **Serverless ready** — Runs locally with Node and deploys to Vercel
- 🛡️ **Centralized error handling** — Custom `notFound` and `errorHandler` middleware

---

## 🧰 Tech Stack

| Layer        | Technology                       |
| ------------ | -------------------------------- |
| Runtime      | Node.js                          |
| Framework    | Express 5                        |
| Database     | MongoDB Atlas + Mongoose 9       |
| Auth         | JSON Web Tokens + bcryptjs       |
| AI           | `@google/generative-ai` (Gemini) |
| File Uploads | Multer                           |
| Logging      | Morgan                           |
| Config       | dotenv                           |
| Dev tooling  | Nodemon                          |
| Deployment   | Vercel (serverless)              |

---

## 📁 Project Structure

```
.
├── api/
│   └── index.js            # Vercel serverless entry point
├── src/              
│   ├── config/
│   │   ├── gemini.js
│   │   └── db.js           
│   ├── controller
│   │   ├── adminController.js
│   │   ├── aiController.js
│   │   ├── authController.js
│   │   └── postController.js         
│   ├── middlewares/
│   │    ├── authMiddleware.js
│   │    ├── errorMiddleware.js
│   │    └── uploadMiddleware.js
│   ├── model/
│   │    ├── post.js
│   │    └── user.js
│   └── routes/
│       ├── adminRoutes.js
│       ├── aiRoutes.js
│       ├── authRoutes.js
│       └── postRoutes.js  
├── uploads/                
├── server.js               
├── vercel.json             
├── postman_collection.json # Ready-to-import API tests
├── package.json
└── .gitignore
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ (20+ recommended)
- A MongoDB database (e.g. [MongoDB Atlas](https://www.mongodb.com/atlas))
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. Install dependencies
npm install

# 3. Create your environment file
touch .env
```

### Environment Variables

Create a `.env` file in the project root (it is git-ignored, **never commit it**):

```env
PORT=5000
NODE_ENV=development

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_key
JWT_EXPIRES_IN=7d

GEMINI_API_KEY=your_gemini_api_key
```

> ⚠️ Make sure these variable names match what your code actually reads (`src/config/db.js`, auth controllers, AI controller).

### Run the project

```bash
# Development (auto-reload)
npm run dev

# Production
npm start
```

Server starts at **http://localhost:5000**

---

## 📡 API Reference

Protected routes need this header:

```
Authorization: Bearer <your_jwt_token>
```

### Health

| Method | Endpoint | Description                          |
| ------ | -------- | ------------------------------------ |
| GET    | `/`      | Server + database status, route list |

### 🔐 Authentication

| Method | Endpoint         | Access | Description                  |
| ------ | ---------------- | ------ | ---------------------------- |
| POST   | `/auth/register` | Public | Register a new user or admin |
| POST   | `/auth/login`    | Public | Login and receive a JWT      |
| GET    | `/auth/me`       | Auth   | Get logged-in user's profile |

### 📝 Posts

| Method | Endpoint          | Access | Description                          |
| ------ | ----------------- | ------ | ------------------------------------ |
| POST   | `/posts`          | User   | Create a post (`draft` or `pending`) |
| GET    | `/posts`          | Auth   | List all **approved** posts          |
| GET    | `/posts/my-posts` | User   | List your own posts and drafts       |
| GET    | `/posts/:id`      | Auth   | Get a post by ID                     |
| PATCH  | `/posts/:id`      | Owner  | Update your post                     |
| DELETE | `/posts/:id`      | Owner  | Delete your post                     |

### 🛡️ Admin

| Method | Endpoint                   | Access | Description                |
| ------ | -------------------------- | ------ | -------------------------- |
| GET    | `/admin/posts/pending`     | Admin  | View posts awaiting review |
| PATCH  | `/admin/posts/approve/:id` | Admin  | Approve a post             |
| PATCH  | `/admin/posts/reject/:id`  | Admin  | Reject a post              |

### 🤖 AI

| Method | Endpoint              | Access | Description                          |
| ------ | --------------------- | ------ | ------------------------------------ |
| POST   | `/ai/improve/:postId` | User   | Improve a post's content with Gemini |

---

## 🧪 Example Requests

**Register**

```json
POST /auth/register
{
  "name": "Itachi Uchiha",
  "email": "itachi@akatsuki.com",
  "password": "password123",
  "role": "user"
}
```

**Login**

```json
POST /auth/login
{
  "email": "itachi@akatsuki.com",
  "password": "password123"
}
```

**Create a post**

```json
POST /posts
{
  "title": "Architecting High-Throughput Node.js Microservices",
  "description": "A practical guide to event loops, worker threads and memory optimization.",
  "content": "Building fast backend services requires understanding Node.js non-blocking I/O...",
  "category": "Technology",
  "image": "https://images.unsplash.com/photo-1558494949-ef010cbdcc31",
  "status": "draft"
}
```

**Improve with AI**

```
POST /ai/improve/<postId>
Authorization: Bearer <token>
```

---

## 🔄 Post Workflow

```
draft ──► pending ──► approved   (visible in GET /posts)
                 └──► rejected
```

1. A user creates a post as `draft` (private) or `pending` (submitted).
2. An admin reviews it under `/admin/posts/pending`.
3. Approved posts become publicly visible. Rejected posts stay hidden.
4. At any point the author can use the AI endpoint to polish the content.

---

## 📬 Postman Collection

A ready-to-use collection is included: **`postman_collection.json`**

1. Open Postman → **Import** → select the file.
2. Collection variables: `baseUrl`, `userToken`, `adminToken`, `postId`.
3. Run **Register → Login**, paste the tokens into `userToken` / `adminToken`, then try the other requests.

---

## ☁️ Deploying to Vercel

The project is already configured for Vercel:

- `api/index.js` exports a serverless handler that connects to MongoDB and passes requests to Express.
- `vercel.json` rewrites every route to that handler.

Steps:

1. Push the repo to GitHub.
2. Import it at [vercel.com/new](https://vercel.com/abhibpatilpatil-5502).
3. Add all environment variables (`MONGO_URI`, `JWT_SECRET`, `GEMINI_API_KEY`, ...) in **Project Settings → Environment Variables**.
4. Deploy 🚀

> **Note:** Vercel's filesystem is ephemeral, so files saved by Multer to `/uploads` will **not persist** in production. Use cloud storage (Cloudinary, S3) for real deployments.
>
> Also allow Vercel's access in MongoDB Atlas **Network Access** (e.g. `0.0.0.0/0`).

---

## 🔒 Security Notes

- `.env` and `uploads/` are git-ignored — never push secrets.
- Passwords are hashed with bcrypt.
- Use a long, random `JWT_SECRET` in production.
- Restrict `cors()` to your frontend's domain in production.
- The sample collection registers an admin via the `role` field — fine for a demo, risky in production.

---

## 🗺️ Future Improvements

- Rate limiting and request validation
- Pagination and search for posts
- Cloud image storage
- Automated tests

---

## 👤 Author

**Your Name** — [@abhishek patil](https://github.com/abhibpatilpatil-create)

Built for **Nodevember 4.0** 🎉

## 📄 License

Licensed under the ISC License.
