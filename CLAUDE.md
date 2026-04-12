# CLAUDE.md

## Project Overview

Personal portfolio website for Josue Rojas, a DevOps/Software Engineer. Built with React and deployed via AWS Amplify.

## Tech Stack

- **Framework**: React 16 (Create React App)
- **UI Library**: Material-UI v4
- **Routing**: React Router v5
- **Styling**: CSS (default.css), Font Awesome, Fontello icons
- **Backend**: AWS Amplify + AppSync (GraphQL API)
- **Deployment**: AWS Amplify hosting

## Common Commands

```bash
npm start      # Start development server (http://localhost:3000)
npm run build  # Production build
npm test       # Run tests
```

## Project Structure

```
src/
  App.js                          # Root component, sets up routing
  components/home/
    Main.js                       # Main layout shell
    resumeData.js                 # All portfolio content (name, work, skills, etc.)
    components/
      header/header.js            # Navigation header
      about/about.js              # About section
      resume/resume.js            # Work history and education
      portfolio/portfolio.js      # Project showcase
      testimonials/testimonials.js
      contactus/contactus.js
      footer/footer.js
public/
  css/                            # Global stylesheets and icon fonts
amplify/
  backend/api/portfolio/          # GraphQL schema and config
```

## Key File

`src/components/home/resumeData.js` — Single source of truth for all portfolio content. Edit this file to update name, bio, work history, skills, social links, projects, and testimonials.

## Notes

- No TypeScript; plain JavaScript throughout.
- The GraphQL/Amplify backend is configured but not actively used by the current UI — content is driven by `resumeData.js`.
- Social links, testimonials, and work entries can be toggled by commenting/uncommenting blocks in `resumeData.js`.
