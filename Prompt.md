# 📰 Live Blog Backend — Project Prompt

## Track
**Fullstack Developers**

## Theme
NoSQL Databases, Cloud Storage, and Object Data Modeling

---

## 🧠 Why This Project?

Saving data to a temporary array variable means all data is lost when the server restarts. Real applications use Databases. This project uses **MongoDB Atlas** — a cloud-hosted NoSQL database — to persist data permanently.

---

## 🎯 Project: The Live Blog Backend

Build a fully functional REST API backend for a Live Blog application using:
- **Node.js** + **Express** — server and routing
- **MongoDB Atlas** — cloud-hosted NoSQL database
- **Mongoose** — Object Data Modeling (ODM) library for MongoDB

---

## 📋 Requirements

### ✅ Level 1 — Beginner

1. **The Database**
   - Create a free account on [MongoDB Atlas](https://www.mongodb.com/atlas)
   - Set up a free M0 cluster

2. **The Connection**
   - Install Mongoose: `npm install mongoose`
   - Connect your Express app to the Atlas cluster using your unique connection string (URI)

3. **The Schema**
   - Create a `Post` model with the following fields:
     - `title` — String
     - `content` — String
     - `createdAt` — Date

---

### ✅ Level 2 — Intermediate

Everything in Level 1, PLUS:

4. **Live CRUD** — Replace mock array logic with real database queries:
   - `POST /posts` → Use `Post.create()` to save data to MongoDB
   - `GET /posts` → Use `Post.find()` to fetch all records
   - `DELETE /posts/:id` → Use `Post.findByIdAndDelete()` to remove a record

5. **Testing**
   - Prove it works using **Postman**

---

### ✅ Level 3 — Advanced

Everything in Level 2, PLUS:

6. **Relationships**
   - Create a `User` schema
   - Modify the `Post` schema to include an `authorId` that references the `User`
   - When fetching a post, use `.populate()` to bring in the author's details

7. **Advanced Aggregation**
   - Write a route that returns the **"Top 3 Most Recent Posts"**
   - Use MongoDB's aggregation pipeline (`$match`, `$sort`, `$limit`, `$lookup`, `$unwind`, `$project`)

---

## 🛠️ Tech Stack

| Technology | Role |
|---|---|
| Node.js | Runtime environment |
| Express.js | Web framework / routing |
| MongoDB Atlas | Cloud NoSQL database |
| Mongoose | ODM — schemas, models, queries |
| dotenv | Environment variable management |
| cors | Cross-origin resource sharing |
| morgan | HTTP request logger |
| Postman | API testing |

---

## 📁 Expected Project Structure

```
live-blog-backend/
├── config/
│   └── database.js          # MongoDB Atlas connection
├── middleware/
│   └── errorHandler.js      # Centralized error handling
├── models/
│   ├── User.js              # User schema (Level 3)
│   └── Post.js              # Post schema with authorId (Level 1 & 3)
├── routes/
│   ├── posts.js             # CRUD + aggregation routes (Level 2 & 3)
│   └── users.js             # User routes (Level 3)
├── .env                     # Environment variables (not committed to git)
├── .env.example             # Template for .env
├── .gitignore
├── package.json
├── server.js                # Main entry point
└── LiveBlogAPI.postman_collection.json
```

---

## 🌐 API Endpoints

### Posts
| Method | Route | Description | Level |
|---|---|---|---|
| POST | `/api/posts` | Create a new post | 2 |
| GET | `/api/posts` | Get all posts | 2 |
| GET | `/api/posts/top-recent` | Top 3 most recent posts (aggregation) | 3 |
| GET | `/api/posts/:id` | Get single post with author (populate) | 3 |
| PUT | `/api/posts/:id` | Update a post | 2 |
| DELETE | `/api/posts/:id` | Delete a post | 2 |

### Users
| Method | Route | Description | Level |
|---|---|---|---|
| POST | `/api/users` | Create a new user | 3 |
| GET | `/api/users` | Get all users | 3 |
| GET | `/api/users/:id` | Get user + their posts | 3 |
| PUT | `/api/users/:id` | Update a user | 3 |
| DELETE | `/api/users/:id` | Delete user + their posts | 3 |

---

## 🧪 Postman Testing Checklist

To prove the API works, test the following in Postman:

- [ ] `POST /api/users` — Create a user, copy the returned `_id`
- [ ] `POST /api/posts` — Create a post (with and without `authorId`)
- [ ] `GET /api/posts` — See all posts with populated author details
- [ ] `GET /api/posts/top-recent` — Verify aggregation returns max 3 posts
- [ ] `GET /api/posts/:id` — See single post with author object inside
- [ ] `PUT /api/posts/:id` — Update a post's title or content
- [ ] `DELETE /api/posts/:id` — Delete a post, confirm it's gone
- [ ] `GET /api/users/:id` — See a user plus all their posts

---

## 🔑 Key Concepts

### Mongoose Schema (Level 1)
```js
const postSchema = new mongoose.Schema({
  title:     { type: String, required: true },
  content:   { type: String, required: true },
  createdAt: { type: Date,   default: Date.now },
});
```

### Live CRUD Queries (Level 2)
```js
await Post.create({ title, content });           // Create
await Post.find();                               // Read all
await Post.findByIdAndDelete(id);               // Delete
```

### Relationships + Populate (Level 3)
```js
// Reference in schema
authorId: { type: mongoose.Schema.Types.ObjectId, ref: 'User' }

// Fetch with author details
await Post.findById(id).populate('authorId', 'name email bio');
```

### Aggregation Pipeline (Level 3)
```js
await Post.aggregate([
  { $match:   { isPublished: true }                                             },
  { $sort:    { createdAt: -1 }                                                 },
  { $limit:   3                                                                 },
  { $lookup:  { from: 'users', localField: 'authorId',
                foreignField: '_id', as: 'author' }                             },
  { $unwind:  { path: '$author', preserveNullAndEmptyArrays: true }             },
  { $project: { title: 1, content: 1, 'author.name': 1, createdAt: 1 }         },
]);
```

---

## ⚙️ Setup Instructions

```bash
# 1. Install dependencies
npm install

# 2. Create your .env file
cp .env.example .env
# Then paste your MongoDB Atlas URI into .env

# 3. Start the development server
npm run dev
```

---

*Fullstack Developer Track — Week: Managing Data | Theme: NoSQL Databases, Cloud Storage, and Object Data Modeling*
