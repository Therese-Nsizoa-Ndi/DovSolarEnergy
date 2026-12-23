# DovSolarEnergy ☀️

A full-stack web application for a solar energy company, built to present solar energy services and allow visitors to contact the business.

**Project Status:** In Progress

## 🛠️ Technologies Used

### Frontend
- React 18
- TypeScript
- Vite
- React Router DOM
- React Icons

### Backend
- Node.js
- Express.js 5
- MySQL2
- dotenv
- CORS

### Database
- MySQL

### Development and Deployment Tools
- Git and GitHub
- Azure Static Web Apps
- GitHub Actions

## ✨ Implemented Features

- React-based frontend.
- Client-side navigation using React Router.
- Contact form connected to a backend API.
- Contact form submissions stored in MySQL.
- API endpoint for retrieving contact messages.
- Dashboard endpoint for counting contact messages.
- Environment-based database configuration.

## 📁 Project Structure

```text
DovSolarEnergy/
│
├── .github/
│   └── workflows/
│
├── Inventaire du stock/
│
├── public/
│
├── server/
│   ├── importProducts.js
│   ├── package.json
│   └── server.js
│
├── src/
│
├── index.html
├── package.json
├── package-lock.json
└── tsconfig.json
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Therese-Nsizoa-Ndi/DovSolarEnergy.git

cd DovSolarEnergy
```

### 2. Install frontend dependencies

```bash
npm install
```

### 3. Start the frontend

```bash
npm run dev
```

### 4. Install backend dependencies

Open another terminal:

```bash
cd server
npm install
```

### 5. Configure environment variables

Create a `.env` file inside the server directory:

```env
DB_HOST=your_database_host
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_NAME=your_database_name
DB_PORT=your_database_port
```

Never commit your `.env` file or expose database credentials.

### 6. Start the backend

```bash
node server.js
```

The API runs on:

```text
http://localhost:5000
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API health check |
| POST | `/contact` | Submit a contact message |
| GET | `/messages` | Retrieve contact messages |
| GET | `/dashboard` | Retrieve total message count |

**Note:** Administrative endpoints should be protected with authentication and authorization before production deployment.

## 🎯 Project Goals

- Develop a responsive solar energy company website.
- Connect the frontend to a backend API.
- Store and manage contact form submissions.
- Strengthen full-stack development skills.
- Improve application security and deployment practices.

## 👩‍💻 Developer

**Therese Nsizoa Ndi**

Full Stack Developer

[GitHub Profile](https://github.com/Therese-Nsizoa-Ndi)
