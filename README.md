# Khalid Yahia Abdalla — Personal Portfolio

A responsive, single-page portfolio for **AI Engineering × Full-Stack Development**, built with semantic HTML, custom CSS, and lightweight JavaScript.

## Live website

**https://kldyahia.github.io/KHALID-YAHIA-PORTFOLIO/**

The site is deployed automatically to GitHub Pages on every push to `main`, using GitHub Actions.

## Design & interactions

- Dark iOS-inspired glassmorphism with frosted panels, layered gradients, and responsive layouts
- Mobile navigation, scroll-aware active links, reveal-on-scroll, and subtle pointer lighting
- Interactive project filters and tilt feedback on project cards
- Copy-email control, accessible motion preferences, and a back-to-top action

## Portfolio sections

- About and engineering approach
- Frontend, backend, Agentic AI, retrieval, and automation toolkit
- Featured projects: AI Agent Content Approval, Autonomous Research API, CV Intelligence Matcher, and EduQuest
- RoboTech ASU experience, education, and training
- GitHub statistics, role-aligned CV request links, and contact information

## Local preview

Open `index.html` directly, or run:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

The workflow in `.github/workflows/pages.yml` validates the homepage and key contact/project links, uploads the static site artifact, and deploys it to GitHub Pages.
