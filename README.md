# 🎓 VidyaSetu

VidyaSetu is a growing collection of AI-powered tools designed to make learning more inclusive, accessible, and practical for students, teachers, and communities.

This repository brings together multiple projects that support education through real-time assistance, lecture automation, and accessibility-focused AI experiences.

## ✨ What’s Inside

### 1. Class Catcher
An AI-powered lecture companion that turns spoken content into structured notes, summaries, and searchable learning material.

- Speech-to-text and transcription workflow
- AI-generated notes and summaries
- React-based interface for easy interaction

### 2. Blind Spot
A vision assistant for visually impaired users that helps describe surroundings using camera input and AI.

- Real-time scene understanding
- Camera-based assistance
- Accessible user experience

### 3. MultiGuru
A classroom translation and speech assist platform for multilingual learning environments.

- Voice translation support
- Real-time communication assistance
- Built for inclusive education in diverse settings

## 🛠 Tech Stack

- Frontend: React, Vite, HTML/CSS/JavaScript
- Backend: Node.js, Express
- AI Services: Python, FastAPI, Whisper, LLM integrations
- Data: MongoDB for note storage

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- Python 3.9+
- MongoDB (for Class Catcher)
- Ollama (for Blind Spot)
- FFmpeg

### Run the main landing page

```bash
cd VidyaSetu-main
npx -y serve -s . -l 8080
```

Then open http://localhost:8080

### Class Catcher

```bash
cd class-catcher/ai-service
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

```bash
cd class-catcher/backend
npm install
npm start
```

```bash
cd class-catcher/frontend
npm install
npm run dev
```

### Blind Spot

```bash
cd blind-spot/backend
npm install
npm start
```

```bash
cd blind-spot/frontend
npx -y serve -s . -l 3000
```

## 📁 Repository Structure

```bash
VidyaSetu-main/
├── index.html
├── styles.css
├── README.md
├── class-catcher/
├── blind-spot/
└── MultiGuru/
```

## 🤝 Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the recommended workflow and ideas for helping the project grow.

### 5 Easy Ways to Contribute

1. Improve the landing page design and overall user experience.
2. Add or refine features in Class Catcher, Blind Spot, or MultiGuru.
3. Fix bugs and improve performance in the frontend or backend services.
4. Improve documentation, setup instructions, and example workflows.
5. Help with accessibility improvements for students and teachers.

## 📝 License

This project is currently maintained for educational and community use. Please contact the maintainers before using it in commercial products.

