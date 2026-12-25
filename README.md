# ProcurementHub

Supplier-side service for procurements under **44-FZ** and **223-FZ**. It follows a procurement from the notice through contract performance: procedural deadlines on the production calendar, bid and performance security, complaints to the control body, and contractual penalties.

> Not legal advice. Every calculated value is returned with the norm it rests on; counsel decides the outcome.

---

## What this is

A FastAPI backend for a supplier who loses procurements and money on formalities:

- the complaint deadline against notice terms, or against a protocol, is missed by a day;
- a bid-security guarantee is taken for less than a month after the bid-submission deadline;
- a price cut of 25% or more goes through without the one-and-a-half security under art. 37 of 44-FZ;
- penalties are counted without the day of actual performance;
- the customer’s unilateral refusal is noticed when a couple of days remain before it takes effect, and the cure window is already gone.

Spreadsheets and calendar reminders do not know weekend transfers or Civil Code art. 193.

What the service does:

- **Deadlines.** Each procurement gets a timeline, and every date carries its statutory basis (part and article). Calculation follows arts. 191–193 of the Civil Code and the production calendar (Labor Code art. 112 plus Government decrees on weekend transfers). Periods of “not less than N days” are counted conservatively: N full days must elapse between the events.
- **Notice defects.** A bid-submission period shorter than the minimum in art. 42 of 44-FZ, or arts. 3.2 or 3.4 of 223-FZ, is flagged automatically. After a notice is amended, the extension of the period is checked.
- **Bid readiness.** The check covers:
  - the uniform requirements of part 1 of art. 31 of 44-FZ, from the participant’s declaration;
  - the register of unscrupulous suppliers (RNP), part 1.1 of art. 31;
  - SME status;
  - the amount and validity of bid security (part 4 of art. 44);
  - a preview of performance security with the anti-dumping rules (art. 37, art. 96).
- **Complaints.** The filing deadline depends on the subject of the complaint (part 2 of art. 105 of 44-FZ, part 4 of art. 18.1 of 135-FZ). The service checks standing to complain (items 2 and 4 of part 2 of art. 105), the one-complaint rule for notice provisions, and the bar on refiling after withdrawal (part 6 of art. 105). Only a lawyer or an administrator may file, and they must record the approval basis. Review time and the three-month window for a court challenge of the decision are calculated as well.
- **Contract.** Signing window (art. 51 of 44-FZ, part 15 of art. 3.2 of 223-FZ); required security with the good-faith reduction (part 3 of art. 37) and the SME exemption (part 8.1 of art. 96); the ban on an advance under dumping (part 13 of art. 37); stages, acceptance (part 13 of art. 94) and payment (part 13.1 of art. 34 of 44-FZ, part 5.3 of art. 3 of 223-FZ); reduction of security (parts 7.2–7.3 of art. 96).
- **Liability.** Penalties at 1/300 of the key rate (parts 5 and 7 of art. 34), with the day of performance included; fines on the scale of Government Decree No. 1042, capped at the contract price (items 11–12); unilateral refusal (parts 13, 14 and 16 of art. 95): cure period, effective date, and the deadline to apply to the RNP.
- **NMCK.** Comparable-market-price method under Ministry of Economic Development Order No. 567: coefficient of variation, 33% homogeneity threshold, and the cap on adjusting prices taken from the contract register.
- **Monitoring.** Celery beat creates deadline and expiring-guarantee alerts once an hour, without duplicates.
- **Audit.** An append-only action log: an HMAC chain per tenant, with an integrity check.

Counterparty screening — beneficial owners (115-FZ), tax due diligence under art. 54.1 of the Tax Code, and list screening — lives in the separate project **CounterpartyDD**. ProcurementHub does not duplicate it. This service checks only whether the participant meets procurement-law requirements (art. 31 of 44-FZ) on the declaration. A deeper look at a future counterparty or co-performer belongs in CounterpartyDD.

---

## Architecture

```
src/procurement_hub/
  core/            settings (PH_*), Moscow clock and date, PASETO v4.local, bcrypt, HMAC
  domain/          pure calculations, no I/O:
                   calendar, terms (Civil Code arts. 191–193), deadlines, securities,
                   penalties, nmck, eligibility, identifiers
  application/     use-case services; UnitOfWork; Actor (tenant_id and role come only from the token)
  infrastructure/  SQLAlchemy 2 async (PostgreSQL), Redis (login throttling), Celery (deadline scan)
  api/             FastAPI, 72 endpoints under /api/v1
migrations/        Alembic
scripts/           seed_demo.py — fictitious demo data
```

```mermaid
flowchart LR
  Client -->|REST /api/v1| API["FastAPI :8000 → host :20900"]
  API --> APP[Application services]
  APP --> DOM[Domain calculations]
  APP --> PG[(PostgreSQL 17, internal)]
  API --> Redis[(Redis, internal)]
  Worker["Celery worker + beat"] --> PG
  Worker --> Redis
```

- **Tenant isolation.** Every object is reached through the tenant’s procurement taken from the token. Another tenant’s object returns 404.
- **Roles.** `ADMIN`, `BID_MANAGER`, `LEGAL_COUNSEL`, `CONTRACT_MANAGER`, `VIEWER` (read-only). Filing and withdrawing a complaint is limited to `LEGAL_COUNSEL` and `ADMIN`.
- **CORS.** Off by default. Allowed origins are set explicitly in `PH_CORS_ORIGINS`. Credentials are not allowed.
- **Secrets.** Tokens and the audit chain require secrets of at least 32 characters. There are no default secret values. Access and refresh tokens differ by an implicit assertion. Refresh checks that the user still exists.
- **Audit log.** The chain is serialized with `pg_advisory_xact_lock`. A test checks that concurrent writes leave the chain intact.

The Compose stack is `api`, `worker` (Celery worker with embedded beat), one-shot `migrate`, `postgres` (PostgreSQL 17), and `redis`. The API listens on container port **8000**.

---

## Quick start

### Prerequisites

- Docker + Docker Compose v2
- `make`
- `curl`
- Python 3.13+ and [uv](https://github.com/astral-sh/uv) only if you run the API on the host

### Go

```bash
make setup
```

One command creates `.env` (secrets generated), builds the images, starts the stack, applies migrations, and waits for health.

| What | URL |
|------|-----|
| API | http://127.0.0.1:20900 |
| Docs | http://127.0.0.1:20900/docs |
| Health | http://127.0.0.1:20900/api/v1/health |

Demo data: `make seed`.

Demo users: `admin@procurement-demo.ru`, `bid_manager@…`, `legal_counsel@…`, `contract_manager@…`, `viewer@…`. Password: `demo-password-2026`, overridable with `PH_DEMO_PASSWORD`.

Every organisation, INN, OGRN and procurement identification code (IKZ) in the demo data and the tests is fictitious. Checksums are valid, and the region code `00` does not exist. The demo key rate uses the actual Bank of Russia values for 2026.

### On the host

Against Postgres and Redis from `docker-compose.debug.yml`:

```bash
make local-install
export PH_TOKEN_SECRET=... PH_AUDIT_SECRET=...          # at least 32 characters
export PH_DATABASE_URL=postgresql+asyncpg://ph:...@localhost:20901/procurement_hub
export PH_REDIS_URL=redis://:...@localhost:20902/0
uv run alembic upgrade head
uv run python scripts/seed_demo.py
uv run uvicorn procurement_hub.main:app --reload
uv run celery -A procurement_hub.infrastructure.worker:celery_app worker -B --loglevel=info
```

---

## Non-standard ports (209xx block)

Host ports come from `.env.example` and can be overridden with `*_HOST_PORT` in `.env`.

| Service | Host port | Published by default? |
|---------|-----------|------------------------|
| API | **20900** | yes — `127.0.0.1` only; container port 8000 |
| PostgreSQL | **20901** | no — `docker-compose.debug.yml` |
| Redis | **20902** | no — `docker-compose.debug.yml` |

Postgres and Redis stay on the Compose network so this stack can sit next to other local projects.

```bash
docker compose -f docker-compose.yml -f docker-compose.debug.yml up -d
```

---

## Make targets

`make help` prints the list. `make setup` is `check-deps → env → check-ports → build → up → wait → migrate → urls`.

| Target | Purpose |
|--------|---------|
| `make setup` | Full install from a fresh clone |
| `make env` | Copy `.env.example` → `.env` and generate secrets |
| `make up` / `make down` | Start / stop the stack (data kept on `down`) |
| `make logs` | Tail logs (`make logs s=api`) |
| `make ps` | Service status |
| `make migrate` | `alembic upgrade head` |
| `make seed` | Fictitious demo data |
| `make test` | Unit, API and integration tests in the `test` profile, on PostgreSQL + Redis |
| `make lint` / `make fmt` | `ruff check` + format check / format and fix |
| `make check-migrations` | `alembic check` |
| `make shell` | Shell in the API container |
| `make clean` | Stop and remove this project’s containers, volumes and local images |
| `make local-install` / `local-test` / `local-lint` | Host-side uv workflow |

---

## API

All routes are under `/api/v1`. Auth is `Authorization: Bearer <paseto-token>`.

| Group | Endpoints |
|-------|-----------|
| Auth, health | `/auth/login`, `/auth/refresh`, `/auth/me`, `/health`, `/health/ready` |
| Calculators | `/calendar/{year}`, `/calc/notice-deadline`, `/calc/complaint-deadline`, `/calc/bid-security`, `/calc/performance-security`, `/calc/penalty`, `/calc/fine`, `/calc/nmck`, `/calc/eligibility`, `/key-rates` |
| Participants | `/participants`, `/participants/{id}/declaration`, `/participants/{id}/eligibility` |
| Procurements | `/procurements` (CRUD), `/transition`, `/amendments`, `/timeline`, `/nmck` |
| Bids and security | `/procurements/{id}/bids`, `/bids/{id}/readiness`, `/submit`, `/withdraw`, `/result`, `/procurements/{id}/guarantees`, `/guarantees/expiring` |
| Complaints | `/procurements/{id}/complaints`, `/complaints/{id}/file`, `/register`, `/decision`, `/withdraw` |
| Contract | `/procurements/{id}/contract`, `/contracts/{id}/stages`, `/stages/{id}/deliver`, `/accept`, `/pay`, `/contracts/{id}/claims/penalty`, `/claims/fine`, `/claims/{id}/settle`, `/refusal`, `/cure`, `/terminate`, `/security-reduction`, `/timeline` |
| Monitoring | `/alerts`, `/alerts/scan`, `/alerts/{id}/acknowledge`, `/analytics/summary`, `/audit/{resource_id}`, `/audit-chain/verify` |

Swagger UI: http://127.0.0.1:20900/docs

---

## Testing

In the container, with Postgres and Redis already up:

```bash
make lint                     # ruff check and format --check
make test                     # unit, API and integration tests on PostgreSQL + Redis
make check-migrations         # alembic check
```

On the host (SQLite for unit and API tests; integration tests behind the `integration` marker):

```bash
make local-lint
make local-test
PH_TEST_DATABASE_URL=postgresql+asyncpg://... PH_TEST_REDIS_URL=redis://.../0 uv run pytest -m integration
```

Results as of 16 October 2026:

- 129 tests: 97 unit tests, including Hypothesis properties for the calendar, terms, securities, penalties, NMCK and identifiers; 25 API scenarios; 7 integration tests on PostgreSQL 17 and Redis;
- coverage 97%;
- `ruff` clean;
- `alembic check` with no drift;
- uvicorn and the Celery worker started against real PostgreSQL and Redis.

---

## Limitations

- **Calendar.** The production calendar is built in for 2026 and 2027 only. Any other year returns `CALENDAR_OUT_OF_RANGE`. A new year is one entry in `domain/calendar.py` after the transfer decree is published.
- **Deadline method.** Conservative: “not less than N days before” means N full days between the dates, and “in ten days” means not earlier than the 11th day. Control-body practice is sometimes softer; this count is the one that does not miss a deadline.
- **Penalties and 223-FZ.** Under 223-FZ, penalties, fines, unilateral refusal and the extension of deadlines after an amendment are set by the procurement regulation and the contract, so they are not calculated: the service returns an explanatory error. Security caps for SME procurements under Government Decree No. 1352 are not modelled.
- **Rate used for penalties.** The key rate is taken on the calculation date, or on a date you pass. The rate table is maintained by hand via `POST /key-rates`. There is no Bank of Russia API client.
- **Out of scope:**
  - fines under items 5, 7 and 8 of Government Decree No. 1042 (contracts for the right to conclude a contract, the contractor’s own work, engaging SMEs);
  - amendment of essential contract terms (art. 95 part 1);
  - document storage;
  - EIS and e-platform integration: dates are entered by hand.
- **Counsel decides.** Each value comes back with the norm it rests on.

---

## Legal basis

Texts checked against ConsultantPlus on 16 October 2026, in the editions then in force.

- **44-FZ** (Federal Law of 05.04.2013 No. 44-FZ). Latest amendments: 04.08.2026, No. 278-FZ, 279-FZ and 330-FZ.
  - ч. 3 ст. 42: the notice is published “электронного конкурса не менее чем за пятнадцать дней до даты окончания срока подачи заявок”; “электронного запроса котировок не менее чем за четыре рабочих дня” (an electronic tender at least fifteen days before the bid deadline; an electronic request for quotations at least four working days).
  - ч. 2 и 4 ст. 44: bid security 0.5–1% of NMCK (up to 20 million RUB) or 0.5–5%; the guarantee is valid “не менее месяца с даты окончания срока подачи заявок” (at least one month from the bid-submission deadline).
  - ч. 1 ст. 37: anti-dumping applies “если при проведении конкурса или аукциона… предложена цена контракта, которая на двадцать пять и более процентов ниже” (a tender or auction price twenty-five percent or more below NMCK). ч. 13 ст. 37: “Выплата аванса… не допускается” (no advance).
  - ч. 6 ст. 96: performance security “от одной второй процента до тридцати процентов” (from one half of one percent to thirty percent).
  - ч. 1–3 ст. 51 (conclusion of the contract); ч. 13 ст. 94 (acceptance — twenty working days).
  - ч. 5, 7 и 13.1 ст. 34: a penalty for each day of delay, “начиная со дня, следующего после дня истечения установленного контрактом срока” (starting the day after the contractual deadline); payment within seven working days at most.
  - ч. 13 ст. 95: a unilateral-refusal decision “вступает в силу и контракт считается расторгнутым через десять дней с даты надлежащего уведомления” (takes effect, and the contract is deemed terminated, ten days after proper notice); ч. 14 и 16 ст. 95.
  - п. 1 ч. 2 ст. 105: “участник закупки вправе подать только одну жалобу на положения извещения” (only one complaint against the notice provisions). ч. 6 ст. 105: after withdrawal the participant “не вправе повторно подать жалобу на те же действия” (may not complain again about the same actions).
  - ч. 3 ст. 106: a complaint is considered “в течение пяти рабочих дней с даты поступления” (within five working days of receipt); ч. 9 ст. 106 (court challenge).
  - ст. 31 (uniform requirements, RNP); ч. 9 ст. 104 (two years on the RNP).
- **223-FZ** (Federal Law of 18.07.2011 No. 223-FZ), edition of 08.08.2024 No. 318-FZ.
  - ч. 15 ст. 3.2: the contract is concluded “не ранее чем через десять дней и не позднее чем через двадцать дней с даты размещения… итогового протокола” (not earlier than ten days and not later than twenty days after the final protocol is published).
  - ч. 17, 19, 21, 23 и 27 ст. 3.2; ч. 3 ст. 3.4 (SME procurements: 7 or 15 days; limits of 30, 15 and 7 million RUB).
  - ч. 5.3 ст. 3: payment “не более семи рабочих дней с даты приемки” (no more than seven working days from acceptance); ч. 10–11 ст. 3 (challenge).
- **135-FZ** (Federal Law of 26.07.2006 No. 135-FZ), art. 18.1, edition of 08.03.2026 No. 51-FZ, read with Constitutional Court Ruling of 29.04.2026 No. 29-P.
  - ч. 4: a challenge “не позднее десяти дней со дня подведения итогов торгов” (no later than ten days after the bidding results).
  - ч. 14: “в течение семи рабочих дней со дня поступления жалобы” (within seven working days of receipt), ч. 14.1 (one extension); ч. 23 (three months to go to court).
- **Civil Code**, arts. 191–193 (start of a term, end of a term, shift to a working day). **Labor Code**, art. 112. Government decrees on weekend transfers: 24.09.2025 No. 1466 (for 2026) and 17.09.2026 No. 1187 (for 2027).
- **Government Decree of 30.08.2017 No. 1042**, edition of 02.08.2019: item 3 (fine scale: 10% at a price up to 3 million RUB, down to 0.1% above 10 billion), item 4 (SME: 1%, “не более 5 тыс. рублей и не менее 1 тыс. рублей”), items 6, 9, 11 and 12.
- **Ministry of Economic Development Order of 02.10.2013 No. 567**: item 3.16 (adjustment of prices from the contract register), items 3.19 and 3.20.2 (“совокупность значений… считается неоднородной, если коэффициент вариации цены превышает 33%”), item 3.21 (NMCK formula).
- **Supreme Court Plenum Resolution of 24.03.2016 No. 7**, item 65: the claimant may demand a penalty “по день фактического исполнения обязательства” (through the day of actual performance).
- **Bank of Russia key rate**, [cbr.ru](https://www.cbr.ru): 14.00% from 27.07.2026; the same rate was in force on 16.10.2026.

Case law other than that Plenum clarification is not used.

---

## License

MIT — Copyright (c) 2026 Pavel (d1g-1t)
