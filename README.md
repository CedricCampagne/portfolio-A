# Portfolio – Angular

<p>
  <img src="https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white" alt="Angular 21" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5.9" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/Vercel-Deployed-000000?logo=vercel" alt="Deployed on Vercel" />
</p>

My personal portfolio as a junior Full-Stack developer (Angular / Spring Boot), built during my career change.

🌐 **Live demo:** https://portfolio-a-wine.vercel.app

![Home page](assets/home.png)

## ✨ Features

- Responsive interface (mobile, tablet, desktop)
- Home page with About, Skills, Projects and Contact sections
- Project detail pages using slug routing (`/projects/:slug`)
- "Project not found" state for unknown slugs
- Standalone Angular components

## 🏗 Architecture

The portfolio is a front-end only Angular application. Project content is stored in a typed TypeScript file, `front/src/app/data/projects.ts`.

### Why no backend?

The first version loaded projects from a Spring Boot REST API backed by PostgreSQL. On free hosting, the API took too long to wake up, so visitors had to wait before seeing any project.

Since this content rarely changes, I moved it into the front-end: the site is faster, simpler to maintain and has fewer moving parts.

My Spring Boot work can be seen in the projects below.

## 📂 Featured Projects

| Project | Stack | Links |
| ------- | ----- | ----- |
| Site auteur | Angular, Spring Boot, Spring Security, PostgreSQL | [Code](https://github.com/CedricCampagne/site-auteur-A) · [Demo](https://site-auteur-a.vercel.app/) |
| Shopping Recipes | Angular, Spring Boot, JWT, PostgreSQL | [Code](https://github.com/CedricCampagne/shopping-recipes) · [Demo](https://shopping-recipes-six.vercel.app/) |

## 🗂 Project Structure

```text
front/
├── public/                 # Images and icons
└── src/app/
    ├── data/               # Projects content
    ├── home/               # Home page and its sections
    ├── projects/           # Models and project detail page
    └── shared/components/  # Header and footer
```

## ⚙ Running Locally

Requirements: Node.js (20.19+, 22.12+ or 24+) and npm.

```bash
git clone https://github.com/CedricCampagne/portfolio-A.git
cd portfolio-A/front
npm install
npm start
```

The application is available at http://localhost:4200.

Production build:

```bash
npm run build
```

## ➕ Adding a Project

1. Add the image to `front/public/images/`.
2. Add an object to `front/src/app/data/projects.ts`, following the `Project` interface.
3. Use a unique `id` and `slug`.

## 🚀 Future Improvements

- Additional projects
- Improved animations and UI
- Enhanced accessibility
- Performance optimizations

## 👨‍💻 Author

**Cédric Campagne**, Junior Full-Stack Developer

[GitHub](https://github.com/CedricCampagne) · [LinkedIn](https://www.linkedin.com/in/c%C3%A9driccampagne/)
