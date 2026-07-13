# 📝 Blogify

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-8B0000?style=for-the-badge&logo=ejs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

A full-featured blog application built with **Node.js**, **Express**, **MongoDB**, and **EJS**. Users can sign up, create blogs, upload images, comment on posts, and manage their profiles.

---

## 📊 Tech Stack Breakdown

| Category | Technologies |
|----------|--------------|
| **Backend** | Node.js, Express.js, MongoDB, Mongoose ODM |
| **Authentication** | JWT, Bcrypt.js, Salt & Pepper |
| **Frontend** | EJS, Bootstrap 5, Custom CSS |
| **File Upload** | Multer |
| **Tools** | Nodemon, Cookie-Parser, Dotenv |

---

## 🧮 Language Breakdown

```
┌─────────────────────────────────────────────────────────────┐
│ JavaScript  ████████████████████████████████████░░  92.0%  │
│ CSS         ████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  4.5%   │
│ EJS         ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  3.0%   │
│ Other       █░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  0.5%   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 Features

```
✅ User Authentication (Signup/Login/Logout)
✅ Create, Read, Update, Delete Blogs
✅ Comment System on Blog Posts
✅ Image Upload using Multer
✅ User Profile Management
✅ JWT-based Authentication
✅ Password Hashing with Salt and Pepper
✅ Responsive UI using Bootstrap 5
```

---

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/blogify.git
cd blogify
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Create .env File

```bash
cat > .env << EOF
PORT=8000
MONGODB_URI=mongodb://localhost:27017/blogify
EOF
```

### 4. Generate Strong Secrets (Recommended)

```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

Copy the output and update JWT_SECRET and PEPPER in .env file.

### 5. Start the Application

```bash
# Development mode
npm run dev

# Production mode
npm start
```

### 6. Access the Application

```
http://localhost:8000
```

---

## 🔒 Environment Variables

| Variable | Description |
|----------|-------------|
| `PORT` | Port on which the server runs |
| `MONGODB_URI` | MongoDB connection string |


---

## 📁 Project Structure

```
Blogify/
├── models/
│   ├── user.js
│   └── blog.js
├── routes/
│   ├── user.js
│   └── blog.js
├── middleware/
│   └── authentication.js
├── views/
│   ├── partials/
│   ├── home.ejs
│   ├── blog.ejs
│   ├── addblog.ejs
│   ├── signin.ejs
│   ├── signup.ejs
│   └── profile.ejs
├── public/
│   ├── css/
│   └── images/
├── services/
│   └── authentication.js
├── uploads/
├── index.js
├── package.json
├── .env
└── README.md
```

---

## 📌 API Routes

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Homepage | No |
| GET | `/user/signup` | Signup Page | No |
| GET | `/user/signin` | Signin Page | No |
| POST | `/user/signup` | Register User | No |
| POST | `/user/signin` | Login User | No |
| GET | `/user/logout` | Logout User | Yes |
| GET | `/user/profile` | User Profile | Yes |
| GET | `/blog/add-new` | Create Blog Page | Yes |
| POST | `/blog` | Create Blog | Yes |
| GET | `/blog/:id` | View Single Blog | No |
| POST | `/blog/comment/:blogId` | Add Comment | Yes |

---

## 👨‍💻 Author

Diya Jain

---

## ⭐ Show Support

If you found this project helpful, please give it a star on GitHub.
