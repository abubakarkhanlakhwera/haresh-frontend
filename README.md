# Haresh Frontend

Next.js frontend for an AI-assisted web application.

## Overview

This repository is the frontend half of an AI-assisted product. It demonstrates a modern TypeScript/Next.js UI that can connect to a Python backend for AI features, image analysis, and assistant-style workflows.

Live demo: [haresh-frontend.vercel.app](https://haresh-frontend.vercel.app)

Backend: [haresh-backend](https://github.com/abubakarkhanlakhwera/haresh-backend)

## What This Shows

- Next.js app structure
- TypeScript frontend development
- Frontend/backend product separation
- Deployment-ready project shape for Vercel
- AI-product UI direction

## Tech Stack

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS

## Getting Started

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm start
```

## Environment Variables

Create `.env.local` for local development when connecting to the backend:

```text
NEXT_PUBLIC_API_BASE_URL=
```

## Roadmap

- Add screenshots of the main user flow
- Document backend API contracts
- Add loading, error, and empty states for AI responses
- Add tests for core UI flows
- Add accessibility checks before production promotion

## Author

Muhammad AbuBakar Siddique
Portfolio: [abees.me](https://abees.me)
