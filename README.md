# Tofu: A Video Streaming and Uploading Platform

![Tofu Project Preview](https://img.youtube.com/vi/ArmPzvHTcfQ/maxresdefault.jpg)

A modern YouTube-style video streaming platform built with **Next.js 15**, **React 19**, **Drizzle ORM**, and modern UI libraries. It includes video uploading and processing, creator tools, user accounts, and a responsive interface.

## Project Guide

This project was completed under the guidance of **Dr. Anjum Y. Mansuri**, Assistant Professor, Computer Applications, LJ Institute of Computer Applications, LJ University, Ahmedabad.

GitHub: [@anjum-mansuri](https://github.com/anjum-mansuri)

**UDP-1 250120509**

## Key Features

- 🎥 Advanced video player with quality controls
- 🎬 Video processing with Mux
- 📝 Automatic video transcription
- 🖼️ Smart thumbnail generation
- 🤖 AI-powered title and description generation
- 📊 Creator Studio with metrics
- 🗂️ Custom playlist management
- 📱 Responsive design across devices
- 🔄 Multiple content feeds
- 💬 Interactive comment system
- 👍 Like and subscription system
- 🎯 Watch history tracking
- 🔐 User authentication with Clerk
- 📦 Module-based project structure
- 🗄️ PostgreSQL database with Drizzle ORM
- 🚀 Next.js 15 and React 19
- 🔄 tRPC for type-safe APIs
- 💅 Tailwind CSS, shadcn/ui, and Radix UI

## Prerequisites

- Node.js 18+ or Bun 1.0+
- PostgreSQL or NeonDB account
- Mux account for video processing
- OpenAI API key for AI features
- Upstash account for Redis and Workflows
- Clerk account for authentication
- UploadThing account if using its upload service

## Getting Started

### Installation

#### Using Bun (Recommended)

```bash
# Install dependencies
bun install

# Copy environment variables
cp .env.example .env
```

#### Using npm

```bash
# Install dependencies
npm install

# If you get dependency resolution errors, try
npm install --legacy-peer-deps

# Copy environment variables
cp .env.example .env
```

### Environment Variables

Update the `.env` file with your own service credentials:

```env
# Database
DATABASE_URL=your_postgres_url

# Global
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Mux (Video Processing)
MUX_TOKEN_ID=your_mux_token_id
MUX_TOKEN_SECRET=your_mux_token_secret
MUX_WEBHOOK_SECRET=your_mux_webhook_secret

# OpenAI (AI Features)
OPENAI_API_KEY=your_openai_api_key

# Upstash (Redis & Workflows)
UPSTASH_REDIS_REST_URL=your_upstash_redis_url
UPSTASH_REDIS_REST_TOKEN=your_upstash_redis_token
UPSTASH_WORKFLOW_URL=your_upstash_workflow_url
QSTASH_TOKEN=your_qstash_token

# Clerk (Authentication)
CLERK_SIGNING_SECRET=your_clerk_signing_secret
```

**Important:** Use your own API keys and keep your `.env` file private. Never commit secrets to GitHub.

### Database Setup

Run the category seed script from the project folder:

```bash
# Using Bun
bun run src/scripts/seed-categories.ts

# Using TSX
npx tsx src/scripts/seed-categories.ts
```

### Development

```bash
# Using Bun
bun run dev:all

# Using npm
npm run dev:all
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the app.

To start only the Next.js development server, use:

```bash
npm run dev
```

## Available Scripts

- `dev` - Start the Next.js development server
- `dev:webhook` - Start the ngrok webhook tunnel
- `dev:all` - Start the development server and webhook tunnel
- `build` - Build the project for production
- `start` - Start the production server
- `lint` - Run the configured lint command

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev/)
- [Drizzle ORM](https://orm.drizzle.team/)
- [UploadThing](https://uploadthing.com/)
- [Mux Video](https://www.mux.com/)
- [Clerk Authentication](https://clerk.com/)
- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)
- [Radix UI](https://www.radix-ui.com/)
- [Upstash](https://upstash.com/)

---

**Note:** Features that use external services require valid credentials and service configuration before they will work locally.
