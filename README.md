# Financial-Behavior-DNA-Analyzer
🚀 Overview

Financial Behavior DNA Analyzer is a modern AI application that converts financial documents (PDFs, statements, credit reports, bank logs, invoices, etc.) into actionable insights about a person’s financial personality traits, including:

Spending habits

Risk appetite

Debt behavior

Savings discipline

Investment tendencies

Financial strengths & weaknesses

The system uses RAG (Retrieval-Augmented Generation) to extract information from PDFs, generate embeddings, store them in Pinecone, and produce DNA-style analysis reports.

Users can also highlight PDFs, create notes, generate flashcards, and collaborate in real time.

🧠 Core Features
🔍 PDF Intelligence

Upload PDFs using UploadThing

Render & annotate with react-pdf-highlighter

Automatic text extraction

Sentence-level embeddings using HuggingFace

🧬 Financial DNA Analysis

AI summarization

Behavior category classification

Risk profiling

Strengths & weaknesses

Personalized recommendations

LLM-powered insights using Vercel AI SDK + Fireworks AI

🧠 RAG Pipeline

Chunking → Embeddings → Vector storage → LLM querying

Pinecone for vector similarity

LangChain for retrieval & chain logic

🔖 Notes + Highlights

Highlight PDF regions

Auto-save notes

Blocknote rich-text editor

⚡ Flashcard Generator

Extracts key ideas from user PDFs

Creates AI flashcards

Score evaluation system

👥 Realtime Collaboration

Live cursors

Shared notes

PDF co-viewing

Powered by Liveblocks

🔐 Secure Authentication

Email/Password or OAuth via NextAuth

Fully protected pages

Per-user PDF & embedding ownership

🏗️ Tech Stack
Frontend

Next.js (App Router)

React

TypeScript

Tailwind CSS

Shadcn UI + Radix UI

React Query (TanStack Query)

React Hook Form

Backend

Next.js Server Actions + Route Handlers

tRPC

Prisma ORM

Zod validation

Supabase Postgres

Pinecone (vector database)

AI / ML

Fireworks AI (LLM)

HuggingFace Inference API (Embeddings)

LangChain + Vercel AI SDK

Storage

UploadThing → PDF file storage

Supabase → Metadata + user data

Pinecone → Embeddings

Others

Blocknote editor

Liveblocks realtime APIs

Nuqs for type-safe search params

📁 Project Structure
/app
  /api
    /trpc
    /auth
    /uploadthing
  (dashboard)/
  pdf/
  flashcards/
  notes/
  dna-report/

/components
  ui/
  pdf-viewer/
  flashcard-card.tsx
  navbar.tsx

/lib
  pinecone.ts
  embeddings.ts
  auth.ts
  trpc.ts
  prisma.ts

🔑 Environment Variables
DATABASE_URL=""
NEXTAUTH_SECRET=""
NEXTAUTH_URL="http://localhost:3000"

PINECONE_API_KEY=""
PINECONE_ENV=""

HF_API_KEY=""
HF_EMBED_URL=""

VERCEL_AI_KEY=""

UPLOADTHING_SECRET=""
UPLOADTHING_APP_ID=""

🛠️ Installation & Setup
1️⃣ Clone the repo
git clone https://github.com/Chandanhssuresh/Financial-Behavior-DNA-Analyzer.git

cd financial-dna-analyzer

2️⃣ Install dependencies
npm install

3️⃣ Setup environment

Create .env and add the required keys.

4️⃣ Generate Prisma Client
npx prisma generate

5️⃣ Run the development server
npm run dev

🧪 How It Works
Step 1 — Upload PDF

User uploads a financial PDF via UploadThing.

Step 2 — Chunking

PDF text is chunked into 200–500 token pieces.

Step 3 — Embeddings

Each chunk → encoded via HuggingFace → stored in Pinecone.

Step 4 — Query

User asks a question → relevant chunks fetched → sent to LLM.

Step 5 — DNA Report

LLM builds a structured personality-style financial analysis.

Step 6 — Notes + Flashcards

User can save notes, highlight data, and generate flashcards.

📊 Financial DNA Traits Extracted

Cashflow behavior

Spending pattern stability

Income–expense balance

Credit usage discipline

Debt handling

Risk appetite

Investment quality

Savings consistency

Emotional money behavior

Financial planning maturity

💡 Future Enhancements

Multi-PDF cross-analysis

Behavioral change tracking over time

GPT-4o mini onsite models

Automatic anomaly detection

AI financial coaching chat UI

🤝 Contributing

Pull requests are welcome!
Please follow the project structure and code style.

⭐ Give the repo a star if you find it useful!
