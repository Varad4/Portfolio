# Portfolio

Personal portfolio website for Varad Mishra showcasing background, projects, technical skills, and contact details, with Google Genkit AI flows for project summarization and skill/keyword suggestions.

## Features

- **Profile & Skills**: Personal introduction, education, and categorized technical skill badges.
- **Projects Showcase**: Project cards with descriptions and tech stacks.
- **Contact Form**: Interactive contact form backed by Next.js server actions.
- **Genkit AI Flows**: AI utilities (`src/ai/flows/`) for summarizing projects and suggesting skills/keywords.

## Tech Stack

- **Framework**: Next.js 15, React 18, TypeScript
- **Styling & UI**: Tailwind CSS, shadcn/ui, Lucide Icons
- **AI & Hosting**: Google Genkit (`@genkit-ai/googleai`), Firebase App Hosting (`apphosting.yaml`)

## Getting Started

```sh
npm install
npm run dev
```

### Scripts

- `npm run dev` — Start the Next.js development server on port `9002`
- `npm run genkit:dev` — Start the Genkit developer UI
- `npm run build` — Build for production
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint
- `npm run typecheck` — Type-check with TypeScript

## License

This project is licensed under the [MIT License](LICENSE).
