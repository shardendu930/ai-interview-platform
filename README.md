# 🤖 AI Interview Platform

![License](https://img.shields.io/badge/License-MIT-green.svg)
![React](https://img.shields.io/badge/Frontend-React-blue)
![Node.js](https://img.shields.io/badge/Backend-Node.js-green)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-green)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-purple)

An open-source, AI-powered full-stack interview preparation platform designed to help students, job seekers, and developers prepare for technical interviews through AI-generated questions, answer evaluation, and personalized feedback.

## 🌐 Live Demo

[Try the AI Interview Platform](https://ai-interview-platform-zeta-eight.vercel.app/)

## 🎯 Project Objective

The project aims to make AI-powered interview preparation accessible and help users identify their strengths and areas for improvement through structured interview practice.

## 🚀 Features

- User Registration and Login
- JWT-based Authentication
- Protected Routes
- Resume Management
- AI-generated Interview Questions
- AI-based Answer Evaluation
- Question-wise Feedback
- Overall Interview Score
- RESTful API Architecture

## 🛠️ Tech Stack

### Frontend

- React
- Vite
- React Router
- Axios
- Tailwind CSS

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcrypt
- Cookie Parser
- CORS
- dotenv

### Artificial Intelligence

- Google Gemini API

## 📂 Project Structure

```
AI-INTERVIEW-PLATFORM
│
├── backend
│   ├── src
│   │   ├── config
│   │   ├── controllers
│   │   ├── middlewares
│   │   ├── models
│   │   ├── routes
│   │   └── app.js
│   ├── server.js
│   └── package.json
│
└── frontend
    ├── public
    ├── src
    ├── package.json
    └── vite.config.js
```

## ⚙️ Getting Started

### Prerequisites

- Node.js and npm
- Git
- MongoDB database
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/shardendu930/ai-interview-platform.git
cd ai-interview-platform
```

### 2. Backend Setup

Open a terminal in the project directory.

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder.

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Start the backend server:

```bash
npm run dev
```

### 3. Frontend Setup

Open a separate terminal in the project root directory.

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed in the terminal.

## 🔒 Security

- Never commit `.env` files or API keys.
- Use a strong and unique JWT secret.
- Keep dependencies updated.
- Report security vulnerabilities privately to the maintainer.

## 📌 Main Functionalities

- User Registration and Login
- Resume Management
- AI-powered Interview Generation
- Interview Answer Submission
- AI Feedback and Evaluation
- Overall Score Calculation
- Protected Routes

## 🗺️ Project Roadmap

The following features are planned for future development:

- [ ] Resume Editing
- [ ] Interview Editing
- [ ] PDF Resume Upload
- [ ] Voice-based Interviews
- [ ] Dashboard Analytics
- [ ] Improved UI/UX
- [ ] Dark Mode
- [ ] AI Follow-up Questions
- [ ] Automated Testing
- [ ] Improved Documentation

## 🤝 Contributing

Contributions, bug reports, documentation improvements, and feature suggestions are welcome.

To contribute:

1. Fork this repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your changes locally.
5. Submit a pull request with a clear description.

## 🐛 Reporting Issues

If you encounter a bug or have a feature suggestion, please open an issue.

[GitHub Issues](https://github.com/shardendu930/ai-interview-platform/issues)

When reporting a bug, include:

- Description of the issue
- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots, if applicable

## 📄 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

## 👨‍💻 Developer

**Shardendu Kumar**

[GitHub Profile](https://github.com/shardendu930)

## ⭐ Support the Project

If you find this project useful, consider starring the repository, sharing feedback, or contributing to its development.

Every genuine contribution helps improve the project.
