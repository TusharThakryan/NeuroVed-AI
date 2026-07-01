# 🧠 NeuroVed-AI

An AI-powered healthcare platform that combines intelligent medical assistance, 3D brain visualization, and modern web technologies to provide an interactive diagnostic experience.

NeuroVed-AI integrates Large Language Models, voice interaction, and 3D brain segmentation into a single platform for medical education, research, and healthcare applications.

---

## ✨ Features

- 🤖 AI Medical Assistant powered by Groq LLM
- 🧠 Interactive 3D Brain Segmentation & Visualization
- 🎤 Voice-enabled Doctor using ElevenLabs
- 💬 Intelligent Medical Chat Interface
- 📊 Modern Healthcare Dashboard
- 🔐 Secure Authentication with Clerk
- ⚡ High-performance Flask Backend API
- 🌐 Responsive Next.js Frontend

---

## 🏗️ Project Architecture

```
NeuroVed-AI
│
├── frontend/                    # Next.js Frontend
│
├── backend/                     # Flask Backend
│   └── 3d_segmentation_model/   # Interactive 3D Brain Viewer
│
└── Ai_Doctor/                   # AI Medical Assistant
```

---

## 🛠️ Tech Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- Clerk Authentication

### Backend

- Python
- Flask
- REST APIs

### Artificial Intelligence

- Groq LLM
- Gradio
- ElevenLabs
- Medical Image Processing

### 3D Visualization

- Three.js
- WebGL
- Browser-based 3D Brain Viewer

---

## 📋 Prerequisites

Before running the project, install:

- Node.js (v18 or later)
- Python (v3.12 or later)
- Docker & Docker Compose (Optional)
- FFmpeg

---

# 🚀 Installation

## Clone the Repository

```bash
git clone https://github.com/TusharThakryan/NeuroVed-AI.git
cd NeuroVed-AI
```

---

## Configure Environment Variables

Create a `.env` file from the example:

```bash
cp .env.example .env
```

Update the required API keys.

---

## Run the Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## Run the Backend

```bash
cd backend

python -m venv venv

source venv/bin/activate
# Windows
# venv\Scripts\activate

pip install -r requirements.txt

flask run
```

---

## Run the AI Doctor

```bash
cd Ai_Doctor

python -m venv venv

source venv/bin/activate

pip install -r requirements.txt

python run_gradio_server.py
```

---

## Run the 3D Brain Viewer

```bash
cd backend/3d_segmentation_model

npm install

npm run dev
```

---

# 🌐 Local Services

| Service | URL |
|----------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:5000 |
| AI Doctor | http://localhost:7860 |
| 3D Brain Viewer | http://localhost:3001 |

---

# 📁 Project Structure

```
NeuroVed-AI
│
├── frontend
│   ├── src
│   ├── components
│   └── pages
│
├── backend
│   ├── api
│   ├── models
│   └── 3d_segmentation_model
│
├── Ai_Doctor
│   ├── Gradio
│   ├── Voice AI
│   └── Medical Assistant
│
├── README.md
└── requirements.txt
```

---

# 🔑 Environment Variables

### Frontend

```
NEXT_PUBLIC_API_URL

NEXT_PUBLIC_AI_SERVICE_URL

NEXT_PUBLIC_3D_MODEL_URL

CLERK KEYS
```

### AI Doctor

```
GROQ_API_KEY

ELEVENLABS_API_KEY
```

---

# 📸 Screenshots

Add screenshots of:

- Dashboard
- AI Chat
- 3D Brain Viewer
- Voice Assistant
- Login Page

---

# 🚧 Future Improvements

- MRI Scan Upload
- Disease Prediction Models
- Electronic Health Records Integration
- AI-generated Medical Reports
- Multi-language Voice Assistant
- Cloud Deployment
- Doctor Appointment Module

---

# 🤝 Contributing

Contributions are welcome.

1. Fork this repository

2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push your branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 👨‍💻 Developer

**Tushar Thakryan**

GitHub:
https://github.com/TusharThakryan

Repository:
https://github.com/TusharThakryan/NeuroVed-AI

---

# 📄 License

This project is licensed under the MIT License.

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.