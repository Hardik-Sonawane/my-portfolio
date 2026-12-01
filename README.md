# 👋 Hardik Sonawane | Portfolio

Source code for my personal portfolio website: an AI/ML engineer, computer vision and full-stack developer portfolio built with Next.js and Tailwind CSS.

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)

🌐 **Live site:** _add your portfolio URL here_

> 📸 **Screenshot coming soon.** Add an image to a `docs/` folder and link it here, for example `![Portfolio home](docs/home.png)`.

---

## ✨ What's on the site

A single-page portfolio with these sections:

| Section | Component |
|---------|-----------|
| Preloader and hero with animated intro | `Preloader.tsx`, `Hero.tsx`, `ParticleText.tsx`, `VideoBackground.tsx` |
| About | `About.tsx` |
| Core strengths | `CoreStrengths.tsx` |
| Skills | `Skills.tsx` |
| Experience | `Experience.tsx` |
| Projects | `Projects.tsx` |
| Education | `Education.tsx` |
| Certifications | `Certifications.tsx` |
| Contact and footer | `Contact.tsx`, `Footer.tsx` |

Extras: custom cursor, particle effects, video background, typing animation, and a downloadable resume.

## 🚀 Projects shown on the site

- **Plant Disease Detection**: [plant-final](https://github.com/Hardik-Sonawane/plant-final)
- **Recruit AI**: AI ATS resume optimizer
- **Gesture Connect**: vision-based gesture interaction
- **AI Drone Swarm Response**: autonomous disaster management
- **Nath Clinic Platform**: healthcare web application
- **Siddhi Collection Store**: MERN e-commerce platform (group project)

The full descriptions and links live in `frontend/components/Projects.tsx`.

## 🛠️ Tech stack

- **Framework:** Next.js 14.2 (App Router), React 18, TypeScript
- **Styling:** Tailwind CSS, PostCSS, `clsx`, `tailwind-merge`
- **Animation and visuals:** Framer Motion, `react-type-animation`, tsParticles
- **Icons:** `lucide-react`, `react-icons`

## 📁 Project structure

```
my-portfolio/
└── frontend/
    ├── app/             # layout.tsx, page.tsx, globals.css
    ├── components/      # one component per section, plus cursor, preloader and background
    ├── public/          # profile picture, background videos, images, resume
    ├── next.config.js
    ├── tailwind.config.ts
    └── package.json
```

## ⚡ Run it locally

You need Node.js and npm. The app lives in the `frontend/` folder.

```bash
git clone https://github.com/Hardik-Sonawane/my-portfolio.git
cd my-portfolio/frontend
npm install
npm run dev
```

Open <http://localhost:3000>.

| Script | What it does |
|--------|--------------|
| `npm run dev` | Start the dev server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

## 🎨 Make it your own

- Update the text content in the components under `frontend/components/`.
- Replace the images, videos and resume in `frontend/public/`.
- Page title and description are set in `frontend/app/layout.tsx`.

## 📬 Connect

[GitHub](https://github.com/Hardik-Sonawane) · [LinkedIn](https://linkedin.com/in/hardik-so)
