# RoomNet

**AI-powered roommate matching for college students.** RoomNet helps students find compatible roommates by turning a lifestyle questionnaire into a semantic profile and matching people using vector similarity search.

---

## What it does

1. A student signs up and completes a multi-step quiz covering basic info, living preferences (sleep/wake schedule, cleanliness, visitors, smoking), and lifestyle (study habits, hobbies, music).
2. The quiz responses are converted into a text profile and embedded with OpenAI's `text-embedding-3-small` model.
3. Embeddings are stored in **Pinecone** (vector search) and **Supabase** (Postgres), and the user's profile is marked complete.
4. A matching job queries Pinecone for the most similar profiles and writes ranked matches back to Supabase.
5. The student sees their top roommate matches with compatibility scores.

## Architecture

```
┌─────────────────────┐        ┌──────────────────────┐
│   React + Vite SPA  │        │   Python pipeline    │
│                     │        │                      │
│  Auth (Supabase)    │        │  1. embed_and_       │
│  Multi-step Quiz    │──────▶ │     upsert.py        │
│  Matches view       │        │     (OpenAI embeds)  │
└─────────┬───────────┘        │  2. generate_        │
          │                    │     matches.py       │
          │                    │     (Pinecone query) │
          ▼                    └──────────┬───────────┘
   ┌──────────────────────────────────────▼──────────┐
   │           Supabase (Postgres + Auth)             │
   │  profiles · survey_responses · user_embeddings   │
   │                    · matches                     │
   └──────────────────────────┬───────────────────────┘
                              │
                       ┌──────▼───────┐
                       │   Pinecone   │
                       │ (vector DB)  │
                       └──────────────┘
```

## Tech stack

**Frontend**
- React 18 + Vite 6
- React Router 6
- Tailwind CSS
- Framer Motion (animations)
- Zustand (state)
- Supabase JS client (auth + data)

**Matching pipeline (Python)**
- OpenAI Embeddings API (`text-embedding-3-small`)
- Pinecone (vector similarity search)
- Supabase Python client (Postgres + auth)
- LangChain (OpenAI embeddings wrapper)

## Project structure

```
.
├── src/
│   ├── pages/            # Route components (Landing, Login, Register, Quiz, Matches, …)
│   ├── components/       # Shared UI (Header, Footer, Navbar, LogoutButton, …)
│   ├── lib/              # supabaseClient.js
│   ├── styles/           # Tailwind entrypoint
│   └── main.jsx          # App bootstrap
├── embed_and_upsert.py     # Survey responses → OpenAI embeddings → Supabase + Pinecone
├── generate_matches.py     # Pinecone similarity search → matches table
├── requirements.txt        # Python dependencies
├── package.json            # Frontend dependencies & scripts
└── .env.example            # Environment variable template
```

## Getting started

### Prerequisites
- Node.js 18+
- Python 3.10+
- Accounts/keys for **Supabase**, **OpenAI**, and **Pinecone**

### 1. Clone and install

```bash
git clone https://github.com/NightGhost4/roomnet-2024-2025.git
cd roomnet-2024-2025

# Frontend
npm install

# Python pipeline
pip install -r requirements.txt
```

### 2. Configure environment

Copy `.env.example` to `.env` and fill in your own keys. The frontend reads `VITE_`-prefixed variables; the Python scripts read the keys below:

```bash
# Frontend (exposed to the browser — use the public anon key only)
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

# Python pipeline (server-side only — never ship the service-role key to the client)
VITE_OPENAI_API_KEY=your_openai_api_key
VITE_SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_ENVIRONMENT=your_pinecone_environment
PINECONE_INDEX=your_pinecone_index_name
```

> `.env` is git-ignored. Never commit real keys.

### 3. Provision the database

Create the following tables in Supabase: `profiles`, `survey_responses`, `user_embeddings`, and `matches`, and a Pinecone index matching the embedding dimension (1536 for `text-embedding-3-small`).

### 4. Run

```bash
# Frontend dev server
npm run dev

# Generate embeddings for new survey responses (writes to Supabase + Pinecone)
python embed_and_upsert.py

# Generate matches from embeddings
python generate_matches.py
```

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |

## License

This project is provided as-is for portfolio and educational purposes.
