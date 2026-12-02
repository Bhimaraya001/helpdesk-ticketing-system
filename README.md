# HelpDesk – Support Ticket Management System

A full-stack web application designed to simplify customer support operations by allowing customers to raise support tickets and administrators to manage, track, and resolve them efficiently.

## 🚀 Live Demo

- **Frontend:** [https://helpdesk-frontend-j5lr.onrender.com](https://helpdesk-frontend-j5lr.onrender.com)
- **Backend:** [https://helpdesk-backend-d8wd.onrender.com](https://helpdesk-backend-d8wd.onrender.com)

## 📌 Project Overview

HelpDesk is a web-based support ticket management system that provides a centralized platform for handling customer queries and technical issues.

Customers can register, log in, create support tickets, attach images, and track their ticket status. Administrators can manage customer tickets, filter requests, update ticket statuses, and monitor support activities.

## ✨ Features

### Customer Features

- User registration and secure login.
- Customer dashboard.
- Create new support tickets.
- Attach images to support tickets.
- View previously submitted tickets.
- Track ticket status and updates.

### Admin Features

- Admin authentication and role-based access.
- View all customer support tickets.
- Filter and manage tickets.
- Update ticket status.
- Monitor and manage customer requests.
- View ticket reports.

## 🛠️ Tech Stack

| Category          | Technologies         |
| ----------------- | -------------------- |
| Frontend          | React.js, Vite       |
| Backend           | Node.js, Express.js  |
| Database          | PostgreSQL           |
| API               | REST API             |
| Deployment        | Render               |
| Development Tools | VS Code, Git, GitHub |

## 🏗️ Application Architecture

The application follows a client-server architecture.

1. The React frontend provides the user interface.
2. The frontend communicates with the backend through REST APIs.
3. The Node.js and Express.js backend handles business logic and authentication.
4. PostgreSQL stores user information and support ticket records.
5. Role-based authorization controls access to customer and admin functionalities.

<img width="464" height="519" alt="image" src="https://github.com/user-attachments/assets/8b1afa93-33f8-49d6-bb4e-f17b3d196070" />

<img width="477" height="576" alt="image" src="https://github.com/user-attachments/assets/5b68211e-1b4c-4e8c-96e5-044fd8b1881d" />

<img width="1061" height="576" alt="image" src="https://github.com/user-attachments/assets/cb7f6915-a9af-4eca-ac53-ad6eb2a12376" />

<img width="673" height="578" alt="image" src="https://github.com/user-attachments/assets/c5b844d4-59a4-49f7-9aa3-66ef04660619" />

<img width="996" height="683" alt="image" src="https://github.com/user-attachments/assets/82cb6daf-626b-40e7-99be-ef87104c3fb1" />

## 📂 Project Structure

```text
HelpDesk/
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   └── package.json
│
├── screenshots/
├── .gitignore
├── .env.example
└── README.md
```

*Note: The folder structure above is illustrative. Refer to the actual project folders.*

## ⚙️ Installation and Setup

### Prerequisites

- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd HelpDesk
```

### 2. Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory and configure the required environment variables.

Start the backend using the appropriate script from `package.json`.

```bash
npm start
```

### 3. Setup Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

### 4. Database Configuration

- Create a PostgreSQL database.
- Configure your database connection.
- Set up the required tables.
- Add the database credentials to your backend environment variables.

## 🔐 Security

- Authentication and role-based access control.
- Protected customer and admin routes.
- Environment variables for sensitive configuration.
- Backend-side authorization for protected operations.

## ☁️ Deployment

The application is deployed using Render.

- Frontend: Render
- Backend: Render
- Database: PostgreSQL

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Full-stack web application development.
- Building RESTful APIs.
- React component-based development.
- Backend development using Node.js and Express.js.
- PostgreSQL database integration.
- Authentication and role-based authorization.
- File/image upload functionality.
- Application deployment using Render.
- Debugging and troubleshooting real-world application issues.

## 👨‍💻 Author

**Bhimaraya L**

Computer Science and Engineering – Artificial Intelligence and Machine Learning

---

⭐ If you find this project useful, consider giving the repository a star!
