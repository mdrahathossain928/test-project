# Text Project

A web application built with **Next.js**, **TypeScript**, and **Node.js**.

## Tech Stack

| Category | Technology |
|----------|------------|
| Runtime | Node.js |
| Language | TypeScript |
| Framework | Next.js (App Router) |
| UI | React |
| Package Manager | npm |

## Prerequisites

- [Node.js](https://nodejs.org/) 18.18 or later
- npm (included with Node.js)

## Getting Started

Clone the repository and install dependencies:

```bash
git clone <repository-url>
cd text-project
npm install
```

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Run the production server |
| `npm run lint` | Run ESLint |

## Project Structure

```
text project/
├── src/
│   ├── app/          # Next.js App Router (pages, layouts, API routes)
│   ├── components/   # Reusable React components
│   └── lib/          # Utilities and shared logic
├── public/           # Static assets
├── cursor.md         # Cursor AI project guide
├── next.config.ts
├── tsconfig.json
└── package.json
```

## Environment Variables

Create a `.env.local` file in the project root for local environment variables:

```env
# Example
# NEXT_PUBLIC_API_URL=http://localhost:3000
```

Do not commit `.env` files or secrets to version control.

## License

ISC
