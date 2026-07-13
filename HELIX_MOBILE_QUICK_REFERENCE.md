# Helix — mobile quick reference

**Open this file on GitHub (correct link):**  
https://github.com/michabr4/AI-Tool-Comparison/blob/main/HELIX_MOBILE_QUICK_REFERENCE.md

(Do **not** use `michabr4/helix` — that file is not in the helix repo yet.)

---

## Open the real app (not the mockup)

| What | URL |
|------|-----|
| React app | http://localhost:3001 |
| Login | http://localhost:3001/login |
| Agent console | http://localhost:3001/console |
| HTML ops UI | http://localhost:3000 |
| Mockup only (static) | https://michabr4.github.io/helix/ |

**Login**

- Email: `admin@serviceflow.local`
- Password: `ChangeMe123!`

---

## Agents built (16 of 20)

1. Status Report  
2. Incident First-Response  
3. QBR Assembly  
4. Customer Health  
5. Renewal Risk  
7. Escalation Prediction  
8. SLA Monitor  
10. Post-Incident Doc  
11. Onboarding Orchestration  
12. Exec Comms (on-demand only)  
13. Adoption Gap  
14. VoC Synthesis  
15. Change Impact  
16. Resource Utilization  
18. Financial Forecast  
19. Delivery Benchmark  

**Not built yet:** Meeting Intel (6), RAID Maintenance (9), Portfolio Briefing (20).

---

## See what cron jobs did

**1. Backend logs** (terminal)

```bash
cd backend && npm run dev
```

Look for JSON lines: `scheduler_sync_*` and `agent_error`.

**2. Database** (full agent reports)

```sql
SELECT agent_name, status, error, output
FROM mgm.agent_jobs
ORDER BY created_at DESC
LIMIT 5;
```

**3. API** (after login)

- `GET /api/v1/agents/status`
- `GET /api/v1/agents/approvals/pending`

**4. UI**

- Console page: `/console` (summary only)

**5. Run one agent now** (admin)

```bash
POST /api/v1/agents/run
{"agentId": "agent-01-status-report"}
```

---

## Why agents show no output today

- Every agent calls Claude in **Reason** and **Report**.
- Without `ANTHROPIC_API_KEY`, runs fail with no `output`.
- Integration syncs run but usually `processed: 0` without real Cisco API keys.
- Seed DB is thin: 1 incident, 0 SLA rows, 0 VoC rows.

---

## Anthropic key / Safe Data

**Problem:** Safe Data may have your key, but Helix only reads:

```
process.env.ANTHROPIC_API_KEY
```

from `backend/.env` at startup. This run did not inject Safe Data into the backend.

**Fix**

1. Put key in `helix/backend/.env`:
   ```
   ANTHROPIC_API_KEY=sk-ant-...
   ```
   **OR** attach a Cursor Cloud Environment that sets it.

2. Restart backend (`npm start` or `npm run dev`).

3. Test — job should be `completed` not `error`:
   ```sql
   SELECT status, error FROM mgm.agent_jobs ORDER BY created_at DESC LIMIT 1;
   ```

---

## Start Helix locally

```bash
git clone https://github.com/michabr4/helix.git
cd helix
docker-compose -f docker-compose.dev.yml up -d

cd backend
cp ../.env.example .env
# set JWT secrets + ANTHROPIC_API_KEY
npm ci && npm run build && npm run migrate && npm start

cd ../frontend
npm ci && npm run dev
```

---

## Latest big commit (Jul 13, 2026)

`52cfa9a` — 7 new agents, Adoption page, API `/api/v1/*` routing fix for Sentiment, Journey, Console, Adoption.

---

*Generated for mobile viewing. Full plan: `docs/DEVELOPMENT_PLAN.md`*
