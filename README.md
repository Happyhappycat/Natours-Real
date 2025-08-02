# 🌍 Natours API — Tour Booking Backend

> A robust and scalable RESTful API for managing tours, users, bookings, and reviews — built with Node.js, Express, MongoDB, and Mongoose 💚

---

## 🚀 Features

- 🧭 CRUD operations for **Tours**, **Users**, **Reviews**, and **Bookings**
- 📊 Advanced filtering, sorting, pagination, and field limiting
- 🗺️ Geo-spatial queries — find tours within a radius 📍
- 🔒 Secure authentication & authorization with JWT
- 📈 Image upload & processing with `multer` and `sharp`
- 🌐 Fully structured MVC architecture with error handling
- 🧪 Centralized error handling and async error wrappers
- 📬 Email notifications with SendGrid & Nodemailer (if configured)

---

## 📁 Project Structure

Natours-Real/
│
├── controllers/ # Route handlers (tours, users, auth, etc.)
├── models/ # Mongoose models
├── routes/ # Express route definitions
├── public/ # Static files (HTML, CSS, JS)
├── utils/ # Utility classes and helpers
├── config.env # Environment variables (keep secret!)
├── server.js # Entry point
└── app.js # Express app config

