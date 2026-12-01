<div align="center">

# 🏡 Smart Village Operating System (SVOS)

### A Digital Platform for Smart Village Governance & Citizen Services

**Connecting Citizens, Panchayat Officers and Administrators Through Technology**

<p>
  <img src="https://img.shields.io/badge/Project-SVOS-087E8B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Backend-Node.js%20%7C%20Express-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge" />
</p>

</div>

---

## 📌 About The Project

**Smart Village Operating System (SVOS)** is a web-based digital governance platform designed to simplify village administration and improve communication between citizens and Panchayat authorities.

The platform provides dedicated portals for three different user roles:

- **Citizens** – Access public services, submit applications and complaints, and track their status.
- **Panchayat Officers** – Manage citizen requests, process applications, handle complaints and publish important updates.
- **Administrators** – Manage users, oversee platform activities and access administrative controls.

SVOS aims to bring essential village-level services and administrative activities into one organized digital environment.

---

## 🎯 Project Objectives

- Digitize common village-level administrative workflows.
- Improve accessibility to public services.
- Simplify complaint registration and tracking.
- Streamline service application processing.
- Improve communication between citizens and Panchayat officers.
- Provide centralized administrative management.
- Support role-based access to platform features.

---

## 🌟 Key Features

### 👨‍👩‍👧 1. Citizen Portal

A dedicated workspace for citizens to access village services.

- Citizen Dashboard
- Online Service Applications
- Complaint Registration
- Complaint Status Tracking
- Government Notices
- Government Schemes
- Emergency Contacts
- Profile Management
- Certificate Download

### 🏛️ 2. Panchayat Officer Portal

A dedicated dashboard for managing village-level operations.

- Officer Dashboard
- Citizen Management
- Complaint Management
- Complaint Status Management
  - New
  - Pending
  - In Process
  - Resolved
- Service Application Management
- Application Verification
- Application Approval / Rejection
- Create and Manage Notices
- Manage Government Schemes
- Emergency Alerts
- Reports & Analytics
- Profile & Settings

### ⚙️ 3. Admin Portal

A centralized administration system for platform management.

- Admin Dashboard
- Manage All Users
- Citizen Management
- Officer Management
- Admin Management
- Complaint Management
- Notice Management
- Scheme Management
- System Settings
- Reports & Analytics
- Database & Backup Management

---

## 🏗️ System Architecture

SVOS follows a multi-layer application architecture.

### 1. Presentation Layer
- HTML5
- CSS3
- JavaScript
- Separate role-based dashboards

### 2. Application Layer
- Node.js
- Express.js
- REST API architecture
- Routes and Controllers
- Request Handling

### 3. Authentication & Authorization
- JWT Authentication
- bcryptjs Password Hashing
- Role-Based Access Control
- Protected API Routes

### 4. Database Layer
- MongoDB
- Mongoose ODM

### 5. Additional Integration
- Firebase Web SDK configuration is included in the project.

**Authentication implementation note:** The current registration/login flow uses the Express backend with MongoDB and JWT. Firebase SDK configuration is also present in the repository.

---

## 🔄 System Workflow

1. User visits the SVOS website.
2. User accesses the Login or Registration page.
3. User enters the required credentials.
4. Backend authentication verifies the login credentials.
5. JWT-based authentication establishes the authenticated session.
6. The system identifies the user's assigned role.
7. User is redirected to the appropriate dashboard.
8. The user accesses features permitted for their role.
9. Application data is handled through backend APIs and MongoDB.

**Role-Based Redirection:**

- Citizen → Citizen Dashboard
- Panchayat Officer → Officer Dashboard
- Admin → Admin Dashboard

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js |
| Backend Framework | Express.js 5 |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT |
| Password Security | bcryptjs |
| Additional Integration | Firebase Web SDK |
| API Architecture | REST APIs |
| Development Tools | VS Code, Git, GitHub |

---

## 🔐 Security Features

- JWT-based authentication.
- Password hashing using bcryptjs.
- Role-based authorization.
- Protected backend routes.
- Separation of citizen, officer and admin permissions.
- Environment-based configuration for sensitive settings.

---

## 📂 Project Structure

The project is organized into separate frontend portals and a backend application.

```text
SVOS/
│
├── frontend/
│   │
│   ├── index.html
│   ├── about.html
│   ├── services.html
│   ├── contact.html
│   │
│   ├── citizen/
│   │   └── Citizen Portal Pages
│   │
│   ├── officer/
│   │   └── Officer Portal Pages
│   │
│   ├── admin/
│   │   └── Admin Portal Pages
│   │
│   ├── css/
│   │   └── Stylesheets
│   │
│   └── js/
│       └── JavaScript Files
│
├── backend/
│   │
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   └── server.js
│   │
│   ├── package.json
│   └── .env
│
└── README.md
```

*Note: This is a logical overview. Refer to the actual repository for the complete folder and file structure.*

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project

```bash
cd SVOS
```

###
