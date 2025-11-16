🚀 OpenAI Starter Project






This is a boilerplate Next.js project designed to quickly get started with building applications that integrate with the OpenAI API.

🛠️ Getting Started
Follow these steps to set up the project locally.

Prerequisites
Node.js (LTS recommended)

npm, Yarn, pnpm, or Bun

1. Set up API Key
You must add your OpenAI API key to a file named .env.local in the root of the project directory.

Create the file and add your key in the following format:

.env.local

OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
(Replace the placeholder with your actual secret key.)

2. Run the Development Server
Execute one of the following commands to install dependencies and run the development server:

Bash

npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
3. Open in Browser
Once the server is running, open your browser and navigate to:

http://localhost:3000

You will see the result rendered by the application.

💻 Development
You can start editing the page by modifying app/page.tsx.

The page will automatically update in the browser as you edit the file (Hot Reloading).
