# BLACKBOX Security Gate

BLACKBOX collects findings from security scanners, ranks them by real-world risk, and decides whether a change is safe to ship. It also records runtime alerts from Falco and links them to incidents.

It's a FastAPI service backed by PostgreSQL, with the rules written as an Open Policy Agent (OPA) policy.

## How it works

```mermaid
flowchart LR
    A[Trivy] --> N[Normalize]
    B[Gitleaks] --> N
    C[Semgrep] --> N
    N --> D[(PostgreSQL)]
    E[EPSS and CISA KEV] --> D
    D --> G{OPA policy}
    G -->|allowed| P[Check passes]
    G -->|violations| F[Check fails]
    R[Falco alerts] --> D
    D --> I[Incidents and postmortems]
```

1. **Scan:** GitHub Actions runs Trivy, Gitleaks and Semgrep on every push and pull request. Syft also creates a list of the software used (SBOM).
2. **Normalize:** adapters convert each scanner's report into one common format.
3. **Enrich:** the `/findings/enrich` endpoint adds the chance of exploitation (EPSS) and whether attackers already use the flaw (CISA KEV), then calculates a priority score.
4. **Decide:** the OPA policy compares the open findings with the service's importance.
5. **Respond:** findings and Falco events can be linked to an incident, which can produce a draft postmortem.

### Gate rules

The gate blocks a change if it has an open finding that is listed in CISA KEV, or one that is too severe for the service's tier:

| Service tier | Blocked severities |
|---|---|
| `critical` | medium, high, critical |
| `standard` | high, critical |
| `experimental` | critical |

The policy is in [`gate-service/policy/gate.rego`](gate-service/policy/gate.rego).

## Run it locally

You need Docker with Docker Compose. Ports 5432 and 8000 must be free.

```bash
git clone https://github.com/sakshamgoyal01/blackbox.git
cd blackbox

cp .env.example .env
cp gate-service/.env.example gate-service/.env
# Change the password in both files, and set your own BLACKBOX_API_KEY

docker compose up -d --build
docker compose exec gate-service alembic upgrade head
curl http://localhost:8000/health
```

The interactive API docs are at <http://localhost:8000/docs>.

### Try the gate

```bash
export KEY=<your BLACKBOX_API_KEY>

# 1. Register a service
curl -X POST http://localhost:8000/services \
  -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
  -d '{"name":"gate-service","repo_url":"https://github.com/sakshamgoyal01/blackbox","owner":"sakshamgoyal01","criticality_tier":"standard","environment":"dev"}'

# 2. Send a sample finding
curl -X POST http://localhost:8000/findings \
  -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
  -d @sample-findings.json

# 3. Ask for a decision
curl -X POST http://localhost:8000/gate/evaluate \
  -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
  -d '{"service":"gate-service","commit_sha":"abc123"}'
```

The sample finding has high severity, so the gate refuses it:

```json
{
  "allowed": false,
  "tier": "standard",
  "violations": [
    {
      "finding": "Hardcoded Secret",
      "severity": "high",
      "reason": "Severity threshold exceeded",
      "cve": null,
      "priority_score": null,
      "epss_score": null,
      "kev_listed": false
    }
  ]
}
```

## API

Every endpoint except `/health` needs the `X-API-Key` header.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Check that the service is running |
| `POST` | `/services` | Register a service |
| `GET` | `/services/{name}` | Get a service |
| `POST` | `/findings` | Send normalized findings |
| `GET` | `/findings?service=` | List a service's findings |
| `POST` | `/findings/enrich` | Add EPSS, KEV and priority scores |
| `GET` | `/findings/prioritized?service=` | List findings with their priority scores |
| `POST` | `/gate/evaluate` | Get the gate's decision for a commit |
| `POST`, `GET` | `/runtime-events` | Receive and list Falco events |
| `POST`, `GET` | `/incidents` | Open and list incidents |
| `GET`, `PATCH` | `/incidents/{id}` | Get or update an incident |
| `POST` | `/incidents/{id}/link` | Link a finding or runtime event |
| `GET` | `/incidents/{id}/context` | Get everything related to an incident |
| `POST` | `/incidents/{id}/postmortem/draft` | Create a draft postmortem |

## GitHub Actions

[`pr-scan.yml`](.github/workflows/pr-scan.yml) starts BLACKBOX inside the workflow, scans the code, and fails the check if the gate blocks the change. It needs these repository secrets:

| Secret | Used for |
|---|---|
| `GATE_API_KEY` | The API key shared by the workflow and the gate service |
| `TOKEN_GITHUB` | Commenting on pull requests |

## Project layout

```text
gate-service/
├── app/
│   ├── api/          HTTP endpoints
│   ├── normalize/    One adapter per scanner
│   ├── enrich/       EPSS, CISA KEV and priority scoring
│   └── services/     Gate, incident and postmortem logic
├── alembic/          Database migrations
├── policy/           OPA policy
└── scripts/          Steps used by GitHub Actions
deploy/               Falco configuration
```

## Status

This is a personal project under development. The pre-deploy workflow is still a placeholder, and there are no automated unit tests yet.
