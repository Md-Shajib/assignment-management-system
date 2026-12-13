# Assignment & Submission Management System

A **production-ready role-based full-stack web application** for managing academic assignments, submissions, and evaluations in schools and colleges. Developed as part of the **Assistant Software Engineer Recruitment Project** for **OnnoRokom Projukti Limited**.

---

# 📖 Overview

The Assignment & Submission Management System streamlines the entire assignment workflow for educational institutions through dedicated **Admin**, **Teacher**, and **Student** portals.

The application follows a modern full-stack architecture with:

- **Next.js (App Router)** frontend
- **ASP.NET Core Web API (.NET 9)** backend
- **PostgreSQL** database
- **JWT Authentication** with Role-Based Access Control (RBAC)
- **Docker & Docker Compose** for local development
- **Swagger/OpenAPI** for API documentation

---

# ✨ Features

## 🔐 Role-Based Access Control (RBAC)

### 👨‍💼 Admin

- Manage users
- Manage classes/courses
- Manage subjects
- Assign teachers to subjects
- Manage student course enrollments
- View all assignments and submissions across the system

### 👨‍🏫 Teacher

- Create assignments
- Save assignments as drafts or publish them
- Set submission deadlines
- Configure maximum marks
- Enable or restrict late submissions
- Configure custom grace periods.
- Review student submissions
- Grade submissions
- Provide feedback

### 👨‍🎓 Student

- View assignments for enrolled courses
- Submit assignment responses
- Upload optional attachments or external links
- Update submissions before the deadline
- Track marks and teacher feedback

---

# 🛠 Tech Stack

| Category | Technology |
| :------- | :--------- |
| **Frontend** | Next.js (App Router), React, TypeScript, Tailwind CSS |
| **Backend** | ASP.NET Core Web API (.NET 9), Entity Framework Core, REST API |
| **Database** | PostgreSQL |
| **Authentication** | JWT, Role-Based Access Control (RBAC) |
| **Containerization** | Docker, Docker Compose |
| **API Documentation** | Swagger / OpenAPI |

---

# 🏗 Architecture

```text
                ┌────────────────────┐
                │   Next.js Frontend │
                └──────────┬─────────┘
                           │ REST API
                           ▼
           ┌───────────────────────────────┐
           │ ASP.NET Core Web API (.NET 9) │
           └──────────────┬────────────────┘
                          │ EF Core
                          ▼
                ┌────────────────────┐
                │     PostgreSQL     │
                └────────────────────┘
```

---

# 📁 Repository Structure

```text
assignment-management-system/
├── backend/
│   ├── Controllers/
│   ├── Data/
│   ├── Models/
│   ├── Services/
│   └── Program.cs
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   └── services/
│
├── docs/
│   └── Project-Assumptions.md
│
├── docker-compose.yml
├── README.md
└── .env.example
```

---

# 📋 Prerequisites

Make sure the following tools are installed before running the project:

- Docker Desktop
- .NET 9 SDK *(Optional if using Docker)*
- Node.js v24 or later *(Optional if using Docker)*
- PostgreSQL *(Required only for manual setup)*

---

# 🚀 Local Setup

## Option 1: Run with Docker Compose (Recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/Md-Shajib/assignment-management-system.git
cd assignment-management-system
```

### 2. Configure Environment Variables

Copy the example environment file:

```bash
cp .env.example .env
```

Update the values inside the `.env` file.

### 3. Build and Start All Services

```bash
docker-compose up --build -d
```

> **Note:** The initial build may take a few minutes depending on your machine.

### 4. Verify Running Services

```bash
docker-compose ps
```

### 5. Access the Application

| Service | URL |
| :------ | :-- |
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:5000 |
| Swagger UI | http://localhost:5000/swagger |

### 6. Stop All Services

```bash
docker-compose down
```

---

## Option 2: Manual Local Setup
Before proceeding, clone the repository, create a `.env` file from `.env.example`, and configure the required environment variables.

### 1. Database Setup (PostgreSQL)

Create a PostgreSQL database:

```sql
-- Create database (e.g., assignment_db matching POSTGRES_DB in .env)
CREATE DATABASE assignment_db;
```

### 2. Backend Setup

```bash
cd backend

# Restore dependencies
dotnet restore

# Apply EF Core migrations
dotnet ef database update

# Run the API
dotnet run
```

The backend API will be available at:

```
http://localhost:5000
```

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev
```

The frontend application will be available at:

```
http://localhost:3000
```

---

# 🔗 Live Demo

| Resource | URL |
| :------- | :-- |
| Frontend | Coming Soon |
| Backend API | Coming Soon |
| Swagger Documentation | Coming Soon |

---

# 🔑 Demo Credentials

| Role | Email | Password |
| :--- | :---- | :------- |
| **Admin** | `admin@school.com` | `Admin@123!` |
| **Teacher** | `teacher@school.com` | `Teacher@123!` |
| **Student** | `student@school.com` | `Student@123!` |

---

# 📚 Documentation

Detailed business rules, architectural decisions, assumptions, and edge-case handling are documented in:

```text
assignment-management-system/docs/
```

---

# 📌 Business Rules

The system follows the following business rules:

- Role-based authorization using JWT
- System-wide UTC timestamp handling
- Draft and published assignment workflow
- Deadline validation for assignment submissions
- Flexible deadlines with optional late submission support.
- Upload optional attachments (up to 10MB) or external links
- Assignment grading and teacher feedback
- Student enrollment-based assignment visibility
- Secure access control for all resources

---

# 📝 License

This project was developed as part of the **Assistant Software Engineer Recruitment Project** for **OnnoRokom Projukti Limited** and is intended for evaluation purposes.



---------------------


# 🚀 Day 30 of 60 — TypeScript: Writing Safer JavaScript

JavaScript দিয়ে application তৈরি করা সহজ। কিন্তু application বড় হওয়ার সঙ্গে সঙ্গে unexpected bugs, incorrect data types এবং maintenance complexity বাড়তে থাকে।

ধরুন, একটি HRM system-এ employee salary number হওয়ার কথা, কিন্তু ভুল করে string চলে এলো। JavaScript সবসময় development time-এ এই ভুল ধরতে পারবে না।

এখানেই TypeScript গুরুত্বপূর্ণ।

## 1. What is TypeScript?

TypeScript হলো JavaScript-এর উপর তৈরি একটি programming language, যা static type checking যুক্ত করে।

```typescript
function calculateSalary(
  basic: number,
  bonus: number
): number {
  return basic + bonus;
}

calculateSalary(30000, 5000); // Valid
calculateSalary(30000, "5000"); // Type Error
```

এতে অনেক ভুল application run করার আগেই ধরা যায়।

## 2. Interface and Type

Production application-এ data structure predictable হওয়া জরুরি।

```typescript
interface Employee {
  id: number;
  name: string;
  salary: number;
  department: string;
  isActive: boolean;
}
```

এখন Employee object তৈরি করলে TypeScript নির্দিষ্ট structure অনুসরণ করতে বলবে।

**Real-life use:** Employee, User, Product, Order বা API response-এর data structure define করতে।

## 3. Union Types

একটি variable একাধিক নির্দিষ্ট type-এর value গ্রহণ করতে পারে।

```typescript
type Status = "active" | "on_leave" | "resigned";

function updateStatus(status: Status) {
  console.log(status);
}
```

এখন `"pending"` পাঠালে TypeScript error দেখাবে।

**Real-life use:** Order status, payment status, employee status ইত্যাদি।

## 4. Generics

একই response structure বিভিন্ন API-তে ব্যবহার করতে চাইলে Generics কাজে আসে।

```typescript
interface ApiResponse<T> {
  success: boolean;
  data: T;
}

interface Employee {
  id: number;
  name: string;
}

const response: ApiResponse<Employee[]> = {
  success: true,
  data: [
    { id: 1, name: "Rahim" },
    { id: 2, name: "Karim" }
  ]
};
```

এখানে `T` একটি reusable type placeholder।

**Real-life use:** API responses, pagination, reusable components এবং utility functions।

## 5. TypeScript with React

React component-এর props type define করা যায়:

```tsx
interface EmployeeProps {
  name: string;
  designation: string;
}

function EmployeeCard({ name, designation }: EmployeeProps) {
  return <div>{name} - {designation}</div>;
}
```

এতে component ব্যবহার করার সময় ভুল বা missing props সহজেই ধরা যায়।

## 6. Important Concepts to Learn

- Basic Types and Type Inference
- Interface vs Type
- Union and Intersection Types
- Optional Properties
- Generics
- Type Narrowing
- Utility Types: `Partial`, `Pick`, `Omit`
- `any` vs `unknown`

**Important:** TypeScript compile-time type checking দেয়। API থেকে আসা external data runtime-এ validate করতে Zod-এর মতো validation library ব্যবহার করা যেতে পারে।

## 7. Interview Questions

1. JavaScript এবং TypeScript-এর মধ্যে পার্থক্য কী?
2. Interface এবং Type কখন ব্যবহার করবেন?
3. `any` এবং `unknown`-এর পার্থক্য কী?
4. Generics কী এবং কেন প্রয়োজন?
5. TypeScript কি runtime error prevent করতে পারে?

## Today's Practical Challenge

একটি Employee Management System-এর জন্য:

1. Employee interface তৈরি করুন।
2. Employment status-এর জন্য Union Type ব্যবহার করুন।
3. Generic API Response তৈরি করুন।
4. Employee data return করার একটি typed function লিখুন।

---

**Today's Key Takeaway:**

TypeScript শুধু code-এর error কমায় না; এটি বড় application-এ consistency, maintainability এবং team collaboration উন্নত করে।

একজন professional developer-এর কাজ শুধু code লেখা নয়, বরং এমন code লেখা যা ভবিষ্যতেও সহজে maintain করা যায়।

**Next: Day 31 — React Architecture: Building Scalable Frontend Applications.**

#TypeScript #JavaScript #ReactJS #FrontendDevelopment #SoftwareEngineering #WebDevelopment #60DaysChallenge #JobPreparation
