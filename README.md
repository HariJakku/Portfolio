<div align="center">
 

# Kumarswami Jakku 

[![Live Demo](https://img.shields.io/badge/🌐%20Live%20Demo-portfolio.vercel.app-6c63ff?style=for-the-badge&logoColor=white)](https://jakkukumarswami.vercel.app/)
[![GitHub followers](https://img.shields.io/github/followers/HariJakku?label=Follow&style=for-the-badge&color=6c63ff)](https://github.com/HariJakku)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hari-jakku-189921278/)

> **Full Stack Developer · AI/ML Engineer · B.Tech CSE @ SRGEC · CGPA 9.30**

</div>

---

## ✦ Overview

This is my personal developer portfolio — a single-page, fully animated site showcasing who I am, what I've built, and where I'm headed. Built from scratch with vanilla HTML/CSS/JS, it features a side-navigation SPA, dark/light theme, typewriter effects, scroll-triggered reveals, and animated skill bars — no frameworks, no bloat.

**[→ View it live]( https://jakkukumarswami.vercel.app/)**

---

## ✦ What's Inside

| Section | Description |
|---|---|
| **Home** | Animated hero with typewriter role cycling, stat cards, and floating badges |
| **About** | Bio, education timeline, animated skill bars, certifications, achievements |
| **Experience** | Internship cards with role details and tech stacks |
| **Projects** | Featured + grid layout with live demo and GitHub links |
| **Contact** | Contact details and social links |

---

## ✦ Tech Stack

```
HTML5 · CSS3 (Custom Properties, Animations) · Vanilla JavaScript
Google Fonts (Syne + DM Sans) · Font Awesome 6.5
```

**Design choices worth noting:**
- CSS `conic-gradient` spinning avatar ring
- Floating ambient orbs via `filter: blur()` + `@keyframes`
- Scroll-reveal driven purely by IntersectionObserver-style class toggling
- SPA routing without any router library
- Persistent dark/light theme via `localStorage`

---

## ✦ Featured Projects

### 🔹 Resume2Role — AI Placement Platform
> Next.js 15 · TypeScript · Supabase · GPT-4o-mini · Framer Motion · Vercel

Full-stack AI-powered mock interview and resume analysis platform built for B.Tech students targeting Indian campus placements. ATS scoring via cosine similarity, Web Speech API for voice interviews, Supabase RLS auth.

[![GitHub](https://img.shields.io/badge/GitHub-HariJakku/Resume2Role-181717?style=flat-square&logo=github)](https://github.com/HariJakku/Resume2Role)
[![Live](https://img.shields.io/badge/Live-resume2roles.vercel.app-6c63ff?style=flat-square)](https://resume2roles.vercel.app/)

---

### 🔹 Software Defect Predictor
> LightGBM · scikit-learn · Flask · SMOTE · PSO

Two-stage stacking ensemble (RF + SVM + NB + MLP) with LightGBM as meta-learner on NASA MDP datasets. **93.5% accuracy** with PSO-based feature optimization and SMOTE class balancing. Presented at **ICCET 2026, Chennai**.

[![GitHub](https://img.shields.io/badge/GitHub-SoftwareDefectPrediction-181717?style=flat-square&logo=github)](https://github.com/HariJakku/SoftwareDefectPrediction)

---

### 🔹 Sustainable Smart City Assistant
> IBM Watsonx · Granite LLM · Google GenAI · Python · Streamlit

6-module intelligent city management system built during IBM Cloud internship. Eliminated **12+ hrs/week** of manual admin reporting. Features NLP feedback classification, PDF policy summarization, and AI-driven KPI forecasting.

[![GitHub](https://img.shields.io/badge/GitHub-sustainable--smart--city-181717?style=flat-square&logo=github)](https://github.com/HariJakku/sustainable-smart-city)

---

### 🔹 Fake News Detection
> Python · TF-IDF · PassiveAggressiveClassifier · Streamlit

**94% accuracy** in real vs fake news classification. Streamlit interface for live input classification.

[![GitHub](https://img.shields.io/badge/GitHub-fake__news__detection-181717?style=flat-square&logo=github)](https://github.com/HariJakku/fake_news_detection)

---

### 🔹 Exam Cell Automation System
> Java · JSP/Servlets · MySQL · REST API

Automates end-to-end exam workflows — student management, hall ticket generation, result processing, and role-based admin access.

[![GitHub](https://img.shields.io/badge/GitHub-Examcell__Automation__System-181717?style=flat-square&logo=github)](https://github.com/HariJakku/Examcell_Automation_System)

---

## ✦ Experience

**Full Stack Developer Intern** — The Smart Bridge *(Dec 2025 – Mar 2026)*
Built **ShopEZ**, a production MERN e-commerce platform with dual portals (Customer + Admin), 10+ REST endpoints, real-time cart computation, MongoDB Atlas cloud integration, and role-based access isolation.

**Generative AI with IBM Cloud Intern** — The Smart Bridge *(May – Jul 2025)*
Architected the Smart City Assistant on IBM Watsonx. Engineered LLM prompt pipelines cutting content generation time by **40%**, automating anomaly detection and eco-tip reporting.

---

## ✦ Highlights

- 🏆 **AMCAT** — Top 10% nationally · 99th percentile across English, Logical, Quant, CS
- 🎓 **Merit-Cum-Means Scholarship** (2023–24) — Awarded for academic excellence at SRGEC
- 🤖 **Smart India Hackathon 2024** — Team Lead, national-level AIML deepfake detection prototype
- 📄 **Research Publication** — ICCET 2026, Chennai: *"Improving Software Defect Prediction Using Stacking and LightGBM"*
- 📜 **12+ Certifications** — Coursera (Andrew Ng ML), HarvardX Data Science, NPTEL Java (Elite), AWS Cloud

---

## ✦ Running Locally

```bash
# No build step needed — pure HTML/CSS/JS
git clone https://github.com/HariJakku/Portfolio.git
cd Portfolio

# Open with any local server, e.g.:
npx serve .
# or simply open index.html in your browser
```

> **Note:** The avatar and project images reference local `img/` paths. Add your own images or update the `src` attributes accordingly.

---

## ✦ Customization Guide

| What to change | Where |
|---|---|
| Name, bio, role chips | `#home` and `#about` sections in `index.html` |
| Typewriter roles | `const roles = [...]` in the `<script>` block |
| Skill percentages | `data-w` attributes on `.skill-fill` elements |
| Projects | `.proj-card` and `.proj-featured` blocks in `#portfolio` |
| Color scheme | `:root` CSS variables (`--acc`, `--bg`, `--t1`, etc.) |
| Profile photo | `img/sai.png` → replace with your own |

---

## ✦ Contact

<div align="center">

| Channel | Link |
|---|---|
| 📧 Email | harijakku2005@gmail.com |
| 💼 LinkedIn | [hari-jakku-189921278](https://www.linkedin.com/in/hari-jakku-189921278/) |
| 🐙 GitHub | [@HariJakku](https://github.com/HariJakku) |
| 📍 Location | Parvathipuram, Andhra Pradesh, India |

</div>

---

<div align="center">

Built with ♥ and zero frameworks &nbsp;·&nbsp; © 2026 Kumarswami Jakku

</div>
