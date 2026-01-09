# 🧾 Retail Billing & Inventory Management System (MERN)

A full-stack web application built using the MERN stack (MongoDB, Express.js, React, Node.js) designed to help retail stores manage billing, inventory, customers, and sales reports in a fast, secure, and organized way.

This system replaces manual billing and stock tracking with a centralized digital platform that ensures accuracy, transparency, and efficiency.

---

## 🚀 Features

### 🔐 User Authentication & Roles

* Secure login using JWT
* Two roles:

  * **Admin (Store Owner)**
  * **Cashier (Billing Staff)**
* Role-based access control

### 📦 Product & Inventory Management

* Add, update, and delete products
* Set price, GST rate, stock quantity, and category
* Low-stock alerts
* Automatic stock updates on every sale

### 💵 Billing System

* Fast product search and cart system
* Automatic GST and total calculation
* Bill generation with multiple items
* Payment mode tracking (Cash / UPI / Card)

### 🧾 Invoice Generation

* Auto-generated invoice for every bill
* Downloadable & printable PDF
* Includes:

  * Items
  * Quantity
  * Tax
  * Total
  * Date and bill number

### 👥 Customer Management

* Store customer phone number and name
* Track purchase history
* Auto-update total spending

### 📊 Sales & Reports (Admin)

* Daily and monthly sales summary
* Top-selling products
* Low-stock product list
* Revenue analytics

---

## 🧠 Why this project?

Most student projects focus on social apps or clones.
This project focuses on **real business software** used by:

* Kirana stores
* Medical shops
* Cafes
* Retail outlets

It demonstrates:

* Backend business logic
* Inventory control
* Financial data handling
* Real-world workflows

---

## 🛠 Tech Stack

| Layer          | Technology                |
| -------------- | ------------------------- |
| Frontend       | React.js                  |
| Backend        | Node.js, Express.js       |
| Database       | MongoDB                   |
| Authentication | JWT                       |
| Styling        | CSS / Tailwind            |
| PDF Generation | Node utility              |
| Deployment     | Render / Vercel / Railway |

---

## 📂 Project Structure

### Backend

```
server/
 ├── models/
 ├── controllers/
 ├── routes/
 ├── middleware/
 ├── utils/
 ├── config/
 └── server.js
```

### Frontend

```
client/
 ├── src/
 │   ├── pages/
 │   ├── components/
 │   ├── api/
 │   └── context/
 └── App.js
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/IshaanTripathi03/retail-billing-system.git
cd retail-billing-system
```

### 2️⃣ Setup Backend

```bash
cd server
npm install
```

Create a `.env` file:

```
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
PORT=5000
```

Run backend:

```bash
npm start
```

---

### 3️⃣ Setup Frontend

```bash
cd client
npm install
npm start
```

Frontend runs on:

```
http://localhost:3000
```

Backend runs on:

```
http://localhost:5000
```

---

## 🔑 Default Roles

| Role    | Access                              |
| ------- | ----------------------------------- |
| Admin   | Products, Reports, Users, Inventory |
| Cashier | Billing & Customer lookup           |

---

## 📈 Future Enhancements

* Barcode scanner support
* Multi-store support
* Online payment gateway
* Cloud backup
* Mobile POS view

---

## 👨‍💻 Author

**Ishaan Tripathi**
Full-Stack Developer | MERN Stack

---
