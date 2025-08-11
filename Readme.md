# Express.js Authentication System - Complete Learning Guide

## 📚 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Project Structure](#project-structure)
- [Core Concepts Explained](#core-concepts-explained)
- [API Endpoints](#api-endpoints)
- [Security Best Practices](#security-best-practices)
- [Testing Your API](#testing-your-api)
- [Common Issues & Troubleshooting](#common-issues--troubleshooting)
- [Advanced Features](#advanced-features)
- [Deployment Guide](#deployment-guide)

## 🎯 Overview

This project demonstrates a complete authentication system built with Express.js, MongoDB, and JWT (JSON Web Tokens). It's designed as a learning resource to understand modern web authentication patterns, security practices, and API development.

### What You'll Learn

- **Authentication Flow**: Registration, login, and token-based authentication
- **Security Practices**: Password hashing, JWT implementation, and middleware protection
- **Database Integration**: MongoDB with Mongoose ODM
- **API Development**: RESTful endpoints with proper error handling
- **Middleware**: Custom authentication middleware for route protection

## 🔧 Prerequisites

Before starting, ensure you have:

- **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
- **MongoDB** account - [Sign up here](https://www.mongodb.com/cloud/atlas)
- **Postman** or similar API testing tool - [Download here](https://www.postman.com/)
- Basic knowledge of JavaScript and HTTP concepts

## 🚀 Installation & Setup

### Step 1: Clone and Install Dependencies

```bash
# Clone the repository
git clone <your-repo-url>
cd express-auth

# Install dependencies
npm install
```

### Step 2: Install Required Packages

```bash
npm install express bcryptjs jsonwebtoken mongoose dotenv cors helmet
```

**Package Explanations:**

- **express**: Web framework for Node.js
- **bcryptjs**: Password hashing library (more secure than plain text)
- **jsonwebtoken**: JWT creation and verification
- **mongoose**: MongoDB object modeling tool
- **dotenv**: Environment variable management
- **cors**: Cross-Origin Resource Sharing middleware
- **helmet**: Security middleware for Express

### Step 3: Environment Configuration

Create a `.env` file in your project root:

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key_here
NODE_ENV=development
```

### Step 4: Database Setup

1. Create a MongoDB Atlas account
2. Create a new cluster
3. Get your connection string
4. Replace `your_mongodb_connection_string` in your `.env` file

## 📁 Project Structure

```
express-auth/
├── app.js                 # Main application file
├── database.js           # Database connection configuration
├── middleware.js         # Custom middleware functions
├── controllers/          # Route handlers
│   └── authController.js
├── models/              # Database models
│   └── users.js
├── routes/              # API routes
│   └── authRoutes.js
├── package.json
└── README.md
```

## 🧠 Core Concepts Explained

### 1. Authentication vs Authorization

**Authentication** = "Who are you?" (verifying identity)
**Authorization** = "What can you do?" (verifying permissions)

### 2. JWT (JSON Web Tokens)

JWTs are self-contained tokens that carry user information. They consist of three parts:

- **Header**: Algorithm and token type
- **Payload**: User data (claims)
- **Signature**: Verification signature

**Example JWT Structure:**

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJpYXQiOjE2MzQ1Njc4OTB9.signature
```

### 3. Password Hashing

Never store passwords in plain text! We use bcryptjs to hash passwords:

```javascript
// Hashing a password
const hashedPassword = await bcrypt.hash(plainPassword, 10);

// Comparing passwords
const isMatch = await bcrypt.compare(plainPassword, hashedPassword);
```

**Why bcrypt?**

- **Salt**: Adds random data to prevent rainbow table attacks
- **Cost Factor**: Makes brute force attacks computationally expensive
- **Adaptive**: Can be made slower as computers get faster

### 4. Middleware Pattern

Middleware functions process requests before they reach route handlers:

```javascript
// Authentication middleware
const verifyToken = (req, res, next) => {
  // Verify JWT token
  // Add user data to request object
  // Call next() to continue or send error response
};
```

## 🔌 API Endpoints

### 1. User Registration

```http
POST /api/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securePassword123"
}
```

**Response:**

```json
{
  "message": "User registered successfully"
}
```

### 2. User Login

```http
POST /api/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "securePassword123"
}
```

**Response:**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 3. Get User Profile (Protected Route)

```http
GET /api/user
Authorization: Bearer <your_jwt_token>
```

**Response:**

```json
{
  "username": "john_doe",
  "email": "john@example.com"
}
```

## 🔒 Security Best Practices

### 1. Environment Variables

Never hardcode sensitive information:

```javascript
// ❌ Bad
const secret = "my_secret_key";

// ✅ Good
const secret = process.env.JWT_SECRET;
```

### 2. Input Validation

Always validate user input:

```javascript
// Add validation middleware
const { body, validationResult } = require("express-validator");

app.post(
  "/api/register",
  [
    body("email").isEmail().normalizeEmail(),
    body("password").isLength({ min: 6 }),
    body("username").isLength({ min: 3 }),
  ],
  (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    // Continue with registration
  }
);
```

### 3. Rate Limiting

Prevent brute force attacks:

```javascript
const rateLimit = require("express-rate-limit");

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // limit each IP to 5 requests per windowMs
  message: "Too many login attempts, please try again later",
});

app.use("/api/login", loginLimiter);
```

### 4. HTTPS Only

In production, always use HTTPS:

```javascript
if (process.env.NODE_ENV === "production") {
  app.use((req, res, next) => {
    if (req.header("x-forwarded-proto") !== "https") {
      res.redirect(`https://${req.header("host")}${req.url}`);
    } else {
      next();
    }
  });
}
```

## 🧪 Testing Your API

### Using Postman

1. **Test Registration:**

   - Method: POST
   - URL: `http://localhost:3000/api/register`
   - Headers: `Content-Type: application/json`
   - Body: Raw JSON

   ```json
   {
     "username": "testuser",
     "email": "test@example.com",
     "password": "password123"
   }
   ```

2. **Test Login:**

   - Method: POST
   - URL: `http://localhost:3000/api/login`
   - Headers: `Content-Type: application/json`
   - Body: Raw JSON

   ```json
   {
     "email": "test@example.com",
     "password": "password123"
   }
   ```

3. **Test Protected Route:**
   - Method: GET
   - URL: `http://localhost:3000/api/user`
   - Headers: `Authorization: Bearer <token_from_login>`

### Using cURL

```bash
# Register
curl -X POST http://localhost:3000/api/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","password":"password123"}'

# Login
curl -X POST http://localhost:3000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# Get user profile (replace TOKEN with actual token)
curl -X GET http://localhost:3000/api/user \
  -H "Authorization: Bearer TOKEN"
```

## 🐛 Common Issues & Troubleshooting

### 1. MongoDB Connection Issues

**Error**: "MongoNetworkError: connect ECONNREFUSED"
**Solution**:

- Check your connection string
- Ensure MongoDB Atlas IP whitelist includes your IP
- Verify network connectivity

### 2. JWT Token Issues

**Error**: "Unauthorized" when accessing protected routes
**Solution**:

- Check token format: `Bearer <token>`
- Verify token hasn't expired
- Ensure JWT_SECRET matches

### 3. Password Hashing Issues

**Error**: "Invalid credentials" on login
**Solution**:

- Ensure bcrypt.compare() is used correctly
- Check password field names in database
- Verify hashing rounds consistency

### 4. CORS Issues

**Error**: "Access to fetch at 'http://localhost:3000' from origin 'http://localhost:3001' has been blocked"
**Solution**:

```javascript
const cors = require("cors");
app.use(
  cors({
    origin: process.env.ALLOWED_ORIGINS?.split(",") || "http://localhost:3000",
  })
);
```

## 🚀 Advanced Features

### 1. Refresh Tokens

Implement token refresh for better security:

```javascript
// Generate refresh token
const refreshToken = jwt.sign(
  { email: user.email, type: "refresh" },
  process.env.REFRESH_TOKEN_SECRET,
  { expiresIn: "7d" }
);

// Store refresh token in database
user.refreshToken = refreshToken;
await user.save();
```

### 2. Password Reset

Add password reset functionality:

```javascript
// Generate reset token
const resetToken = crypto.randomBytes(32).toString("hex");
const resetTokenExpiry = Date.now() + 3600000; // 1 hour

user.resetPasswordToken = resetToken;
user.resetPasswordExpires = resetTokenExpiry;
await user.save();
```

### 3. Email Verification

Implement email verification:

```javascript
// Send verification email
const verificationToken = jwt.sign(
  { email: user.email },
  process.env.JWT_SECRET,
  { expiresIn: "24h" }
);

// Update user model to include verification status
const userSchema = new mongoose.Schema({
  email: { type: String, required: true, unique: true },
  isVerified: { type: Boolean, default: false },
  verificationToken: String,
});
```

### 4. Role-Based Access Control

Add user roles and permissions:

```javascript
const userSchema = new mongoose.Schema({
  username: String,
  email: String,
  password: String,
  role: { type: String, enum: ["user", "admin", "moderator"], default: "user" },
});

// Role-based middleware
const requireRole = (role) => {
  return (req, res, next) => {
    if (req.user.role !== role) {
      return res.status(403).json({ error: "Insufficient permissions" });
    }
    next();
  };
};
```

## 🌐 Deployment Guide

### 1. Environment Setup

```bash
# Set production environment variables
NODE_ENV=production
PORT=3000
MONGODB_URI=your_production_mongodb_uri
JWT_SECRET=your_production_jwt_secret
```

### 2. Process Management

Use PM2 for production process management:

```bash
npm install -g pm2
pm2 start app.js --name "auth-api"
pm2 startup
pm2 save
```

### 3. Reverse Proxy (Nginx)

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### 4. SSL Certificate

Use Let's Encrypt for free SSL:

```bash
sudo apt-get install certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
```

## 📚 Additional Learning Resources

### Documentation

- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [JWT.io](https://jwt.io/)
- [bcryptjs Documentation](https://github.com/dcodeIO/bcrypt.js/)

### Security Resources

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [JWT Security Best Practices](https://auth0.com/blog/a-look-at-the-latest-draft-for-jwt-bcp/)
- [Password Security Guidelines](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#implement-proper-password-strength-controls)

### Testing Resources

- [Jest Testing Framework](https://jestjs.io/)
- [Supertest for API Testing](https://github.com/visionmedia/supertest)
- [Postman Learning Center](https://learning.postman.com/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Express.js team for the amazing framework
- MongoDB team for the database
- All contributors to the open-source packages used

---

**Happy Coding! 🚀**

If you found this guide helpful, please give it a ⭐ and share it with others learning authentication!

```

// Importing required modules
const express = require('express');
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');

// Creating an Express application instance
const app = express();
const PORT = 3000;

// Connect to MongoDB database
mongoose.connect('mongodb://localhost:27017/mydatabase');
.then(() => {
  console.log('Connected to MongoDB');
})
.catch((error) => {
  console.error('Error connecting to MongoDB:', error);
});

// Define a schema for the User collection
const userSchema = new mongoose.Schema({
  username: String,
  email: String,
  password: String
});

// Create a User model based on the schema
const User = mongoose.model('User', userSchema);

// Middleware to parse JSON bodies
app.use(express.json());

// Middleware for JWT validation
const verifyToken = (req, res, next) => {
  const token = req.headers['authorization'];
  if (!token) {
    return res.status(401).json({ error: 'Unauthorized' });
  }

  jwt.verify(token, 'secret', (err, decoded) => {
    if (err) {
      return res.status(401).json({ error: 'Unauthorized' });
    }
    req.user = decoded;
    next();
  });
};

// Route to register a new user
app.post('/api/register', async (req, res) => {
  try {
    // Check if the email already exists
    const existingUser = await User.findOne({ email: req.body.email });
    if (existingUser) {
      return res.status(400).json({ error: 'Email already exists' });
    }

    // Hash the password
    const hashedPassword = await bcrypt.hash(req.body.password, 10);

    // Create a new user
    const newUser = new User({
      username: req.body.username,
      email: req.body.email,
      password: hashedPassword
    });

    await newUser.save();
    res.status(201).json({ message: 'User registered successfully' });
  } catch (error) {
    res.status(500).json({ error: 'Internal server error' });
  }
});

// Route to authenticate and log in a user
app.post('/api/login', async (req, res) => {
  try {
    // Check if the email exists
    const user = await User.findOne({ email: req.body.email });
    if (!user) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }

    // Compare passwords
    const passwordMatch = await bcrypt.compare(req.body.password, user.password);
    if (!passwordMatch) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }

    // Generate JWT token
    const token = jwt.sign({ email: user.email }, 'secret');
    res.status(200).json({ token });
  } catch (error) {
    res.status(500).json({ error: 'Internal server error' });
  }
});

// Protected route to get user details
app.get('/api/user', verifyToken, async (req, res) => {
  try {
    // Fetch user details using decoded token
    const user = await User.findOne({ email: req.user.email });
    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }
    res.status(200).json({ username: user.username, email: user.email });
  } catch (error) {
    res.status(500).json({ error: 'Internal server error' });
  }
});

// Default route
app.get('/', (req, res) => {
  res.send('Welcome to my User Registration and Login API!');
});

// Start the server
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```
