# The-Data-Store-Redux-MongoDB

# 📰 Live Blog Backend

> A production-ready REST API built with **Node.js**, **Express**, and **MongoDB Atlas** — covering all three levels of the Fullstack Developer track.

---

## 🗂️ Project Structure

```
live-blog-backend/
├── config/
│   └── database.js              # MongoDB Atlas connection (Level 1)
├── middleware/
│   └── errorHandler.js          # Centralized error handling
├── models/
│   ├── User.js                  # User schema (Level 3)
│   └── Post.js                  # Post schema with authorId ref (Level 1 & 3)
├── routes/
│   ├── posts.js                 # CRUD + aggregation (Level 2 & 3)
│   └── users.js                 # User CRUD (Level 3)
├── .env.example                 # Environment variable template
├── .gitignore
├── package.json
├── server.js                    # Main entry point
└── LiveBlogAPI.postman_collection.json   # Postman tests
```

---

## ✅ Requirements Coverage

| Requirement | Level | Status |
|---|---|---|
| MongoDB Atlas cluster setup | 1 | ✅ |
| Mongoose connection via URI | 1 | ✅ |
| Post schema (title, content, createdAt) | 1 | ✅ |
| `POST /posts` → `Post.create()` | 2 | ✅ |
| `GET /posts` → `Post.find()` | 2 | ✅ |
| `DELETE /posts/:id` → `Post.findByIdAndDelete()` | 2 | ✅ |
| User schema | 3 | ✅ |
| Post schema with `authorId` reference | 3 | ✅ |
| `.populate()` when fetching posts | 3 | ✅ |
| Top 3 Most Recent Posts (Aggregation) | 3 | ✅ |

---

## 🚀 Setup Guide

### Step 1 — Clone / Download the project

```bash
cd live-blog-backend
```

### Step 2 — Install dependencies

```bash
npm install
```

### Step 3 — Set up MongoDB Atlas

1. Go to [https://www.mongodb.com/atlas](https://www.mongodb.com/atlas) and create a **free account**
2. Click **"Build a Database"** → choose **M0 Free Tier**
3. Set a **username** and **password** (save these!)
4. Under **Network Access**, click **"Add IP Address"** → **"Allow Access from Anywhere"** (`0.0.0.0/0`)
5. Go to **Database → Connect → Drivers** and copy your connection string:
   ```
   mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/
   ```

### Step 4 — Create your `.env` file

```bash
cp .env.example .env
```

Edit `.env` and paste your connection string:

```env
MONGODB_URI=mongodb+srv://youruser:yourpassword@cluster0.xxxxx.mongodb.net/liveblog?retryWrites=true&w=majority
PORT=5000
NODE_ENV=development
```

### Step 5 — Start the server

```bash
# Development (auto-restart on file changes)
npm run dev

# Production
npm start
```

You should see:

```
╔══════════════════════════════════════════╗
║       📰  Live Blog Backend API          ║
╠══════════════════════════════════════════╣
║  Server  : http://localhost:5000          ║
║  Mode    : development                    ║
╚══════════════════════════════════════════╝

✅ MongoDB Atlas Connected!
   Host : cluster0.xxxxx.mongodb.net
   DB   : liveblog
```

---

## 🌐 API Reference

### Base URL
```
http://localhost:5000
```

---

### 📝 Posts

#### `POST /api/posts` — Create a post
```json
// Request Body
{
  "title": "My First Post",
  "content": "This is the content of my post...",
  "authorId": "64a1b2c3d4e5f6a7b8c9d0e1",   // optional (Level 3)
  "tags": ["mongodb", "nodejs"]               // optional
}
```

#### `GET /api/posts` — Get all posts
```
GET /api/posts?page=1&limit=10&tag=mongodb
```
Supports: `page`, `limit`, `tag`, `published` query params.

#### `GET /api/posts/top-recent` — ⭐ Top 3 Most Recent Posts (Level 3)
```
GET /api/posts/top-recent
```
Returns the 3 most recent published posts via MongoDB aggregation pipeline.

#### `GET /api/posts/:id` — Get single post (with author)
```
GET /api/posts/64a1b2c3d4e5f6a7b8c9d0e1
```
Author details are **populated** automatically (Level 3).

#### `PUT /api/posts/:id` — Update a post
```json
{
  "title": "Updated Title",
  "content": "Updated content..."
}
```

#### `DELETE /api/posts/:id` — Delete a post
```
DELETE /api/posts/64a1b2c3d4e5f6a7b8c9d0e1
```

---

### 👤 Users (Level 3)

#### `POST /api/users` — Create a user
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "bio": "Full-stack developer"
}
```

#### `GET /api/users` — Get all users

#### `GET /api/users/:id` — Get user + their posts

#### `PUT /api/users/:id` — Update user

#### `DELETE /api/users/:id` — Delete user (also deletes their posts)

---

## 🧪 Testing with Postman

1. Open Postman
2. Click **Import** → drag and drop `LiveBlogAPI.postman_collection.json`
3. Set the `baseUrl` variable to `http://localhost:5000`
4. Run requests in this order:
   - **Create User** (saves `{{userId}}` automatically)
   - **Create Post with author** (uses `{{userId}}`)
   - **Get All Posts** (observe populated author)
   - **Top 3 Most Recent Posts** (aggregation)
   - **Delete Post** (uses `{{postId}}`)

---

## 🧠 Key Concepts Demonstrated

### Level 1 – Mongoose Schema
```js
const postSchema = new mongoose.Schema({
  title:     { type: String, required: true },
  content:   { type: String, required: true },
  createdAt: { type: Date,   default: Date.now },
});
```

### Level 2 – Live CRUD
```js
// Create
const post = await Post.create({ title, content });

// Read all
const posts = await Post.find();

// Delete
await Post.findByIdAndDelete(id);
```

### Level 3 – Relationships + Populate
```js
// Post schema references User
authorId: { type: mongoose.Schema.Types.ObjectId, ref: 'User' }

// Fetch post WITH author details
const post = await Post.findById(id).populate('authorId', 'name email bio');
```

### Level 3 – Aggregation Pipeline
```js
const topPosts = await Post.aggregate([
  { $match:  { isPublished: true } },
  { $sort:   { createdAt: -1 }    },
  { $limit:  3                    },
  { $lookup: { from: 'users', localField: 'authorId', foreignField: '_id', as: 'author' } },
  { $unwind: { path: '$author', preserveNullAndEmptyArrays: true } },
  { $project: { title: 1, content: 1, 'author.name': 1, createdAt: 1 } },
]);
```

---

## 🛡️ Error Handling

All errors are caught centrally and return a consistent JSON response:

```json
{
  "success": false,
  "error": "Post title is required"
}
```

| Error Type | HTTP Code |
|---|---|
| Validation error | 400 |
| Invalid ObjectId | 400 |
| Duplicate key (email) | 409 |
| Not found | 404 |
| Server error | 500 |

---

*Built for the Fullstack Developer Track – Week: Managing Data with MongoDB Atlas*
