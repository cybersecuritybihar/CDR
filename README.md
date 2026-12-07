# Cloud CDR Management System (Python + SQLite)

A browser-based CDR import and search application. It supports manual Excel, CSV and delimited TXT uploads, SQLite storage, number analysis, search, upload history and CSV export.

## Included
- FastAPI web application with Bootstrap interface
- SQLite database stored on a persistent disk
- XLSX, XLS, CSV and TXT imports
- Automatic common column detection
- Duplicate suppression using a configurable SHA-256 heuristic
- Dashboard, advanced search and number analysis
- Upload history and CSV export
- HTTP Basic login

## Deploy to Render (persistent disk required)

1. Create a Git repository and push this project.
2. In Render, choose **New > Blueprint** and connect the repository containing `render.yaml`.
3. Configure the required environment variables:
   - `ADMIN_USERNAME`: choose a non-default username
   - `ADMIN_PASSWORD`: use a long, unique password
4. Deploy. The Blueprint creates a persistent disk mounted at `/var/data`; the SQLite file is stored there.
5. Open the generated Render URL and sign in.

The `render.yaml` starter plan and persistent disk may incur hosting charges. Check the provider's current pricing before deployment. A free/ephemeral instance may lose SQLite data on restart or redeploy.

## Docker deployment

```bash
docker build -t cdr-cloud .
docker run -d --name cdr-cloud \
  -p 8000:8000 \
  -e DATA_DIR=/data \
  -e ADMIN_USERNAME=your-admin \
  -e ADMIN_PASSWORD='use-a-long-unique-password' \
  -e SECRET_KEY='replace-with-a-long-random-secret' \
  -v cdr_data:/data \
  cdr-cloud
```

Open `http://localhost:8000`.

## Run locally for testing

Python 3.12+:

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
# Copy .env.example to .env and change credentials
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Open `http://localhost:8000`. Default credentials in local development are `admin` / `ChangeMe123!`; change them before use.

## Supported column names

Importer recognizes common variations of:
- Call date/time: `Call Date`, `Call Time`, `Call Date Time`, `Timestamp`
- A party: `Calling Number`, `A Party`, `Caller`, `From`
- B party: `Called Number`, `B Party`, `Callee`, `To`
- `Call Type`, `Duration`, `IMEI`, `IMSI`, `Cell ID`, `Tower Location`, `Latitude`, `Longitude`, `Operator`, `Circle`

TXT files should be comma, tab, pipe (`|`) or semicolon-delimited. Date parsing uses day-first interpretation. Verify a small sample import against the original provider file before bulk loading.

## SQLite cloud limitations

SQLite is a file-based database. This deployment is intended for a single application instance with a mounted persistent disk. Do not run multiple app replicas against the same SQLite file. For high write concurrency, large-scale multi-user workloads, or horizontally scaled deployments, use PostgreSQL instead.

## Duplicate handling

The importer hashes datetime, A/B numbers, call type, duration, IMEI, IMSI and Cell ID. This prevents many repeat imports, but may classify two legitimate identical-looking calls as duplicates. If the provider supplies a unique event ID, use that as the deduplication key instead.

## Security and privacy

- Change default credentials and set a unique secret before deployment.
- Use HTTPS; the hosting platform's HTTPS endpoint should be used for browser access.
- Do not expose the application over plain HTTP on public networks.
- Restrict account access, backups and persistent-disk access.
- Only upload and analyze CDR records you are legally authorized to process.
- This starter uses one administrator account from environment variables; add managed users, roles, stronger audit controls and retention policies before production use.
- Never commit `.env` or real CDR files to a public repository.
