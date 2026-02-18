 Products Catalog Management

A RESTful Backend API for managing products with authentication using Node.js, Express, MongoDB, and JWT.

 Features:

User Registration
User Login with JWT Authentication
Protected Routes
Add New Products
Get All Products
MongoDB Atlas Database Integration
Error Handling Middleware
Input Validation using express-validator

🛠 Tech Stack:

Node.js
Express.js
MongoDB Atlas
Mongoose
JSON Web Token (JWT)
express-validator
Thunder Client / Postman (for testing)

📁 Project Structure:
products-catalog-api/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── authController.js
│   └── productController.js
│
├── middleware/
│   ├── authMiddleware.js
│   ├── errorMiddleware.js
│   └── validateMiddleware.js
│
├── models/
│   ├── User.js
│   └── Product.js
│
├── routes/
│   ├── authRoutes.js
│   └── productRoutes.js
│
├── .env
├── server.js
└── package.json

⚙️ Installation & Setup ::

1️⃣ Clone the Repository
git clone <your-repository-link>
cd products-catalog-management

2️⃣ Install Dependencies
npm install

3️⃣ Create a .env File
    Create a .env file in the root folder and add:

      PORT=5000
      MONGO_URI=your_mongodb_connection_string
      JWT_SECRET=your_secret_key

4️⃣ Run the Server
node server.js

OR (if using nodemon):
npm run dev

Server will run on:
http://localhost:5000

🔐 API Endpoints
🔹 Authentication Routes
Register User
POST /api/auth/register

Body (JSON):

{
  "name": "xyz",
  "email": "xyz@gmail.com",
  "password": "123456"
}

Login User
POST /api/auth/login

Response:
{
  "token": "JWT_TOKEN"
}

📦 Product Routes (Protected)

Requires Bearer Token in Authorization header

Add Product
POST /api/products


Body:
{
  "name": "iPhone 15",
  "price": 80000,
  "description": "Latest Apple mobile",
  "category": "Electronics",
  "stock": 10
}

Get All Products
GET /api/products

🔑 Authentication

After login, copy the JWT token and add it in:

Authorization → Bearer Token → Paste Token

For all protected routes.

🧪 Testing the API
You can test this API using:

Thunder Client (VS Code extension)
Postman
