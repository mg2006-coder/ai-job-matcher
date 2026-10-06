# AI Job Matcher

A small full-stack project I built to match resumes against job descriptions. You add a job, upload some PDF resumes, and it ranks the candidates by how close their resume is to the job text. It uses embeddings stored in Postgres (pgvector) for the ranking, and if you give it an OpenAI key it will also write a short explanation of why someone matched.

No API key? It still works, it just falls back to basic keyword matching, which is a lot dumber but fine for trying things out.

## What it does

- create and list jobs
- upload resumes as PDFs and pull the text out
- (with a key) extract structured info from the resume using an LLM
- generate embeddings for jobs and resumes and store them with pgvector
- rank candidates for a job by cosine similarity
- show matched / missing skills and a short explanation
- Next.js dashboard on top of an Express API

## How it fits together

```
Next.js (frontend)  -->  Express API  -->  PostgreSQL + pgvector
                              |
                              +--> OpenAI (embeddings + explanations)
                              +--> pdf-parse (resume text)
```

## Stack

- Frontend: Next.js, React, TypeScript, plain CSS
- Backend: Node, Express, TypeScript, Multer, pdf-parse
- Data/AI: Postgres with pgvector, OpenAI embeddings and chat API

## Folder layout

```
ai-job-matcher/
├── frontend/
│   ├── app/            # pages: candidates, jobs, home
│   ├── lib/api.ts      # fetch helpers
│   └── ...
├── backend/
│   ├── src/
│   │   ├── routes/     # candidates.ts, jobs.ts, matches.ts
│   │   ├── services/   # ai.ts, matching.ts, pdf.ts
│   │   ├── db.ts
│   │   ├── server.ts
│   │   └── types.ts
│   ├── sql/schema.sql
│   └── uploads/
├── docker-compose.yml
├── .env.example
└── README.md
```

## Before you start

You'll need Node 20+, npm and Docker Desktop. An OpenAI key is optional but recommended, otherwise you only get keyword matching.

## Running it locally

**1. Clone**

```bash
git clone https://github.com/muskan/ai-job-matcher.git
cd ai-job-matcher
```

**2. Make a `.env` file in the root**

```env
OPENAI_API_KEY=api_key_here
OPENAI_MODEL=gpt-4o-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small

DATABASE_URL=postgresql://postgres:postgres@localhost:5432/jobmatcher

BACKEND_PORT=5000
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

Leave `OPENAI_API_KEY` blank if you just want to try the keyword fallback.

**3. Start the database**

```bash
docker compose up -d
docker compose ps   # to check it's running
```

`backend/sql/schema.sql` runs automatically the first time the volume is created. If you ever change the schema, you'll need to remove the volume and start again.

**4. Backend**

```bash
cd backend
npm install
npm run dev
```

Runs on http://localhost:5000. Quick check: http://localhost:5000/api/health

**5. Frontend** (in a new terminal)

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000.

## API

Health:

```
GET /api/health
```

Jobs:

```
POST /api/jobs
GET  /api/jobs
GET  /api/jobs/:id
```

Example body for creating a job:

```json
{
  "title": "Software Engineer Intern",
  "description": "Build web applications and APIs.",
  "requiredSkills": ["TypeScript", "React", "Node.js", "SQL"],
  "preferredSkills": ["Next.js", "Express.js", "PostgreSQL"]
}
```

Candidates:

```
POST /api/candidates
GET  /api/candidates
GET  /api/candidates/:id
POST /api/candidates/upload     (multipart/form-data)
```

For the upload, send the PDF in a field called `resume`. You can also pass an optional `name` field.

Matches:

```
GET /api/matches/job/:jobId
GET /api/matches/job/:jobId/candidate/:candidateId
```

## How the matching works

1. You create a job. The backend joins the title, description, required skills and preferred skills into one block of text.
2. That text gets turned into an embedding.
3. When a resume is uploaded, the text is pulled out of the PDF and embedded the same way.
4. pgvector computes the cosine distance between the job and each resume.
5. Candidates are sorted by similarity, highest first.
6. If an LLM is configured, it writes a short note on which skills matched and which are missing.

The score is just `1 - cosine_distance`, shown as a percentage in the UI. Keep in mind it's a rough similarity number, not a prediction of whether someone should get hired.

## Things I want to add

- auth and roles
- candidate status tracking (applied, shortlisted, etc.)
- Redis caching
- a job queue so resume processing doesn't block the request
- chunk-level resume embeddings instead of one embedding per resume
- an eval set to measure precision@K / recall@K
- filters for candidates and jobs
- GitHub profile enrichment
- tests and CI with GitHub Actions
- proper deployment
