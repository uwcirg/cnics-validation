# https://cnics.cirg.washington.edu/mci

SRC:

        git clone git@gitlab.cirg.washington.edu:cnics/mci.git

DOCKER DATABASE:

        cp default.env .env
        docker compose up -d mariadb
        # Initialization scripts under init/ create the schema and define
        # the `patients_view` view, which UNIONs the locally-owned
        # `uw_patients2` table with a FEDERATED proxy of the upstream
        # `cnics_data.Patient` table. See init/06-create-patients-view.sh
        # and default.env's CNICS_DATA_DB_* block for configuration.

## Container Setup

This repository includes a lightweight Docker configuration based on the setup used in the `asbi-screening-app` project. The compose file builds the React frontend and Flask backend for local development.

### Build and Run

1. Copy `default.env` to `.env` and edit if necessary. Note that `VITE_API_URL` (API: Application Programming Interface) is the frontend's API base URL and is loaded from `frontend/default.env`, not from the root `.env`. For unified-domain deployments, leave `VITE_API_URL` empty (same-origin) so the frontend calls `/api/...` on the same host.
2. Build the Docker images:

   ```bash
   docker compose build
   ```

3. Start the stack:

   ```bash
    docker compose up
    ```

    The application will be served on `https://cnics-validation.pm.ssingh20.dev.cirg.uw.edu/` and the API (Application Programming Interface) under the same origin at `/api/...`.
    The compose file mounts `app/webroot/files` into the backend container so
    instruction documents are available at `/files/<name>`. Uploaded packets
    are stored on the `cnics-downloads` volume at `/opt/backend/uploads`; see
    [File handling and storage](#file-handling-and-storage).

### Environment Variables

Project-level runtime configuration is provided via a `.env` file at the
repository root that you create by copying `default.env`. Docker Compose
automatically loads this file for variable interpolation when the services
are built or started. The template defines the following variables:

- `DB_ROOT_PASSWORD` – password for the MariaDB root user.
- `DB_NAME` – name of the application's database.
- `DB_USER` – database user for the application.
- `DB_PASSWORD` – password for `DB_USER`.
- `STUDY_TYPE` – selects the clinical validation study this deployment serves
  (`mci`, `vte`, `cva`, `hf`, `afib`, `scans`, `dischargesummaries`); defaults
  to `mci`. The chosen study supplies the default profile for the four
  workflow-stage controls below. `mci`, `scans` and `dischargesummaries` are
  usable; the others are dormant and run as `mci`. `dischargesummaries` scrubs,
  skips screening and sending, and has one reviewer; its review form is not
  built yet (spec 013 Phase A). See the worked example in
  [docs/template-setup-guide.md](docs/template-setup-guide.md).
- `STUDY_TITLE` – optional free-form display string shown verbatim in the
  banner and used for the browser tab title (`CNICS ` + this value, e.g.
  `CNICS DEXA Scans Validation`). When unset, the banner/tab title is derived
  from `STUDY_TYPE` (e.g. `Scans Project`, `MCI Project`). Purely cosmetic.
- `STUDY_LABEL` – optional study name used in page headings and assignment
  emails (e.g. `Discharge Summary` gives "Packet for Discharge Summary 4821").
  When unset, it is `STUDY_TYPE` in capitals (`MCI`, `SCANS`). Purely cosmetic.
- `ENABLE_SCRUBBING` – whether uploaded packets pass through the `scrubbed`
  stage (`true`/`false`/`1`/`0`/`yes`/`no`). Defaults to `true`.
- `ENABLE_SCREENING` – whether events pass through the `screened` stage
  (`true`/`false`/`1`/`0`/`yes`/`no`). Defaults to `true`.
- `ENABLE_SENDING` – whether assigned events pass through a separate `sent`
  dispatch stage (`true`/`false`/`1`/`0`/`yes`/`no`). Defaults to `true`.
- `REVIEWER_COUNT` – how many reviewers adjudicate each event; must be `1` or
  `2` (any other value aborts startup). Defaults to `2`. The four controls are
  resolved through the shared configuration layer; leaving them unset runs the
  full validation pipeline, while `STUDY_TYPE=scans` defaults them to the
  selective-bypass profile.
- `INTERNAL_SUBNET` / `INTERNAL_GATEWAY` – address range of the stack's
  internal Docker network; default `172.31.222.0/24` / `172.31.222.1`. Two
  deployments on one host need non-overlapping ranges. In tcp bridge mode the
  gateway is where the `cnics_data` tunnel listens; a second deployment can
  share the first one's tunnel, as described in
  [docs/cnics_data-bridge.md](docs/cnics_data-bridge.md#sharing-one-tunnel-between-deployments-on-the-same-vm).
- `FRONTEND_ORIGIN` – allowed origin for CORS (Cross‑Origin Resource Sharing) requests to the backend.
- `FHIR_SERVER` – **not currently used.** Retained for backward compatibility with deployments that still set it; no runtime component reads this value. Safe to omit.
- `FILES_DIR` – **host** directory of instruction files, bind-mounted
  read-only into the backend at `/files`. Defaults to `./app/webroot/files`.
  Inside the container `FILES_DIR` is always `/files`. Packets are not stored
  here; see [File handling and storage](#file-handling-and-storage).
- `IMPORT_ARCHIVE_DIR` – optional; where archived bulk-import CSVs go
  (default `<uploads dir>/imports`). See `default.env`.
- `CNICS_DATA_BRIDGE_MODE` / `CNICS_DATA_SOCKET_DIR` / `CNICS_DATA_DB_HOST` /
  `_DB_PORT` / `CNICS_DATA_DB_NAME` / `_TABLE` / `_USER` / `_PASSWORD` –
  connection parameters for the upstream `cnics_data.Patient` table. The
  mariadb container's init step builds a FEDERATED proxy of it, and
  `patients_view` UNIONs that proxy with the locally-owned `uw_patients2`
  table. `CNICS_DATA_BRIDGE_MODE` selects `socket` (cnics_data on the same VM,
  reached over a bind-mounted Unix socket — dev) or `tcp` (cnics_data on a
  separate VM, reached over an SSH tunnel — prod). The bridge user only needs
  `SELECT` on `cnics_data.Patient` — keep it read-only; leaving
  `CNICS_DATA_DB_USER` empty disables the bridge entirely. See
  [docs/cnics_data-bridge.md](docs/cnics_data-bridge.md) for the full setup,
  prerequisites, and troubleshooting for both modes.

Frontend client variables (those with the `VITE_` prefix, including
`VITE_API_URL`) are loaded from `frontend/default.env`, not the root
`.env`. Edit `frontend/default.env` to override them.

Override these values in your copied `.env` file as needed.

## Local Development

See [docs/development.md](docs/development.md) for instructions on running the application with Docker. For the event lifecycle, per-study workflow controls, and file flows, read [docs/WORKFLOW.md](docs/WORKFLOW.md); for what each role can do, read [docs/WORKFLOW_AUTH.md](docs/WORKFLOW_AUTH.md).


## Backend API


The Flask backend under `flask_backend/` exposes REST endpoints that the React frontend fetches. Docker Compose runs a `backend` service alongside the `web` frontend service. The frontend reads the API base URL from the `VITE_API_URL` environment variable; if unset it uses same-origin.

See [docs/separation_of_duties.md](docs/separation_of_duties.md) for details on the responsibilities of each component.

-### Available Endpoints

- `/api/tables/<name>` – return rows from a database table.
- `/api/events` – events with patient site information.
- `/api/events/need_packets` – events awaiting packet uploads.
- `/api/events/for_review` – events with packets ready for review.
- `/api/events/need_reupload` – events requiring packet re-upload.
- `/api/events/status_summary` – counts of events grouped by status.

### Authentication and Authorization

For the first release, authentication is a two-layer contract and both
halves are load-bearing:

1. **Apache edge (HTTP Basic Auth + LDAP)**: the repository's
   [`.htaccess`](./.htaccess) configures `AuthType basic` with
   `AuthBasicProvider ldap`, an `AuthLDAPURL` pointing at the CNICS
   LDAP servers, and a `require ldap-group` rule that restricts
   access to members of the appropriate LDAP group. A request that
   fails the basic-auth prompt or is not in the group never reaches
   the backend.
2. **Flask backend (`X-Remote-User` + role decorators)**: after a
   successful bind, Apache forwards the authenticated identity to
   the Flask backend as the `X-Remote-User` request header. The
   backend looks the user up in the `users` table by the `login`
   field, attaches a compact identity to the Flask request context,
   and enforces role flags (`admin`, `uploader`, `reviewer`,
   `third_reviewer`) via decorators:

- `@requires_auth` – required for all API endpoints; if `X-Remote-User` is present, the user must exist in the database or a 403 is returned.
- `@requires_roles("role1", ...)` – require all named roles (enforced only when header auth is in use).
- `@requires_any_role("role1", ...)` – require at least one of the named roles (enforced only when header auth is in use).

The authoritative decision record for this contract is
[`.specify/memory/constitution.md`](./.specify/memory/constitution.md)
under **Security & Data Governance → Authentication (first release)**.

**Keycloak is deferred to a later release** and is **not supported in
first-release deployments**. The `flask_backend/` tree still contains
Keycloak integration code gated on `KEYCLOAK_REALM` being set; those
paths default off and are explicitly marked as deferred — see
[`flask_backend/README.md`](./flask_backend/README.md) for the current
status of the `KEYCLOAK_*` environment variables. Enabling Keycloak
in any study deployment requires a prior amendment to the constitution.

Current role protections applied:

- Admin only: `POST /api/events`, `GET /api/events/status_summary`, `POST /api/users`
- Reviewer/uploader/admin: `GET /api/events/need_packets`, `GET /api/events/need_reupload`
- Reviewer/admin: `GET /api/events/for_review`

Frontend loads the current user via `GET /api/auth/me` and renders UI based on the returned flags.

Outstanding next steps:

- Confirm Apache is consistently sending `X-Remote-User` and decide on normalization (email vs. netid); ensure `users.login` values match.
- Add/seed required users (e.g., Satinder) with `login` filled and appropriate role flags.
- Review and refine per-endpoint role requirements; extend decorators where needed.

### OpenAPI Documentation

Run `python -m flask_backend.generate_openapi` from the repository root
to generate `openapi.json` describing the backend API. A GitHub action
updates this file on each push.

## Alternative SQLAlchemy models

`flask_backend/models2.py` is a copy of the original `models.py` with all
`back_populates` arguments removed from the `relationship()` definitions. The
current application imports the `flask_backend/models/` package and does not
use `models2.py`.

> **Removal candidate (spec 012).** `models2.py` predates the per-study model
> layout: it still defines the MI `Reviews` and `EventDerivedDatas` tables,
> which now belong to `flask_backend/models/studies/mci.py`, as one shared
> model. Selecting it with `SQLA_MODELS=models2` would give every study the MI
> review tables, contrary to constitution Principle IV. It is unused and is
> kept only until it is removed in a follow-up (Principle VI).

Removing `back_populates` turns these relationships into one‑way links. SQLA
chemy will no longer keep both sides of a relationship in sync automatically.
For example, appending a `Criterias` object to `Events.criterias` will not set
the corresponding `Criterias.event` attribute unless done manually. The new
file is included for future experimentation and has no effect on the running
code.
---

### Try it out: demo scripts

Two small scripts illustrate the difference:

- `scripts/demo_back_populates.py` – uses `flask_backend.models` (with `back_populates`).
- `scripts/demo_no_back_populates.py` – uses `flask_backend.models2` (without `back_populates`).

Run them after your database is up (e.g., with Docker Compose). If running directly, ensure the project root is on `PYTHONPATH` or run via `python -m` from the repo root:

```bash
docker compose up -d mariadb
export DB_USER=root
export DB_PASSWORD=${DB_ROOT_PASSWORD}
export DB_HOST=127.0.0.1
export DB_NAME=cnics

# Option 1: run scripts directly (they add the repo root to sys.path)
python3 scripts/demo_back_populates.py
python3 scripts/demo_no_back_populates.py

# Option 2: run as modules
python3 -m scripts.demo_back_populates
python3 -m scripts.demo_no_back_populates

To switch which models the backend uses globally, set `SQLA_MODELS`:

```bash
# Use standard models with back_populates (default)
export SQLA_MODELS=models

# Or use the alternate one-way models
export SQLA_MODELS=models2
```
```

The first script will show that the child object's `.event` is synchronized in-memory upon append, while the second script will not.

## File handling and storage

The backend uses two directories. What is stored in each, and the file
naming, is in [docs/WORKFLOW.md](docs/WORKFLOW.md#file-flows).

| | In the backend container | Backed by (compose) | Access |
|---|---|---|---|
| Instruction files | `/files` (`FILES_DIR`) | Bind mount of `${FILES_DIR:-./app/webroot/files}` | read-only |
| Uploads (packets, scrubbed copies, CSV import archive) | `/opt/backend/uploads` (`UPLOAD_DIR`) | Named volume `cnics-downloads` | read-write |

The backend picks the uploads directory from the first of these that is set:
`UPLOAD_DIR`, then `DOWNLOADS_DIR`, then `$FILES_DIR/downloads`
(`flask_backend/app.py`; the emailer does the same). `docker-compose.yaml`
sets `UPLOAD_DIR`, so **`DOWNLOADS_DIR` is empty in the container, and that
is expected**. Neither variable is read from `.env`. To move the uploads
directory, edit the backend's `environment:` and `volumes:` in
`docker-compose.yaml`.

### Finding packet files

From inside the backend container:

```bash
ls -la /opt/backend/uploads        # same as: ls -la "$UPLOAD_DIR"
```

From the host, the named volume is prefixed with the compose project name
(by default the name of the checkout's folder):

```bash
docker volume ls | grep cnics-downloads
docker volume inspect <project>_cnics-downloads    # "Mountpoint" is the host path
docker compose cp backend:/opt/backend/uploads/<file> .
```

If `/opt/backend/uploads` is unexpectedly empty, the stack is probably on a new
volume: `COMPOSE_PROJECT_NAME` or the folder name changed, or the stack was
taken down with `docker compose down -v`, which deletes named volumes. Look
for the old volume under another prefix in `docker volume ls`.

### Notes

- Uploads contain PHI (packets and archived CSVs). They are served only through
  authenticated API routes, never through the public `/files/<path>` route.
- The app never deletes uploads. A replaced packet's scrubbed copies are
  renamed `superseded_*`, and cleaning them up is a job for the systems operator.
- For development you can use a host bind mount for the uploads directory
  instead of the volume, e.g. `- ./uploads:/opt/backend/uploads` in place of
  `- cnics-downloads:/opt/backend/uploads`.
- Ensure there is enough disk space on the VM hosting Docker; containers do not
  need their own disk allocation.
