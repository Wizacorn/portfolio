# CLAUDE.md

This file provides context and conventions for Claude Code when working on this project.

## Project Overview

Personal portfolio website for Josue Rojas, a DevOps/Software Engineer. Built with React and deployed via AWS Amplify.

## Tech Stack

- **Framework**: React 16 (Create React App)
- **UI Library**: Material-UI v4
- **Routing**: React Router v5
- **Styling**: CSS (default.css), Font Awesome, Fontello icons
- **Backend**: AWS Amplify + AppSync (GraphQL API)
- **Deployment**: AWS Amplify hosting

## Commands

```bash
npm start        # Start development server (http://localhost:3000)
npm run build    # Production build
npm test         # Run tests (Jest + React Testing Library)
```

## Project Structure

```
src/
  App.js                          # Root component, sets up routing
  components/home/
    Main.js                       # Main layout shell
    resumeData.js                 # All portfolio content (single source of truth)
    components/
      header/header.js
      about/about.js
      resume/resume.js
      portfolio/portfolio.js
      testimonials/testimonials.js
      contactus/contactus.js
      footer/footer.js
public/
  css/                            # Global stylesheets and icon fonts
amplify/
  backend/api/portfolio/          # GraphQL schema and AWS Amplify config
```

## Content Updates

All visible portfolio content lives in `src/components/home/resumeData.js`. To update name, bio, work history, skills, social links, projects, or testimonials — edit only that file. Social links and work entries can be toggled by commenting/uncommenting blocks there.

## Code Style

- **Language**: Plain JavaScript (no TypeScript)
- **Components**: Functional and class components coexist; prefer functional for new work
- **Naming**: camelCase for variables/functions, PascalCase for components and files that export a component
- **CSS**: Global styles in `public/css/default.css`; component-level styles via Material-UI's `withStyles` or inline `style` props
- **No linter config is present** — follow the existing style of surrounding code

## Conventions

- Do not add TypeScript, ESLint configs, or new dependencies without discussion
- Do not restructure the component tree without discussion — the current flat layout is intentional
- Keep changes minimal and scoped; this is a personal site, not an application framework
- The Amplify backend is configured but not wired to the UI — do not assume it is in use

## Architecture Notes

- Content is fully static and driven by `resumeData.js`; there is no API call at runtime
- AWS Amplify is present for hosting and a potential future GraphQL integration, not active data fetching
