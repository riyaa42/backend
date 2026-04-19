## MusicDB Backend (FastAPI + Raw SQL)

This backend is intentionally database-first and uses raw MySQL queries only.

### 1) Install dependencies

```bash
uv sync
```

### 2) Database setup

Load the base schema and seed data:

```bash
mysql -u root -p < ../data/musicdb.sql
```

Load app extensions (role mapping, follow tables, procedures/functions/triggers):

```bash
mysql -u root -p < ../data/app_extensions.sql
```

### 3) Configure environment

Create `.env` inside `backend/`:

```env
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=musicdb
BACKEND_HOST=0.0.0.0
BACKEND_PORT=8000
```

### 4) Run API

```bash
uv run python main.py
```

### 5) Main endpoints

- `GET /api/bootstrap`
- `GET /api/search?q=&tag_id=`
- `GET /api/artists`
- `GET /api/artists/{artist_id}`
- `GET /api/users/{user_id}/profile`
- `GET /api/artists/{artist_id}/dashboard`
- `POST /api/shows/{show_id}/book`
- `POST /api/streams/start`
- `POST /api/streams/end`
- `POST /api/follow/user`
- `POST /api/follow/artist`

### 6) Media resolver

- Media root defaults to project `media/` folder
- Static files are served at `/media/...`
- Resolver spec endpoint: `GET /api/assets/spec`

See `../media/README.md` for where to place profile images, album covers, show posters, and track audio files.
