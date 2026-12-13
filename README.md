# Macharla Dileep — Personal Portfolio

A modern, responsive personal portfolio built with **Next.js 14 (App Router)**, **React**, **TypeScript**, **Tailwind CSS**, **Framer Motion**, and **Lucide Icons**.

## Overview

This portfolio presents the professional profile of **Macharla Dileep** — Technology & Data Analytics Professional, currently working as an **Associate at Wipro**, with prior internship experience at **Ayush EduVibe Private Limited** and **Unified Mentor**, a **B.Sc. (MPCS)** degree from **Chaitanya Degree College, Shamshabad (Osmania University, 2025)**, and a **Data Science Certification** from **360DigiTMG**.

## Sections

1. **Hero / Introduction** — Professional identity, current role at Wipro, authentic photography, and direct Resume/Work CTAs
2. **About Me** — Concise background covering education, training, internships, and career focus
3. **Professional Experience** — Scroll-reactive timeline highlighting Wipro, Ayush EduVibe Private Limited, and Unified Mentor
4. **Technical Skills** — Categorized grid across Programming, Data Analytics, Libraries, Business Intelligence, Databases, and Additional competencies
5. **Featured Projects** — Interactive showcase for Customer Shopping Behavior Analysis, Ayush EduVibe – Official Website (`https://ayusheduvibe.com/`), AI Traffic Congestion Detection, and ERA – CNN Project
6. **Education** — B.Sc. (MPCS), Chaitanya Degree College, Osmania University, 2025, 8.14 CGPA
7. **Certifications** — Data Science Certification at 360DigiTMG (March 2025 – December 2025)
8. **Contact** — Email, LinkedIn, GitHub, and contact form with direct email fallback

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **UI & Styling:** React 18, Tailwind CSS, next-themes (Dark/Light mode)
- **Animation & 3D:** GSAP + ScrollTrigger, Three.js WebGL, Framer Motion
- **Icons:** Lucide React & React Icons

## Project Structure

```text
├── src/
│   ├── app/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── providers.tsx
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Footer.tsx
│   │   │   └── Navbar.tsx
│   │   ├── sections/
│   │   │   ├── About.tsx
│   │   │   ├── Certifications.tsx
│   │   │   ├── Contact.tsx
│   │   │   ├── Education.tsx
│   │   │   ├── Experience.tsx
│   │   │   ├── Hero.tsx
│   │   │   ├── Projects.tsx
│   │   │   ├── RecruiterMode.tsx
│   │   │   └── Skills.tsx
│   │   └── ui/
│   │       ├── CustomCursor.tsx
│   │       ├── ScrollProgress.tsx
│   │       ├── SectionHeader.tsx
│   │       ├── ThemeToggle.tsx
│   │       ├── ThreeBackdrop.tsx
│   │       └── ThreeSkillCore.tsx
│   └── data/
│       └── portfolio.ts
├── public/
│   ├── assets/
│   ├── favicon.svg
│   └── Macharla_Dileep_Resume.pdf
├── backend/                  # Optional FastAPI contact endpoint
├── next.config.mjs
├── package.json
├── tailwind.config.ts
└── tsconfig.json
```

## Running Locally

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

To run a production build locally:

```bash
npm run build
npm run start
```

### Direct Email Delivery

The **Get In Touch** form delivers visitor messages straight to `macharladileep33333@gmail.com` via FormSubmit's AJAX API (with a prefilled `mailto:` fallback if offline). On the first test submission, click FormSubmit's one-time confirmation link in your Gmail inbox to activate delivery.

## Deployment (Vercel)

1. Push the repository to GitHub (excludes `node_modules`, `.next`, and `.env` via `.gitignore`).
2. Import the repository on [vercel.com](https://vercel.com).
3. Leave the Framework Preset as **Next.js** and Root Directory as `./`.
4. Click **Deploy**.

## Contact

- **Email:** macharladileep33333@gmail.com
- **LinkedIn:** [Macharla Dileep](https://www.linkedin.com/in/dileep-goud-13a6a835)
- **GitHub:** [macharladileep33333-pixel](https://github.com/macharladileep33333-pixel)
