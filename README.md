# Jarvis

A personal assistant for student life. It knows your classes, Canvas deadlines, syllabi, tasks and the weather. You can chat with it, and it sends a morning briefing and reminders to your phone.

## What it does

- **Chat that can act.** The assistant answers questions and calls tools: check your next class, list what is due, create or complete tasks, set reminders, search a syllabus, get the weather.
- **Morning briefing** at the time you choose: next class, weather, assignments due today and open tasks.
- **Automatic deadline reminders.** Every 30 minutes it syncs your Canvas calendar feed and creates reminders for new assignments.
- **Phone notifications** through [ntfy](https://ntfy.sh).
- **Schedule from a photo.** Upload a screenshot of your class schedule and Gemini fills in the courses.
- **Syllabus questions.** Upload a syllabus as a PDF or photo, then ask about it.

There is a web dashboard and a mobile app (Expo).

## How it works

```
Next.js dashboard ─┐
                   ├─> FastAPI ──> PostgreSQL
Expo mobile app  ──┘      │
                          ├─> LLM with tool calling (Claude, OpenAI or Gemini)
                          ├─> Canvas calendar feed, Open-Meteo weather
                          └─> background jobs: reminders, briefing, assignment sync ──> ntfy
```

The chat code does not depend on one AI provider. Each provider is an adapter behind the same interface (`backend/chat/llm_provider.py`), so switching is one setting.

**Stack:** FastAPI, SQLAlchemy, Alembic, PostgreSQL, Redis, APScheduler, Next.js, React Native (Expo), Docker Compose

## Run it

You need Docker, and an API key for at least one of Claude, OpenAI or Gemini.

```bash
cp .env.example .env                                # then fill it in
docker compose up --build -d
docker compose exec backend alembic upgrade head    # create the tables
```

- Dashboard: http://localhost:3001
- API docs: http://localhost:8001/docs

Mobile app, with your phone on the same Wi-Fi:

```bash
cd mobile
cp .env.example .env                                # set your computer's local IP address
npm install
npm start                                           # scan the code with Expo Go
```

### Settings

| Variable | Needed for |
|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | The database (required) |
| `LLM_PROVIDER` | Chat: `claude`, `openai` or `gemini` |
| `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `GEMINI_API_KEY` | The provider you chose. Reading photos always uses Gemini |
| `LLM_MODEL` | Optional: a different model than the default |
| `CANVAS_ICAL_URL` | Assignment sync (Canvas, Calendar, Calendar Feed) |
| `NTFY_TOPIC` | Phone notifications. Pick a hard-to-guess name, since anyone who knows it can read them |

Set your location, time zone and wake time on the Preferences page.

## Current limits

- Built for one person on their own network. The API has no login, so don't expose it to the internet.
- Looking up classes directly from UT Dallas CourseBook is not reliable. Use the photo import or add classes by hand.
- Text only for now. Voice is planned.
