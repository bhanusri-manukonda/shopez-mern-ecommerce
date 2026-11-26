# 🛍️ ShopEZ — MERN Stack E-Commerce Platform

### Shop Smarter. Experience Better.

ShopEZ is a full-stack e-commerce web application built using the MERN stack. It provides an interactive shopping experience with product discovery, user authentication, cart and wishlist management, coupon discounts, order workflows, and an administrative dashboard.

![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-Build_Tool-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Runtime-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-Backend-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Customer Storefront](#-customer-storefront)
- [Admin Dashboard](#-admin-dashboard)
- [Technologies Used](#-technologies-used)
- [Technical Skills Demonstrated](#-technical-skills-demonstrated)
- [Project Architecture](#-project-architecture)
- [Installation and Setup](#-installation-and-setup)
- [Demo Accounts](#-demo-accounts)
- [API Endpoints](#-api-endpoints)
- [Preloaded Coupons](#-preloaded-coupons)
- [Design System](#-design-system)
- [Security Considerations](#-security-considerations)
- [Testing](#-testing)
- [Future Enhancements](#-future-enhancements)
- [Developer](#-developer)

---

## 🛍️ About the Project

**ShopEZ** is a full-stack online shopping platform developed using **MongoDB, Express.js, React, and Node.js**.

The application is designed to provide customers with a convenient shopping experience while giving administrators tools to manage products, categories, orders, users, coupons, reviews, and store analytics.

### 🎯 Project Objectives

- Develop a complete MERN stack e-commerce application.
- Build a responsive and interactive shopping interface.
- Implement JWT-based authentication.
- Create REST APIs for core e-commerce operations.
- Manage application data using MongoDB and Mongoose.
- Develop administrative tools for store management.
- Apply practical full-stack development concepts.

## ✨ Features

### 🛒 Customer Shopping Experience

- Browse products and categories.
- Search and filter product listings.
- Sort products using supported criteria.
- View detailed product information.
- Access product reviews and price history.
- Add, update, and remove cart items.
- Save products to a wishlist.
- Apply eligible discount coupons.
- Complete a multi-step checkout workflow.
- View order history and order details.
- Manage profile information and addresses.

### 🔐 Authentication and Account Management

- User registration and login.
- JWT-based authentication.
- Password hashing with bcryptjs.
- Current-user information retrieval.
- Profile and password management.
- Administrative access controls.

### 🏷️ Coupon and Discount System

- Percentage-based discounts.
- Fixed-value discounts.
- Minimum order requirements.
- Maximum discount limits for supported coupons.
- Coupon validation during shopping.

### 📦 Order Management

- Order creation.
- Customer order history.
- Order detail pages.
- Order status management.
- Order cancellation options.
- Administrative order management.

### 🖼️ Image Management

- Multer-based file upload handling.
- Local image storage.
- Optional Cloudinary integration.
- Product image management through the admin interface.

### 📊 Administrative Analytics

- Dashboard performance indicators.
- Revenue and order charts.
- Top product information.
- Product and category management.
- Customer management.
- Coupon and review administration.
- Order management.
- Store settings.

---

## 🛍️ Customer Storefront

| Page | Route | Description |
|---|---|---|
| Home | `/` | Hero banners, flash deals, and trending products |
| Products | `/products` | Product listings, search, and filters |
| Product Details | `/products/:slug` | Product information and reviews |
| Shopping Cart | `/cart` | Manage cart items and coupons |
| Wishlist | `/wishlist` | Manage saved products |
| Checkout | `/checkout` | Multi-step checkout workflow |
| My Orders | `/orders` | Order history and tracking |
| Order Details | `/orders/:id` | View order information |
| Profile | `/profile` | Manage profile and addresses |
| Authentication | `/login` | Login and related account routes |

## ⚙️ Admin Dashboard

The admin dashboard provides centralized management of store operations.

| Module | Route | Description |
|---|---|---|
| Dashboard | `/admin` | KPIs, charts, and top products |
| Products | `/admin/products` | Product management and uploads |
| Categories | `/admin/categories` | Manage categories |
| Banners | `/admin/banners` | Manage promotional banners |
| Orders | `/admin/orders` | Manage customer orders |
| Users | `/admin/users` | Manage users |
| Coupons | `/admin/coupons` | Manage discount coupons |
| Reviews | `/admin/reviews` | Moderate product reviews |
| Analytics | `/admin/analytics` | View store analytics |
| Settings | `/admin/settings` | Manage store settings |

*Confirm that the listed pages and operations exist in the actual project before treating every route as implemented.*

---

## 🛠️ Technologies Used

### Frontend

| Technology | Purpose |
|---|---|
| React 18 | User interface |
| Vite | Development and build tooling |
| Tailwind CSS v4 | Styling |
| Framer Motion | Animations |
| React Router v6 | Client-side routing |
| React Hook Form | Form management |
| Chart.js | Data visualization |
| Lucide React | Icons |
| React Hot Toast | Notifications |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| Mongoose | Database modeling |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Multer | File uploads |
| Cloudinary | Optional cloud image storage |
| Helmet | HTTP security headers |
| Morgan | HTTP request logging |

### Development Tools

- Git
- GitHub
- Visual Studio Code
- npm

---

## 🧠 Technical Skills Demonstrated

**Frontend Development**
- React components and reusable UI.
- Client-side routing.
- Form handling and validation.
- Responsive interface development.
- Product filtering and sorting.

**Backend Development**
- Express.js REST APIs.
- Authentication and authorization.
- Request and response handling.
- File upload integration.
- Error handling.

**Database Management**
- MongoDB database operations.
- Mongoose data modeling.
- Managing users, products, and orders.
- Handling application data relationships.

**E-Commerce Development**
- Shopping cart operations.
- Wishlist management.
- Coupon validation.
- Checkout workflows.
- Order management.
- Administrative operations.

**Software Engineering**
- Modular application development.
- Environment configuration.
- Debugging and dependency management.
- Git and GitHub version control.

---

## 🏗️ Project Architecture

ShopEZ follows a client-server architecture. The React frontend communicates with the Express backend through REST APIs, while MongoDB stores application data through Mongoose.

```text
                 CUSTOMER / ADMIN
                        |
                        v
                React Frontend
                        |
                   REST APIs
                        |
                        v
                Express Backend
                        |
                    Mongoose
                        |
                        v
                    MongoDB
                        |
              Optional Image Storage
                        |
                        v
                   Cloudinary
```

| Layer | Responsibility |
|---|---|
| Frontend | User interface and interactions |
| Backend | Business logic, APIs, and authorization |
| Database | Persistent application data |
| Image Storage | Local or optional cloud image storage |

---

## 🚀 Installation and Setup

### 1. Prerequisites

Install the following:

- [Node.js](https://nodejs.org/)
- npm
- [MongoDB](https://www.mongodb.com/try/download/community) or MongoDB connection string
- [Git](https://git-scm.com/)

### 2. Clone the Repository

```bash
git clone https://github.com/bhanusri-manukonda/shopez-mern-ecommerce.git

cd shopez-mern-ecommerce
```

### 3. Install Dependencies

**Backend**

```bash
cd server
npm install
```

**Frontend**

Open another terminal from the project root:

```bash
cd client
npm install
```

### 4. Configure Environment Variables

Create the following environment files.

**Backend — `server/.env`**

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/shopez
JWT_SECRET=your_long_random_secret
CLIENT_URL=http://localhost:5173
```

**Frontend — `client/.env`**

```env
VITE_API_URL=http://localhost:5000/api
```

Make sure MongoDB is running and the connection string is correct.

Never commit environment files or private credentials to GitHub.

### 5. Seed Demo Data

From the project root:

```bash
cd server
npm run seed
```

The supplied seed configuration is expected to create:

- 16 products.
- 7 categories.
- 3 coupons.
- 3 hero banners.
- One administrator account.
- One customer account.

Check the seed script before running it against a database containing existing data.

### 6. Start the Backend

```bash
cd server
npm run dev
```

Expected backend address:

`http://localhost:5000`

### 7. Start the Frontend

Open a second terminal:

```bash
cd client
npm run dev
```

Expected frontend address:

`http://localhost:5173`

### 8. Open the Application

Visit:

**http://localhost:5173**

Both frontend and backend servers must be running.

*The commands above assume your project contains `client` and `server` folders and the specified npm scripts. Verify them against your package.json files.*

---

## 🔑 Demo Accounts

If these accounts are created by your seed script, use the following credentials for local development:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@shopez.com` | `admin123` |
| Customer | `customer@shopez.com` | `customer123` |

⚠️ These are development credentials only. Never use default demo passwords in production.

---

## 🔌 API Endpoints

The backend API is organized around authentication, products, categories, carts, wishlists, orders, administration, and image uploads.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Retrieve current user |

### Products and Categories

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Retrieve products |
| GET | `/api/products/:id` | Retrieve a product |
| POST | `/api/products` | Create a product |
| GET | `/api/categories` | Retrieve categories |

Example:

```text
/api/products?keyword=phone&category=electronics&sort=price&page=1
```

### Cart

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/cart` | Retrieve cart |
| POST | `/api/cart` | Add or update cart item |
| DELETE | `/api/cart/:itemId` | Remove cart item |
| POST | `/api/cart/apply-coupon` | Apply coupon |

### Wishlist

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/wishlist` | Retrieve wishlist |
| POST | `/api/wishlist` | Add or update wishlist items |

### Orders

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/orders` | Create an order |
| GET | `/api/orders/my` | Retrieve customer orders |

### Administration

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/admin/dashboard` | Retrieve dashboard data |
| GET | `/api/admin/orders` | Retrieve order data |
| GET | `/api/admin/users` | Retrieve user data |
| GET | `/api/admin/analytics` | Retrieve analytics |
| POST | `/api/upload` | Upload an image |

*Verify endpoint paths, methods, request formats, and permissions against your backend source code.*

---

## 🎟️ Preloaded Coupons

The supplied seed configuration includes these coupon codes:

| Coupon Code | Discount | Minimum Order |
|---|---|---:|
| `WELCOME10` | 10% off, maximum ₹200 | ₹500 |
| `FLAT200` | ₹200 off | ₹2,000 |
| `ELEC15` | 15% off, maximum ₹1,500 | ₹5,000 |

Coupon availability and final discounts depend on backend validation rules.

---

## 🎨 Design System

ShopEZ uses a consistent visual design system to maintain a unified interface.

| Design Token | Value |
|---|---|
| Primary Blue | `#2563EB` |
| Secondary Indigo | `#4F46E5` |
| Accent Orange | `#F97316` |
| Success Green | `#22C55E` |
| Danger Red | `#EF4444` |
| Background | `#F8FAFC` |
| Heading Font | Poppins |
| Body Font | Inter |
| Card Border Radius | `16px` |

### Design Principles

- Consistent color usage.
- Clear visual hierarchy.
- Reusable interface components.
- Responsive layouts.
- Meaningful interaction feedback.
- Consistent styling across customer and admin pages.

---

## 🔒 Security Considerations

The project includes security-related technologies and configuration options such as:

- JWT-based authentication.
- Password hashing with bcryptjs.
- Helmet security headers.
- Environment variables for sensitive configuration.
- Administrative access restrictions.
- Configurable frontend origin.

Before production deployment:

- Use a strong, randomly generated JWT secret.
- Never commit `.env` files or credentials.
- Enforce authorization on protected backend endpoints.
- Validate user input and uploaded files.
- Configure production CORS settings.
- Use HTTPS.
- Replace default demo passwords.
- Review token expiration and storage practices.
- Configure file upload limits and permissions.

The presence of security libraries alone does not guarantee application security.

---

## 🧪 Testing

Recommended testing and validation areas:

| Area | Verification |
|---|---|
| Authentication | Registration, login, protected routes |
| Products | Search, filtering, sorting |
| Cart | Add, update, remove items |
| Coupons | Valid and invalid coupon cases |
| Wishlist | Add and remove products |
| Orders | Creation, history, status updates |
| Administration | Product, category, and user management |
| Image Uploads | File validation and storage |
| Analytics | Dashboard and chart rendering |
| UI | Responsive layout and browser errors |

*Only report tests as passing after actually executing them.*

---

## 🚧 Future Enhancements

Potential improvements for future versions:

- [ ] Add automated frontend and backend tests.
- [ ] Document APIs using OpenAPI.
- [ ] Integrate a payment gateway.
- [ ] Add email notifications for order updates.
- [ ] Improve accessibility and keyboard navigation.
- [ ] Add product recommendation functionality.
- [ ] Introduce Docker-based development.
- [ ] Configure a CI/CD pipeline.
- [ ] Deploy the application.
- [ ] Add live application screenshots and a demo link.

---

## 👩‍💻 Developer

### Bhanusri Manukonda

Computer Science and Engineering | Aspiring Software Developer

[![GitHub](https://img.shields.io/badge/GitHub-bhanusri--manukonda-181717?style=for-the-badge&logo=github)](https://github.com/bhanusri-manukonda)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/bhanusri-manukonda-2a30233b3/)

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-6C63FF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://dulcet-semolina-aac8d1.netlify.app/)

---

## 📌 Project Purpose

ShopEZ demonstrates the practical application of full-stack web development through an e-commerce use case.

It brings together frontend development, REST API integration, database management, authentication, business logic, and administrative workflows in one application.

**ShopEZ — Browse Products. Shop with Ease. Manage with Confidence.**

⭐ If you find this project interesting, consider giving the repository a star!
