# Derma-Guide AI 🩺

Derma-Guide AI is an interactive, high-performance progressive web application (PWA) designed to provide instant, non-diagnostic skin condition analysis. Built with a proprietary **Dual-Model Architecture** and trained on Google T4 GPUs, it offers users rapid clinical insights, urgency scoring, and secure medical reporting for dermatological concerns.

## 🌟 Key Features

- **Dual-Model Inference Engine**: Cross-references a custom vision model with advanced clinical analysis algorithms to deliver highly confident, side-by-side diagnostic insights.
- **Trained on Google T4 GPUs**: The underlying deep learning models were rigorously trained and fine-tuned using massive compute power for a highly accurate diagnostic engine.
- **Reactive Symptom Survey**: Pairs visual analysis with a dynamic clinical questionnaire to assign a realistic urgency modifier.
- **Smart Triage Engine**: Returns an algorithmic urgency status—_Routine_, _See Doctor_, or _Seek Care Today_—empowering users to make safer health decisions.
- **Secure Authentication & Cloud Storage**: Secure OTP authentication flow. Stores personal consultation history in a resilient PostgreSQL database with automated heartbeats for 100% uptime.
- **Dynamic PDF Reporting**: Users can view past reports and instantly receive automated, beautifully branded dual-model PDF medical reports via email.
- **Cinematic UI/UX**: Built with Next.js, Tailwind CSS, and Framer Motion, featuring glassmorphism, hardware-accelerated animations, and a responsive mobile-first design.

## 🏗️ Project Structure

```
derma-ai/
├── backend/                  # Python FastAPI Backend
│   ├── api/
│   │   ├── routes.py         # Image classification & reporting endpoints
│   │   └── auth_routes.py    # Authentication & history endpoints
│   ├── ml/
│   │   └── vision.py         # TensorFlow model loading & inference
│   ├── schemas/
│   │   ├── models.py         # Pydantic models for ML
│   │   └── models_db.py      # SQLAlchemy DB models (User, MedicalReport)
│   ├── auth.py               # Password hashing & JWT utilities
│   ├── database.py           # SQLAlchemy DB setup (PostgreSQL)
│   ├── email_service.py      # Email notification and OTP service
│   ├── pdf_generator.py      # PDF Medical report generation
│   ├── main.py               # App entry point (FastAPI instance)
│   ├── utils.py              # Triage heuristic logic
│   ├── train.py              # Model training script
│   ├── requirements.txt      # Python dependencies
│   ├── model.h5              # Trained model weights (gitignored)
│   └── class_indices.json    # Class label mapping
│
├── src/                      # Next.js Frontend (React 19)
│   ├── app/
│   │   ├── layout.tsx        # Root layout with providers
│   │   ├── page.tsx          # Main application page
│   │   └── globals.css       # Global styles & design tokens
│   ├── components/
│   │   ├── layout/           # Shell UI (Header, Sidebar)
│   │   ├── features/         # Domain modules (Survey, Triage, Camera)
│   │   └── ui/               # Shared utilities (Providers, etc.)
│   ├── store/
│   │   └── useStore.ts       # Zustand state management
│   ├── lib/
│   │   └── api.ts            # API client for backend communication
│   └── i18n/                 # Internationalization config
│
├── public/                   # Static assets (logos, manifest)
├── start.bat                 # One-click project launcher (Windows)
├── package.json              # Node.js dependencies
├── next.config.ts            # Next.js configuration + API proxy
├── tsconfig.json             # TypeScript configuration
└── .gitignore                # Git ignore rules
```

## 🚀 Getting Started

### Prerequisites
- **Node.js** >= 18.0
- **Python** >= 3.10
- **npm** (comes with Node.js)

### Quick Start (Windows)
Simply double-click `start.bat` in the project root. It will launch both the backend and frontend in separate terminal windows automatically.

### Manual Start

#### 1. Configure and Launch the Backend API
```bash
cd backend
python -m venv venv

# Windows
.\venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
```

Create a `.env` file in the `backend/` directory with your SMTP email credentials to enable OTP verification and PDF emailing. (See `.env.example`)
```env
SMTP_EMAIL="your.email@gmail.com"
SMTP_PASSWORD="your-16-digit-app-password"
```

Start the server:
```bash
uvicorn main:app --reload
```
_The API will serve requests at `http://127.0.0.1:8000`._

#### 2. Launch the Frontend Application
In a separate terminal window from the project root:
```bash
npm install
npm run dev
```
_The application will be accessible at `http://localhost:3000`._

### Upload to GitHub
```bash
git add .
git commit -m "Your commit message"
git push origin main
```

## 📋 Disclaimer

**Derma-Guide AI is strictly a decision-support tool, not a diagnostic medical device.** It focuses on safety, clarity, and accessibility, but its predictions are probabilistic. Users should always consult a licensed medical professional for formal diagnoses and treatment plans.

## 📄 License

This project is licensed under the MIT License.
