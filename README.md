# 🚀 DevSprint – Developer Skill Sprint Platform

<p align="center">
  <strong>Build Skills. Complete Sprints. Showcase Your Growth.</strong>
</p>

<p align="center">
  A platform designed to help developers build practical skills through structured learning sprints, track their progress, and showcase their achievements with portfolio-ready project reports.
</p>

<p align="center">
  🌐 <a href="https://dev-sprint-red.vercel.app/"><strong>Live Demo – DevSprint</strong></a>
</p>

## 📖 About the Project

**DevSprint** is a developer skill-building platform that helps developers improve their technical abilities through structured and goal-oriented learning sprints.

Instead of simply learning technologies, developers can create focused sprints, complete tasks, document their work, and collect evidence of their progress.

The platform transforms the learning journey into measurable achievements that developers can showcase through public project reports and portfolios.

## ✨ Key Features

### 🏠 Landing Page
- Introduces the platform and its purpose.
- Highlights the benefits of structured skill development.

### 🔐 User Registration & Onboarding
- User registration and login.
- Collect basic developer information.
- GitHub profile integration details.
- Define personal skill development goals.

### 📊 Developer Dashboard
- Overview of active sprints.
- Track learning progress.
- Visualize skill development through a Skill Map.

### 🧠 Skill Map
- Displays acquired skills.
- Identifies skills currently in progress.
- Shows planned skills and growth areas.

### 🎯 Sprint Management
- Create personalized learning sprints.
- Choose sprint templates and difficulty levels.
- Define tasks and deliverables.
- Optional AI-generated starter code.

### 💻 Sprint Workspace
- Dedicated workspace for each sprint.
- Manage tasks and track completion.
- Document development progress.

### 📝 Evidence Cards
- Document completed work.
- Add code snippets and screenshots.
- Include descriptions, tags, and metrics.
- Maintain evidence of practical achievements.

### 🌐 Public Project Reports
- Share completed sprint achievements.
- Showcase project overviews.
- Display evidence, links, videos, and tags.
- Build portfolio-ready project documentation.

## 🛠️ Technology Stack

The project documentation describes the following intended technology stack. Confirm the actual implementation against your source code before publishing.

| Layer | Technology |
|---|---|
| Frontend | Next.js |
| Backend | Node.js / Express / Hono |
| Database | MongoDB |
| Authentication | NextAuth |
| Styling | Tailwind CSS |
| State Management | Zustand |
| Deployment | Vercel / Render |

## 🏗️ Application Architecture

DevSprint follows a frontend-backend architecture in which the frontend handles the user interface and communicates with backend APIs for application functionality.

```text
                 DevSprint Platform
                         |
             +-----------+-----------+
             |                       |
          Frontend                Backend
          Next.js             Node.js / Express
             |                       |
             |       API Calls       |
             +-----------------------+
                         |
                    Database
                      MongoDB
                         |
              +----------+----------+
              |          |          |
           Sprints     Tasks     Evidence
              |          |          |
              +----------+----------+
                         |
                    Skill Map
                         |
                  Public Reports
```

## 📂 Repository Structure

```text
DevSprint/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── README.md
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   ├── models/
│   │   ├── routes/
│   │   └── utils/
│   ├── package.json
│   └── README.md
│
├── screenshots/
│   └── devsprint-homepage.png
│
└── README.md
```

*Note: This is a representative structure based on the supplied documentation. Adjust folder names to match your repository.*

## ⚙️ Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB or a MongoDB Atlas database
- Git

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd DevSprint
```

### 2. Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
npm install
```

Create a `.env` file:

```env
NEXT_PUBLIC_BACKEND_URL=http://localhost:4000
```

Start the frontend:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:3000
```

### 3. Backend Setup

Open another terminal and navigate to the backend directory:

```bash
cd backend
npm install
```

Create a `.env` file:

```env
DATABASE_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
OPENROUTER_API_KEY=your_ai_api_key
STRIPE_SECRET_KEY=your_stripe_secret_key
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
```

Start the backend using the script configured in its `package.json`.

```bash
npm run dev
```

**Note:** The supplied backend README describes `npm run dev` as the development command, but the actual scripts and configuration should be checked before running it.

## 🔑 Environment Variables

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | MongoDB database connection |
| `JWT_SECRET` | Authentication token secret |
| `OPENROUTER_API_KEY` | AI API integration |
| `STRIPE_SECRET_KEY` | Payment processing |
| `NODE_ENV` | Application environment |
| `FRONTEND_URL` | Frontend application URL |
| `NEXT_PUBLIC_BACKEND_URL` | Backend API URL exposed to the frontend |

Never commit environment files or expose private API keys in frontend code.

## 🚀 Future Improvements

- Advanced skill analytics and progress visualization.
- More sprint templates.
- Improved AI-powered learning assistance.
- GitHub activity integration.
- Enhanced public developer portfolios.
- Team-based collaborative learning sprints.

## 📚 Documentation

For more implementation details:

- **Frontend Documentation:** [Frontend README](./frontend/README.md)
- **Backend Documentation:** [Backend README](./backend/README.md)

## 📄 License

This project is licensed under the MIT License.

## 👨‍💻 Author

**Prince Kumar**

- GitHub: https://github.com/Prince7643
- LinkedIn:https://www.linkedin.com/in/prince-kumar-0bb2a4277

---

<p align="center">
  <strong>Built with ❤️ to help developers grow and showcase their skills.</strong>
</p>

<p align="center">
  ⭐ If you find DevSprint interesting, consider giving this repository a star!
</p>

