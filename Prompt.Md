Full Detailed Prompt

Prompt:

Build a full-stack Hotel Management System using the following technology stack:

Backend: ASP.NET Core Web API (.NET 8)

Frontend: Angular (latest version)

Database: MongoDB

Authentication: JWT Authentication

Architecture: Clean Architecture / Layered Architecture

API Communication: RESTful APIs

The system should be scalable, modular, and production-ready with proper folder structure, reusable services, and clean coding practices.

1. Project Architecture

Create two main projects:

Backend

ASP.NET Core Web API project.

Suggested structure:

HotelManagement.API
│
├── Controllers
├── Services
├── Repositories
├── Models
├── DTOs
├── Interfaces
├── Middleware
├── Helpers
├── Configurations
└── Program.cs
Frontend

Angular application structure:

src/app
│
├── core
│   ├── services
│   ├── guards
│   └── interceptors
│
├── modules
│   ├── auth
│   ├── dashboard
│   ├── rooms
│   ├── bookings
│   ├── customers
│   └── billing
│
├── shared
│   ├── components
│   └── models
│
└── layouts
2. MongoDB Database Design

Use MongoDB collections.

Users Collection
{
  _id
  name
  email
  passwordHash
  role (admin, receptionist, manager)
  createdAt
}
Rooms Collection
{
  _id
  roomNumber
  roomType
  pricePerNight
  capacity
  status (Available, Booked, Maintenance)
  description
}
Customers Collection
{
  _id
  name
  phone
  email
  address
  idProof
}
Bookings Collection
{
  _id
  customerId
  roomId
  checkInDate
  checkOutDate
  totalAmount
  bookingStatus
  paymentStatus
}
Payments Collection
{
  _id
  bookingId
  amount
  paymentMethod
  paymentDate
  transactionId
}
3. Backend Features (ASP.NET Core)
MongoDB Integration

Use MongoDB.Driver package.

Create MongoDB context service.

Example connection config:

MongoDbSettings
{
  ConnectionString
  DatabaseName
}
Authentication System

Implement:

JWT Authentication

Role Based Authorization

Login

Register

Password hashing

Endpoints:

POST /api/auth/register
POST /api/auth/login
Room Management

Endpoints:

GET /api/rooms
GET /api/rooms/{id}
POST /api/rooms
PUT /api/rooms/{id}
DELETE /api/rooms/{id}

Features:

Add rooms

Update room details

Change room status

Filter rooms

Customer Management

Endpoints:

GET /api/customers
POST /api/customers
PUT /api/customers/{id}
DELETE /api/customers/{id}
Booking Management

Endpoints:

POST /api/bookings
GET /api/bookings
GET /api/bookings/{id}
PUT /api/bookings/{id}
DELETE /api/bookings/{id}

Features:

Check room availability

Auto calculate stay cost

Prevent double booking

Payment System

Endpoints:

POST /api/payments
GET /api/payments

Payment methods:

Cash

Card

Online

4. Angular Frontend Features

Use Angular with:

Angular Material UI

Reactive Forms

HTTP Client

JWT Interceptor

Authentication Module

Pages:

Login
Register

Store JWT in local storage.

Dashboard

Display:

Total rooms

Available rooms

Active bookings

Revenue stats

Room Management

Pages:

Room List
Add Room
Edit Room
Room Details
Customer Management

Pages:

Customer List
Add Customer
Edit Customer
Booking System

Features:

Select customer

Select room

Check availability

Select dates

Calculate price automatically

Billing & Payments

Features:

Invoice generation

Payment history

Payment confirmation

5. Additional Features
Reports

Generate reports for:

Daily bookings

Monthly revenue

Room occupancy rate

Notifications

Send notifications for:

New booking

Payment success

Check-out reminder

Logging

Use logging middleware.

6. Security

Implement:

JWT token validation

Password hashing

Role-based authorization

Input validation

7. Optional Advanced Features

Add advanced modules:

Online booking portal

Email notifications

Room service requests

Housekeeping management

Admin analytics dashboard

8. UI Design

Use a modern admin dashboard layout.

Suggested components:

Sidebar navigation

Top navbar

Cards for statistics

Data tables

Modal forms
