
# 🎓 Student Performance Analyzer

An AI-powered academic assistance platform designed to help students monitor their academic progress, identify areas for improvement, and receive personalized learning guidance.

## 📌 Overview

**Student Performance Analyzer** is a web-based academic assistance system that combines academic performance monitoring, personalized study planning, and Generative AI.

The platform provides separate student and faculty interfaces, with a focus on making academic information easier to understand and helping students improve their learning outcomes.

Students can manage their academic information, monitor attendance, explore performance insights, create personalized study plans, and interact with an AI-powered academic companion.

The project integrates a locally running Large Language Model (LLM) to provide conversational academic assistance.

## 🎯 Problem Statement

Students often find it difficult to understand their academic performance beyond the marks and attendance percentages displayed in traditional academic systems.

Academic information is distributed across different records, making it challenging to identify weak subjects, monitor progress, and develop effective study strategies.

Similarly, faculty members need better ways to interpret student performance and provide meaningful academic guidance.

The Student Performance Analyzer aims to address these challenges by bringing academic monitoring, study planning, and AI-powered assistance together in one platform.

## 💡 Proposed Solution

The system provides an interactive academic environment where students can:

- Maintain and review their academic information.
- Monitor attendance and academic progress.
- Identify subjects and topics that require improvement.
- Generate personalized study plans.
- Interact with an AI companion for academic assistance.
- Customize their learning environment and AI companion preferences.

The platform uses Generative AI to provide conversational guidance and support personalized learning.

## ✨ Features

### 👨‍🎓 Student Module

- **Student Authentication:** Secure registration and login functionality.
- **Personalized Dashboard:** Interactive dashboard with customizable widgets and profile settings.
- **Academic Management:** Add and manage academic marks and performance information.
- **Attendance Tracking:** Monitor attendance records and attendance percentages.
- **AI Insights:** Access AI-powered academic assistance and personalized guidance.
- **Study Planner:** Generate structured study plans using academic information, attendance, learning goals, and available study hours.
- **Personalization:** Customize dashboard appearance, profile preferences, and learning environment.

### 🤖 AI Companion

The platform includes an AI-powered conversational companion designed to assist students with their academic activities.

Key capabilities include:

- Conversational academic assistance.
- Explanations of academic concepts.
- Personalized study guidance.
- Multiple AI companion personalities.
- Customizable communication styles and response preferences.
- Adjustable explanation styles, answer lengths, and motivation preferences.
- Conversation history maintained in browser storage.

The AI Companion uses **Ollama with the Llama 3.2 model** to generate responses locally.

### 📅 Study Planner

The Study Planner helps students organize their learning activities through personalized study schedules.

Features include:

- Study plans based on available study hours.
- Selection of study duration and starting date.
- Identification of weak subjects and topics.
- Exam preparation goals.
- Learning, practice, revision, and mock-test activities.
- Customizable study sessions and break durations.
- Progress tracking through completed study tasks.

### 👩‍🏫 Faculty Module

The project is designed to support faculty members in monitoring student progress and understanding academic performance.

Planned faculty capabilities include:

- Faculty authentication and dashboard.
- Academic record management.
- Excel-based student data uploads.
- Subject-wise performance analysis.
- Identification of students requiring academic attention.
- Class-level performance summaries.

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

| Component            | Technology     | Purpose                                                           |
| -------------------- | -------------- | ----------------------------------------------------------------- |
| Frontend             | React.js       | Interactive user interface                                        |
| Frontend Development | Vite           | Development server and build tool                                 |
| Backend              | Python FastAPI | API development and application logic                             |
| Database             | MongoDB        | User authentication and account information                       |
| AI Integration       | Ollama         | Local LLM execution                                               |
| Language Model       | Llama 3.2      | Conversational AI responses                                       |
| Browser Storage      | localStorage   | Academic information, preferences, conversations, and study plans |

### 🔄 AI Companion Workflow

1. The student enters a message through the React frontend.
2. The frontend sends the request to the FastAPI backend.
3. The backend processes the request and communicates with the locally running Ollama API.
4. Ollama generates a response using the Llama 3.2 model.
5. The response is returned through FastAPI to the frontend.
6. The conversation is maintained in browser localStorage.

### 🔐 Data Storage Approach

The project follows a separated data-storage approach.

- **MongoDB:** Stores user registration and authentication information.
- **Browser localStorage:** Maintains student academic information, attendance data, AI conversations, study plans, and personalization preferences.

This approach minimizes the amount of personal academic information stored in the central database.

## 🛠️ Technologies Used

**Frontend**

- React.js
- Vite
- JavaScript
- HTML5
- CSS3

**Backend**

- Python
- FastAPI
- Uvicorn

**Database**

- MongoDB

**Artificial Intelligence**

- Generative AI
- Ollama
- Llama 3.2
- Large Language Models (LLMs)

**Development Tools**

- Visual Studio Code
- MongoDB
- Ollama
- Git and GitHub

## 🚀 Running the Project Locally

### Prerequisites

Install the following:

- Node.js and npm
- Python
- MongoDB
- Ollama

## 🔮 Future Enhancements

- Complete faculty dashboard and academic record management.
- Excel-based bulk student data processing.
- Advanced subject-wise and class-level performance analytics.
- Retrieval-Augmented Generation (RAG) for course materials and academic documents.
- Predictive models for early identification of students requiring academic support.
- Regional language support, including Telugu and Hindi.
- Integration with university ERP and Learning Management Systems.
- Cloud-based AI deployment to support remote access.
- Parent and mentor communication features.
- Improved AI model routing to reduce response time and computational costs.

## 👥 Team Members

- **Suggula Sri Vishnupriya**
- **Vungarala Moukthika**

**Team Number:** 11
**Section:** 9

## 🎓 Academic Project

| Detail        | Information                               |
| ------------- | ----------------------------------------- |
| Course        | Generative AI and AI Platform Engineering |
| Course Code   | 25CS2207E                                 |
| Academic Year | 2026–2027                                 |
| Institution   | KL University, Hyderabad                  |

---

## 📌 Project Status

The project is under active development. The student-facing application, authentication system, academic management interface, attendance functionality, AI Companion integration, and Study Planner are part of the current implementation. Faculty analytics and advanced document-based AI capabilities are planned enhancements.

---

**Student Performance Analyzer** aims to make academic monitoring more meaningful by combining technology, personalized learning, and Generative AI to encourage continuous academic improvement.

