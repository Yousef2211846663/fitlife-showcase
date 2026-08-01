# FitLife — Fitness Management SaaS Platform

> **Note:** This is a showcase repository. The source code is private.
> Screenshots and project documentation are available below.

---

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue%203-42b883?style=for-the-badge&logo=vue.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Laravel Sanctum](https://img.shields.io/badge/Sanctum-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)

---

## Overview

**FitLife** is a full-stack SaaS platform that connects clients with personal trainers and nutritionists.
It replaces informal WhatsApp-based fitness coaching with a structured, role-specific web application — covering everything from workout programming and nutrition planning to online payments and progress tracking.

The platform was built as a graduation project at the **University of Tripoli** and received an **Excellent** grade.

---

## The Problem

In the Libyan fitness market, there is no standard digital infrastructure between coaches and clients.
Workout plans are sent as photos. Meal plans arrive as forwarded messages. Progress is described in voice notes.
There is no tracking, no accountability, and no structure — just scattered threads across a chat app that was never built for this.

FitLife was built to solve that.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 11, PHP |
| Authentication | Laravel Sanctum (token-based) |
| Frontend | Vue 3, TypeScript, Vite |
| Database | MySQL (39 models) |
| Payment Gateway | Moamalat (Libya) |
| Real-time | Firebase Firestore |
| Version Control | Git & GitHub |

---

## System Roles

The platform serves **four distinct user roles**, each with their own dashboard and feature set:

| Role | Responsibilities |
|---|---|
| **Admin** | Platform oversight, user management, financial reports, withdrawal approvals |
| **Trainer** | Create workout programs, assign to clients, review workout logs |
| **Nutritionist** | Create meal plans, assign to clients, track daily intake |
| **Client** | Follow programs, log workouts, track nutrition, view progress, subscribe to experts |

---

## Core Features

### Authentication & Security
- Token-based authentication with **Laravel Sanctum**
- **OTP email verification** (6-digit code, 10-minute expiry)
- Forgot password & reset via OTP
- **Role-Based Access Control (RBAC)** — 120+ API endpoints protected by custom middleware
- Secure token revocation on logout

### Trainer Features
- Build structured **workout programs** (Program → Weeks → Days → Workouts → Exercises)
- Assign programs to subscribed clients with auto-generated schedules
- Review client workout logs with exercise-level detail
- View client progress photos
- Manage exercise library (with images and video URLs)

### Nutritionist Features
- Build **meal plans** (Plan → Days → Meals → Ingredients with macros)
- Assign meal plans to subscribed clients
- Track and review client daily intake logs
- Manage personal food and meal databases

### Client Features
- View today's workout and meal schedule from the dashboard
- **Log workouts** with per-set weight, reps, and RPE tracking
- **Automatic Personal Record (PR) detection** using the Epley 1RM formula
- Track body measurements and progress photos over time
- Set and manage personal fitness goals
- Browse the expert marketplace and subscribe online
- Built-in **fitness calculators** (BMI, TDEE, etc.)

### Payment & Financial System
- Full integration with the **Moamalat payment gateway** (HMAC-SHA256 signed requests)
- Subscription management with monthly, quarterly, and yearly billing
- Automatic **commission splitting** per transaction
- Expert **wallet system** with balance tracking
- Withdrawal request and admin approval workflow

### In-App Messaging
- Cross-role messaging: client ↔ trainer, client ↔ nutritionist, admin ↔ all
- Real-time messages powered by **Firebase Firestore**
- Chat metadata (participants, timestamps) stored in MySQL

### Admin Panel
- Full user management (create, update, delete)
- Platform financial dashboard (revenue, subscriptions, commissions)
- Withdrawal request management with approve/reject
- Manual wallet adjustment
- Exercise and food library management
- Reports overview

---

## API Overview

The backend exposes a **RESTful API with 120+ endpoints**, organized into role-isolated route groups:

```
Public          →  /api/login, /api/register, /api/forgot-password ...
Any Auth        →  /api/user, /api/notifications, /api/email/verify ...
Trainer         →  /api/trainer/programs, /api/trainer/workouts ...
Client          →  /api/client/today, /api/client/goals, /api/client/payments ...
Nutritionist    →  /api/nutritionist/meal-plans, /api/nutritionist/foods ...
Expert Shared   →  /api/expert/profile, /api/expert/wallet ...
Admin           →  /api/admin/users, /api/admin/payments/overview ...
```

---

## Database

- **39 Eloquent models** across a fully normalized relational schema
- Domains covered: Users & Roles, Authentication, Workout Programs, Exercise Logs,
  Personal Records, Nutrition Plans, Daily Intake Logs, Body Measurements,
  Progress Photos, Goals, Subscriptions, Payments, Wallets, Notifications, Chats

---

## Screenshots

### Landing Page
![Landing Page](assets/Landing-page.png)

---

### Admin — Dashboard
![Admin Dashboard](assets/Admin-Dashboard.png)

### Admin — Expert Wallet & Payments
![Admin Expert Wallet](assets/Admin-payment-ExpertWallet.png)

---

### Trainer — Workout Management
![Trainer Workouts](assets/trainer-workouts.png)

### Trainer — Exercise Library
![Trainer Exercises](assets/trainer-exercise.png)

### Trainer — Client Schedule
![Trainer Client Schedule](assets/trainer-client-schudle.png)

---

### Nutritionist — Meal Management
![Nutritionist Meals](assets/Nutro-Meals.png)

### Nutritionist — Food Database
![Nutritionist Foods](assets/Nutro-Food.png)

---

### Client — Workout Tracking
![Client Workouts](assets/client-workouts.png)

### Client — Nutrition & Meals
![Client Meals](assets/client-meals.png)

### Client — Payment (Moamalat)
![Client Payment](assets/client-moamalat.png)

### Client — Profile
![Client Profile](assets/Client-Profile.png)

---

## Project Status

| Item | Status |
|---|---|
| Backend API | ✅ Complete |
| Admin Dashboard | ✅ Complete |
| Trainer Dashboard | ✅ Complete |
| Nutritionist Dashboard | ✅ Complete |
| Client Dashboard | ✅ Complete |
| Payment Integration | ✅ Complete |
| In-App Messaging | ✅ Complete |

---

## Author

**Yousef Osman** — Full-Stack Developer
- 🔗 [LinkedIn](https://www.linkedin.com/in/yousef-osman-245798367/)
- 🐙 [GitHub](https://github.com/osmanyousef)
- 📧 yo.osman@uot.edu.ly

---

*Graduation Project — University of Tripoli, Faculty of Information Technology*
*Evaluated: Excellent*
