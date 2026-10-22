# 📋 TaskFlow

TaskFlow is a full-stack task management application built with Next.js, designed to organize projects and tasks through a modern and responsive web interface.

The application includes user authentication, project management, task organization and persistent data storage using PostgreSQL and Prisma.

## 🚀 Features

- User registration and authentication.
- Project creation and management.
- Task creation and organization within projects.
- Task status management.
- Interactive task management interface.
- Persistent data storage.
- Responsive design.
- Protected application areas.

## 🛠️ Technologies

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS

### Backend & Data

- Next.js server-side functionality
- PostgreSQL
- Prisma ORM
- JWT authentication

### Tools

- Git & GitHub
- ESLint
- Vercel

## 🏗️ Architecture

The project is organized using the Next.js App Router and separates the main application responsibilities into different directories.

```text
Project-management-app/
├── app/
├── components/
├── lib/
├── prisma/
├── public/
├── next.config.ts
├── package.json
└── tsconfig.json
```

### Main directories

- `app/` — Application routes and pages.
- `components/` — Reusable interface components.
- `lib/` — Application logic and supporting utilities.
- `prisma/` — Database schema and Prisma configuration.
- `public/` — Static assets.

## 🔐 Authentication

The application implements user authentication using JWT-based authentication.

Authenticated users can access the application's project and task management functionality.

## 🗄️ Database

TaskFlow uses PostgreSQL as its relational database and Prisma as the ORM.

Prisma is used to define the database schema and interact with the application's data.

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/sandovaleloy/Project-management-app.git
```

Navigate to the project:

```bash
cd Project-management-app
```

Install dependencies:

```bash
npm install
```

Create a `.env` file and configure the required environment variables for the database and authentication.

Run the Prisma migrations:

```bash
npx prisma migrate dev
```

Start the development server:

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

## 📚 What I Learned

This project allowed me to strengthen my full-stack development skills by building an application that connects a modern frontend with backend logic, authentication and a relational database.

I practiced working with Next.js, TypeScript, Prisma and PostgreSQL while organizing application logic into reusable components and structured modules.

The project also helped me understand authentication flows, database relationships, CRUD operations and the organization of a full-stack application using the Next.js App Router.

## 👨‍💻 Author

**Eloy Sandoval**

[GitHub](https://github.com/sandovaleloy)

[Portfolio](https://portafolio-eloy-sandoval.netlify.app/)
