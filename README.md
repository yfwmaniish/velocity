# Velocity

Ship fast. Earn faster.

## Stack

- **Framework**: [Next.js](https://nextjs.org/) (App Router, TypeScript)
- **Deploy**: [Vercel](https://vercel.com/)
- **CI**: GitHub Actions (lint + test on every push)

## Development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command         | Description              |
|----------------|--------------------------|
| `npm run dev`  | Start dev server          |
| `npm run build`| Production build          |
| `npm run lint` | Run ESLint                |
| `npm test`     | Run test suite            |

## Environment Variables

Copy `.env.example` to `.env.local` and fill in values.

## Deploy

Automatically deployed to Vercel on every push to `main`.
