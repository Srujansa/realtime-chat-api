# Realtime Chat API

A WebSocket-based multi-room chat backend built with **FastAPI**, **Redis Pub/Sub**, and **PostgreSQL**.

## What this project does

- Users register/login and get a JWT token.
- Users connect to a chat room over a WebSocket using that token.
- Messages are saved permanently in PostgreSQL (chat history).
- Messages are broadcast to everyone in the room instantly using Redis Pub/Sub
  (this means you can run multiple copies of the server and it still works —
  that's "horizontal scaling").
- Online/offline presence per room is tracked in Redis.

## File structure

```
realtime-chat-api/
├── app/
│   ├── main.py                  # FastAPI app entry point
│   ├── config.py                # Loads settings from .env
│   ├── database.py              # PostgreSQL connection setup
│   ├── models.py                # DB tables: User, Room, Message
│   ├── schemas.py                # Request/response formats (Pydantic)
│   ├── auth.py                  # JWT + password hashing logic
│   ├── redis_client.py          # Redis connection + presence helpers
│   ├── connection_manager.py    # WebSocket + Redis Pub/Sub fanout logic
│   └── routes/
│       ├── auth_routes.py       # /auth/register, /auth/login
│       ├── room_routes.py       # /rooms create/list/history
│       └── websocket_routes.py  # /ws/{room_id} the live chat endpoint
├── test_client.html             # simple browser page to test chatting
├── requirements.txt
├── .env.example
└── README.md
```

## Step-by-step: how to run this (for beginners)

### 1. Install prerequisites

You need 3 things installed on your computer:
- **Python 3.10+** — check with `python3 --version`
- **PostgreSQL** — a running database server
- **Redis** — a running redis server

If you don't want to install Postgres/Redis manually, the easiest way is Docker:

```bash
docker run -d --name chat-postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=chatdb -p 5432:5432 postgres:16
docker run -d --name chat-redis -p 6379:6379 redis:7
```

### 2. Set up a virtual environment and install packages

```bash
cd realtime-chat-api
python3 -m venv venv

# Activate it:
source venv/bin/activate       # Mac/Linux
venv\Scripts\activate          # Windows

pip install -r requirements.txt
```

### 3. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and check the values match your Postgres/Redis setup.
If you used the Docker commands above, the defaults in `.env.example` already work.

### 4. Run the server

```bash
uvicorn app.main:app --reload
```

If everything works, you'll see:
```
Database tables ready.
Uvicorn running on http://127.0.0.1:8000
```

### 5. Try it out using the interactive docs

Open your browser at: **http://127.0.0.1:8000/docs**

This is FastAPI's built-in Swagger UI. From there:

1. Call `POST /auth/register` with a username + password.
2. Call `POST /auth/login` with the same credentials → copy the `access_token` you get back.
3. Call `POST /rooms/` (click "Authorize" first and paste your token) to create a room, e.g. `{"name": "general"}`. Note the `id` it returns.

### 6. Test the live chat

Open `test_client.html` in your browser (just double-click the file).

- Paste your `access_token` into the token box.
- Paste the room's `id` into the room box.
- Click **Connect**.
- Type a message and press Enter.

Open the same file in a **second browser tab**, log in as a different
user (register another account), connect to the same room, and you'll
see messages appear live in both tabs — that's the real-time part working!

### 7. (Optional) Test horizontal scaling

Run a second copy of the server on a different port:

```bash
uvicorn app.main:app --port 8001
```

Connect one browser tab to `ws://localhost:8000/ws/1?...` and another to
`ws://localhost:8001/ws/1?...`. Messages still reach both, because both
servers talk through the same Redis instance instead of directly to each
other. That's the "stateless horizontal scaling" part.

## Notes

- This is a self/learning project, so table creation is done automatically
  on startup (`Base.metadata.create_all`) instead of using proper database
  migrations (like Alembic) — that would be the next improvement for a
  production-grade version.
- JWT tokens are sent as a query parameter (`?token=...`) for the WebSocket
  connection because browsers don't allow custom headers on WebSocket
  handshakes.
