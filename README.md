# Vaibhav Prajapati — AI/ML Portfolio

Production-style React + TypeScript portfolio built with Vite, Tailwind CSS, Framer Motion, Lucide icons, and React Router.

## Quick start

Requires Node.js 20.19+ (or a compatible newer Node release supported by Vite).

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
npm run preview
```

## Edit your details

All editable personal details, URLs, resume path, experience, skills, achievements, and project data live in:

```text
src/data.ts
```

Replace:
- `your.email@example.com`
- GitHub / LinkedIn URLs
- `Your University Name`
- project GitHub + demo URLs
- `/public/resume/vaibhav-resume.pdf`
- `formEndpoint` if you connect a form provider/API

## Contact form

The form includes client-side validation and a hidden honeypot field. When `formEndpoint` is empty, it falls back to a `mailto:` flow. For production form delivery, set `site.formEndpoint` to your Formspree/Resend/backend endpoint.

## GitHub data

The GitHub area is intentionally API-ready. You can later replace the placeholder stats with GitHub API data without changing the main page structure.

## Deployment

This is a client-side SPA. Deploy the `dist/` output to a static host and configure SPA fallback to `index.html` for unknown routes.
