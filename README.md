# Task Manager - MERN Stack Project

A full-stack Task Manager web application built using the MERN stack as part of my internship task at **Thiranex**.

## Features

- User Authentication (Register/Login)
- JWT Authentication & Authorization
- Create Tasks
- View Tasks
- Update Task Status
- Delete Tasks
- MongoDB Database Integration
- Protected Routes
- Responsive Dashboard UI

## Tech Stack

### Frontend
- React.js
- Axios
- CSS

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcryptjs

## Project Structure

```bash
task-manager/
│── client/      # React Frontend
│── server/      # Node.js Backend
│── README.md
```

## Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/task-management.git
```

### Backend Setup

```bash
cd server
npm install
npm start
```

### Frontend Setup

```bash
cd client
npm install
npm run dev
```

## Environment Variables

Create a `.env` file inside `server` folder:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

## API Routes

### Authentication

- `POST /api/auth/register`
- `POST /api/auth/login`

### Tasks

- `GET /api/tasks`
- `POST /api/tasks`
- `PUT /api/tasks/:id`
- `DELETE /api/tasks/:id`

## Internship Task

This project was developed as part of an internship assignment provided by **Thiranex** to demonstrate full-stack development skills using the MERN stack.

## Author

**Himanshu**
