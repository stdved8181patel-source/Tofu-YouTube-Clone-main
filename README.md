# Tofu-YouTube-Clone-main
Tofu is a YouTube clone built with Next.js and React, featuring video streaming, uploading, playlists, user authentication, and AI-powered features.

https://chatgpt.com/s/i_6b262ba24d5081919aa34c2e3a8edb0a

Features
- Browse video feeds, including trending and subscribed content
- Search for videos
- Watch videos with the Mux video player
- Upload and process videos
- Creator Studio for managing videos
- User sign-in and sign-up with Clerk
- Like videos and manage subscriptions
- Comments and user profiles
- Playlists, liked videos, and watch history
- Video title, description, and thumbnail workflows
- Responsive interface for different screen sizes
Tech Stack
Area	Technology
Frontend	Next.js 15, React 19, TypeScript
Styling	Tailwind CSS, shadcn/ui, Radix UI
API	tRPC
Database	PostgreSQL / Neon, Drizzle ORM
Authentication	Clerk
Video	Mux
File uploads	UploadThing
Background workflows	Upstash
AI features	OpenAI API
Getting Started
1. Requirements
Before running the project, install:
- Node.js 18 or later, or Bun
- A PostgreSQL database (or Neon database)
- Clerk account for authentication
- Mux account for video features
- UploadThing account if using its upload integration
- Upstash account for Redis and workflows
- OpenAI API key for AI-powered workflows
Some services may require account setup and API credentials before all features work.
2. Clone the repository
git clone https://github.com/stdved8181patel-source/Tofu-YouTube-Clone-main.git
cd Tofu-YouTube-Clone-main
3. Install packages
Using npm:
npm install
If you use Bun:
bun install
4. Set environment variables
Create a local .env file by copying .env.example.

On macOS/Linux:
cp .env.example .env
On Windows PowerShell:
Copy-Item .env.example .env
Add your own service credentials to .env:
DATABASE_URL=your_postgres_url
NEXT_PUBLIC_APP_URL=http://localhost:3000

MUX_TOKEN_ID=your_mux_token_id
MUX_TOKEN_SECRET=your_mux_token_secret
MUX_WEBHOOK_SECRET=your_mux_webhook_secret

OPENAI_API_KEY=your_openai_api_key

UPSTASH_REDIS_REST_URL=your_upstash_redis_url
UPSTASH_REDIS_REST_TOKEN=your_upstash_redis_token
UPSTASH_WORKFLOW_URL=your_upstash_workflow_url
QSTASH_TOKEN=your_qstash_token

CLERK_SIGNING_SECRET=your_clerk_signing_secret
Use your own keys. Do not upload your .env file or API keys to GitHub.
5. Start the development server
npm run dev
Open http://localhost:3000 in your browser.

The project also includes a dev:all script that starts the app and an ngrok webhook tunnel:
npm run dev:all
Use that script only after configuring the webhook tunnel for your own environment.
Available Scripts
Command	Description
npm run dev	Start the Next.js development server
npm run dev:all	Start the app and webhook tunnel
npm run build	Build the project
npm run start	Start the production server
npm run lint	Run the configured lint command
Project Structure
src/
├── app/          # Application pages, layouts, and API routes
├── components/  # Shared UI components
├── db/          # Database connection and schema
├── hooks/       # Reusable React hooks
├── lib/         # Shared utilities and service setup
└── modules/     # Feature-based application modules
Project Guide
This project was completed under the guidance of Dr. Anjum Y. Mansuri, Assistant Professor, Computer Applications, LJ Institute of Computer Applications, LJ University, Ahmedabad.
- Guide's GitHub: @anjum-mansuri
Useful Links
- Next.js Documentation
- React Documentation
- Drizzle ORM
- Mux
- Clerk
- UploadThing
- Upstash
- Tailwind CSS
Note: The preview image is retained from the original project README. This README describes the project based on the supplied source files and configuration. External services need valid credentials before their related features can run.
