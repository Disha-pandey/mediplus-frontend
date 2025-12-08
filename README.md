# 🩺 Doctor Appointment Web App

A full-stack doctor appointment booking system where patients can find doctors, book appointments, and consult online. Doctors can manage their availability and bookings, and admins can oversee the entire platform.

---

## 🚀 Live Demo

*(Add your deployment link here if available)*

---

## 📚 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Folder Structure](#folder-structure)
- [Getting Started](#getting-started)
  - [1. Backend Setup](#1-backend-setup)
  - [2. Frontend Setup](#2-frontend-setup)
  - [3. Admin Panel Setup](#3-admin-panel-setup)
- [Environment Variables](#environment-variables)


---

## ✨ Features

### 👤 Users
- Register & Login (JWT Auth)
- Book & Cancel Appointments
- View Doctors and Specialities
- Manage Profile with Image Upload

### 🧑‍⚕️ Doctors
- Secure Login
- Set Availability
- View & Manage Appointments
- View Patient Info

### 👑 Admin
- View Dashboard (Metrics)
- Approve/Reject Doctors
- Manage Appointments and Patients

---

## 🛠 Tech Stack

| Frontend        | Backend              | Admin Panel        | Other Services      |
|-----------------|----------------------|---------------------|---------------------|
| React + Vite    | Node.js + Express.js | React + Vite        | MongoDB, Cloudinary |
| Tailwind CSS    | JWT Auth             | Tailwind CSS        | Razorpay API        |

---

## 🗂 Folder Structure

Pris/
├── frontend/ # Patient-facing web app
├── backend/ # Express API server
├── admin/ # Admin dashboard
└── README.md # This file

### 1. Backend Setup

```bash
cd backend
node server.js

### 2. Frontend Setup
cd frontend
npm run dev
npm install

### 2. Admin Setup
cd admin
npm run dev
npm install

🌱 Environment Variables

🔹 In /backend/.env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret

🔹 In /frontend/.env
VITE_BACKEND_URL=http://localhost:5000
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id

🔹 In /admin/.env
VITE_BACKEND_URL='http://localhost:5000'

🔐  Admin Credentials
📧 Email: admin@example.com
🔑 Password: admin123
