<div align="center">

<img src="docs/banner.png" alt="Notch Adaptive Learning Platform Banner" width="100%" />

# Notch | منصة التعلم التكيفي الذكي

**منصة تعليمية تكيفية متعددة البوابات مدعومة بالذكاء الاصطناعي والـ Knowledge Graph — Multi-Portal AI Adaptive Learning Platform**

[![Next.js](https://img.shields.io/badge/Next.js-App_Router_%7C_TS-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![Django REST](https://img.shields.io/badge/Django_5.2-REST_API-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16_%2B_Docker-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Zustand_%7C_AR%2FEN-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Live Demo](https://img.shields.io/badge/Live_Demo-notch--demo.vercel.app-1A6B54?style=for-the-badge&logo=vercel&logoColor=white)](https://notch-demo.vercel.app)

[🌐 Open Live Demo](https://notch-demo.vercel.app) · [🎓 Multi-Portal Showcase](#-platform-showcase--every-portal-explained) · [🏗️ Architecture](#-architecture--tech-stack) · [🚀 Getting Started](#-getting-started)

</div>

---

## ✨ About Notch (عن المنصة)

**Notch (Adaptive Learning Platform)** is a full-stack EdTech platform combining a **Django 5.2 REST API**, a **Knowledge Graph Engine**, and a **bilingual (`AR`/`EN`) Next.js + Zustand multi-portal frontend** tailored for **Students**, **Instructors**, and **Academic Advisors**.

- 🎯 **Explainable Adaptive Mastery Engine:** Tracks concept-level mastery across courses using deterministic mastery updates (`round(0.60 × previous + 0.40 × score)`) and generates personalized next-step recommendations.
- 🧑‍🎓 **Student Portal:** 3-step learning-preference diagnostic onboarding, concept-by-concept mastery progress bars, lectures/labs workspace, and a **course-scoped AI Learning Assistant** chatbot.
- 👨‍🏫 **Instructor Portal & Analytics:** Actionable approval queues for AI-extracted concepts/prerequisites/questions, at-risk student alerts, **Student × Concept Mastery Heatmap**, and **Directed Prerequisite Knowledge Graph** bottleneck detection.
- 🧭 **Academic Advisor Portal:** Privacy-aware cross-course caseload monitoring (explicitly excluding private tutor transcripts), inactivity flags, and explainable intervention rules.
- 🌐 **Bilingual & Theme-Ready:** Full English/Arabic (`العربية`) toggle and Dark/Light/System theme support.

---

## 🎓 Platform Showcase — Every Portal Explained

### 1. Demo Control Center & Student Learning Workspace

| Demo Control Center · مركز التحكم | Student Workspace · بوابة الطالب |
| :---: | :---: |
| <img src="docs/screenshots/01-demo-control-center.png" alt="Demo Control Center" width="440" /> | <img src="docs/screenshots/02-student-portal.png" alt="Student Portal" width="440" /> |

| Concept Mastery Progress · تقدم المفاهيم | Course-Scoped AI Tutor · المساعد الذكي |
| :---: | :---: |
| <img src="docs/screenshots/03-course-progress.png" alt="Course Progress" width="440" /> | <img src="docs/screenshots/06-student-ai-chatbot.png" alt="Student AI Chatbot" width="440" /> |

### 2. Instructor Portal, Academic Advisor & Deep Learning Analytics

| Instructor Dashboard · لوحة المحاضر | Academic Advisor Caseload · المرشد الأكاديمي |
| :---: | :---: |
| <img src="docs/screenshots/04-instructor-portal.png" alt="Instructor Portal" width="440" /> | <img src="docs/screenshots/05-advisor-portal.png" alt="Advisor Portal" width="440" /> |

| Instructor Learning Analytics · تحليلات التعلم | Student × Concept Mastery Heatmap · خريطة الإتقان |
| :---: | :---: |
| <img src="docs/screenshots/07-instructor-analytics.png" alt="Instructor Analytics" width="440" /> | <img src="docs/screenshots/08-mastery-heatmap.png" alt="Mastery Heatmap" width="440" /> |

<div align="center">

| Directed Prerequisite Knowledge Graph & Bottleneck Analysis · رسم بياني للمتطلبات السابقة |
| :---: |
| <img src="docs/screenshots/09-knowledge-graph.png" alt="Prerequisite Knowledge Graph" width="760" /> |

</div>

---

## 🏗️ Architecture & Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend Web App** | Next.js (App Router) · React · TypeScript · Tailwind CSS · Zustand |
| **Backend API** | Python 3.14 · Django 5.2 LTS · Django REST Framework (`/api/v1/`) |
| **Knowledge Graph** | Dedicated `knowledge-graph-enginex` module for prerequisite & concept mapping |
| **Database & Infra** | PostgreSQL 16 · Docker & Docker Compose |

```text
adaptive-learning-platform/
├── Notch-Demo/                 # Interactive Multi-Portal Next.js Frontend (Student / Instructor / Advisor)
├── apps/                       # Modular Django REST Framework domain apps
├── config/                     # Django settings, URL routing & ASGI/WSGI entrypoints
├── knowledge-graph-enginex/    # Concept & prerequisite Knowledge Graph engine
├── docs/                       # Platform banner & 9 live desktop screenshots
├── Dockerfile                  # Production backend container definition
└── compose.yaml                # Local PostgreSQL + API orchestration
```

---

## 🚀 Getting Started

### 1. Clone & Start the Backend (Django + PostgreSQL)

```bash
git clone https://github.com/zxrelking/adaptive-learning-platform.git
cd adaptive-learning-platform
cp .env.example .env
docker compose up -d db

python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### 2. Run the Notch Interactive Frontend

```bash
cd Notch-Demo/frontend
npm install
npm run dev
```

---

<div align="center">
  <sub>Built with ❤️ using Next.js, Django REST & Knowledge Graphs — <strong>Notch Adaptive Learning Platform</strong></sub>
</div>
