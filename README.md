# Vraj Patel · Portfolio

**Data, AI and machine learning engineer.** MS in Applied Data Intelligence at San José State. I build data
pipelines, machine learning systems and the AI products around them, end to end.

**Live: [my-portfolio-nine-omega-25.vercel.app](https://my-portfolio-nine-omega-25.vercel.app)**

[![CI](https://github.com/VRAJ8/my-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/VRAJ8/my-portfolio/actions/workflows/ci.yml)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-0AE448?logo=greensock&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38BDF8?logo=tailwindcss&logoColor=white)

[![The opening screen: my name drawn as a particle field, with the line "Every dataset starts as noise. I turn it into signal."](docs/screenshot.webp)](https://my-portfolio-nine-omega-25.vercel.app)

## What's on it

The site is told in chapters: **Prologue → Origin → Training → Work → Toolkit → Signal**.

- **Work:** featured projects with silent looping trailers that only play on screen, and a case-study sheet for
  each (challenge, solution, impact).
- **Training:** internships, education, a publication and certifications on a timeline.
- **Toolkit:** the languages, data tools and frameworks I use, grouped by area.
- **Signal:** a contact form and links.

## How it's built

- **React 19 + TypeScript + Vite**, styled with **Tailwind CSS**.
- **Three.js** via React Three Fiber for the particle scenes, **GSAP** and **Motion** for scroll-driven animation,
  **Lenis** for smooth scrolling.
- Respects `prefers-reduced-motion`: trailers don't autoplay and animations are reduced.
- All content lives in typed data files, so adding a project is a data change, not a layout change:

| File | Holds |
| --- | --- |
| [`src/data/projects.ts`](src/data/projects.ts) | Projects, case studies and writing |
| [`src/data/experience.ts`](src/data/experience.ts) | Roles, education, publication, certifications |
| [`src/data/skills.ts`](src/data/skills.ts) | Toolkit |
| [`src/data/socials.ts`](src/data/socials.ts) | Links and availability |

## Run it

```bash
npm ci
```

```bash
npm run dev      # http://localhost:5173
```

```bash
npm run build    # type-checks, then builds to dist/
```
