# 🚀 SaaS Project Management Backend

A production-style backend application built with Node.js, Express, TypeScript, PostgreSQL, and Prisma ORM.

This project simulates a real-world SaaS project management system similar to tools like Jira or Trello. It includes secure authentication, role-based authorization (RBAC), and a scalable modular architecture following industry best practices.

---

## 📌 Project Overview

This backend system allows organizations to:

- Create and manage projects
- Invite members to projects
- Assign roles per project
- Create and manage tasks
- Assign tasks to users
- Add comments to tasks
- Control access using role-based authorization

The system implements secure JWT authentication with access and refresh tokens.

---

## ✨ Features

### 🔐 Authentication

- User Registration
- User Login
- Password hashing using bcrypt
- JWT Access Token (short-lived)
- JWT Refresh Token (long-lived)
- Token verification middleware
- Protected API routes

---

### 🛡️ Authorization (RBAC – Role Based Access Control)

Each project has role-based permissions:

| Role | Permissions |
|------|-------------|
| ADMIN | Full access (delete project, manage members) |
| MANAGER | Create & update tasks |
| MEMBER | View project & comment |

Authorization is enforced using middleware.

---

### 📂 Project Management

- Create projects
- Add members to projects
- Assign roles to members
- Update projects (role restricted)
- Delete projects (ADMIN only)

---

### ✅ Task Management

- Create tasks inside projects
- Assign tasks to users
- Update task status:

  - TODO
  - IN_PROGRESS
  - DONE

- Role-based task permission checks

---

### 💬 Comment System

- Add comments to tasks
- Linked to users and tasks
- Accessible based on project membership

---

## 🏗️ Tech Stack

- Node.js
- Express.js
- TypeScript
- PostgreSQL
- Prisma ORM
- JWT (Access + Refresh)
- bcrypt

---

## 📁 Project Structure
