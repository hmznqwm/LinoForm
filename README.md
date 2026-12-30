<p align="center">
  <img src="assets/logo.png" alt="Lino Logo" width="140" />
</p>

<h1 align="center">Lino</h1>

<p align="center">
  <strong>Fast, Minimalist Form, Quiz &amp; Live Polling Builder</strong>
</p>

<p align="center">
  <a href="https://lino-chi.vercel.app/"><img src="https://img.shields.io/badge/Live%20Demo-lino--chi.vercel.app-1555CC?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" /></a>
  <img src="https://img.shields.io/badge/React-19-111827?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5.8-111827?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-4-111827?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" />
</p>

<p align="center">
  <a href="https://lino-chi.vercel.app/">Try Lino Live</a>
  &middot;
  <a href="assets/lino-motion.mp4">Watch Full Motion Video (MP4)</a>
</p>

---

## Motion Preview

<p align="center">
  <a href="https://lino-chi.vercel.app/">
    <img src="assets/lino-preview.webp" alt="Lino Motion Preview" width="680" />
  </a>
</p>

> Full 1280x720 motion showcase video is included at [`assets/lino-motion.mp4`](assets/lino-motion.mp4).

---

## About Lino

**Lino** is a clean, editorial-style web platform for building **forms, quizzes, and live interactive polls** with the speed of a document editor. Designed around a monochrome Notion/Tally-inspired workspace, Lino focuses on zero clutter, fast keyboard-driven editing, and instant sharing.

Visit the live application at **[lino-chi.vercel.app](https://lino-chi.vercel.app/)**.

---

## Key Highlights

- **Block-Based Form & Quiz Editor**: Build structured forms and quizzes rapidly with clean inline controls, drag/reorder actions, and reusable question blocks.
- **Conditional Logic & Scoring**: Route respondents dynamically based on answers and configure quiz scoring rules cleanly.
- **Live Polling & Presenter Mode**: Share forms via instant link or QR code (`qrcode`) and display real-time response charts during live sessions.
- **Document Import Support**: Parse and convert existing documents (`PDF` via `pdfjs-dist`, `DOCX` via `mammoth`, and OCR via `tesseract.js`) directly into form questions.
- **Light & Dark Workspace**: Editorial `#FFFFFF` light mode paired with a `#11151D` slate-navy dark theme.

---

## Tech Stack (Public Frontend)

| Layer | Technology |
| --- | --- |
| UI Framework | React 19, TypeScript 5.8, React Router 7 |
| Styling | Tailwind CSS 4 |
| Build Tool | Vite 6 |
| Document & QR | `pdfjs-dist`, `mammoth`, `tesseract.js`, `qrcode`, `lucide-react` |
| Hosting | Vercel ([lino-chi.vercel.app](https://lino-chi.vercel.app/)) |

---

## Repository Scope

This public repository showcases Lino's **public frontend architecture, design system, and motion assets**. Private backend services, database credentials, and deployment secrets are intentionally kept in a separate private repository.
