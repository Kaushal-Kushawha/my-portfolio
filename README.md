# Kaushal Kushwaha — Developer Portfolio

A responsive, single-page developer portfolio built with React, Vite, and Tailwind CSS v4. Designed with an editorial aesthetic—warm ivory surfaces, dark ink typography, serif headlines, fine dividers, and a restrained terracotta accent—to present full-stack MERN projects, internship experience, technical skills, and academic credentials clearly for recruiters and freelance clients.

**Live Demo:** [`[Add your deployed URL here, e.g. Vercel or Netlify link]`](https://my-portfolio-pink-six-18.vercel.app/)

---

## Key Features

- **Editorial Design System:** Warm ivory palette (`#FBF9F5` / `#F8F5EE`), deep ink text (`#1C1917`), and terracotta accents (`#C2593F`) styled entirely with Tailwind CSS v4 utility classes.
- **Modular Component Architecture:** Clean separation between UI components (`src/components/`) and portfolio content (`src/data/portfolioData.js`) for easy updates.
- **Responsive Layout & Navigation:** Sticky header with desktop navigation, mobile menu toggle, and smooth section scrolling.
- **Featured Sections:**
  - **Hero & Overview:** Role summary, current availability, direct email CTA, GitHub profile link, and resume access (`public/resume.pdf`).
  - **Experience:** Detailed breakdown of internship responsibilities as a Full Stack Web Development Intern at Digital Navik Pvt. Ltd.
  - **Selected Projects:** Highlights the **HomeStay** full-stack hotel discovery platform alongside ongoing backend API architecture work, complete with status badges, tech stacks, and repository links.
  - **Technical Proficiencies:** Categorized skills across Frontend Engineering, Backend & APIs, Database & Storage, and Workflow & Tooling.
  - **Education & Credentials:** B.Tech in Computer Science and Engineering (Maharishi University of Information Technology) and verified certifications.
  - **Direct Contact:** Frictionless `mailto:` contact section without unnecessary backend forms.

---

## Tech Stack

- **Framework:** React
- **Build Tool:** Vite (`@vitejs/plugin-react`)
- **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`)
- **Icons:** `lucide-react` + custom inline SVG `GithubIcon`
- **Language:** JavaScript (ES Modules)

---

## Project Structure

```text
kaushal-portfolio/
├── index.html
├── package.json
├── vite.config.js
├── public/
│   └── resume.pdf               # Resume PDF served at /resume.pdf
└── src/
    ├── index.css                # Tailwind CSS v4 import
    ├── main.jsx                 # React application entry point
    ├── App.jsx                  # Main layout assembling all sections
    ├── data/
    │   └── portfolioData.js     # Centralized profile, experience, projects, skills & education data
    └── components/
        ├── GithubIcon.jsx       # Custom SVG GitHub icon
        ├── Navbar.jsx           # Top masthead bar and responsive navigation
        ├── Hero.jsx             # Introduction, focus areas, and quick links
        ├── Experience.jsx       # Internship and work history
        ├── Projects.jsx         # Featured projects and architecture details
        ├── Skills.jsx           # Categorized technical skills grid
        ├── Education.jsx        # Degree program and certifications
        ├── Contact.jsx          # Direct email inquiry callout
        └── Footer.jsx           # Footer colophon and quick links
```

---

## Getting Started

### Prerequisites

- Node.js (v18 or higher recommended)
- npm

### Installation & Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open the local URL displayed in the terminal (typically `http://localhost:5173`).

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server with Hot Module Replacement (HMR) |
| `npm run build` | Builds the optimized production bundle into the `dist/` directory |
| `npm run preview` | Serves the production build locally for verification |

---

## Customization

1. **Update Content:** Edit `src/data/portfolioData.js` to update your GitHub URLs, project links, live demo URLs, or add new projects and certifications.
2. **Add Resume:** Place your PDF resume inside the `public/` folder as `public/resume.pdf` so the **Review Resume** link works automatically.

---

## Contact

- **Name:** Kaushal Kushwaha
- **Role:** Full Stack Developer (MERN Stack)
- **Location:** Lucknow, Uttar Pradesh
- **Email:** [kushwahakaushal173@gmail.com](mailto:kushwahakaushal173@gmail.com)
- **GitHub:** `https://github.com/<Kaushal-Kushwaha>`
