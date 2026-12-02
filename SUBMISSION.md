# Submission

## 1. Fight card

Both official runs below use `ROWS=50 PRESET=medium`, the single local model `qwen2.5:3b` (1.93 GB, official digest `357c53fb659c`), official stock sha256 `13571dac3037`, official referee sha256 `f8ffb651e804` (`c90c3df`), `team.yml` sha256 `6f803fbd38e4`, 100% local requests via Otari, 0 answer-key flags, and pass `uv run fight.py check-card`.

### Primary run (`SEED=20261120` — +51.2 points, 95.5% net repair, 0 clean cells broken)

# Fight card: Otari Fight Night

**column-lock-cascade** beat the stock team by **+51.2 points**: net repair 95.5% vs 44.3% on 50 rows (63 messy, 88 problems), preset `medium`. Generated 2026-12-02T10:48:44+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Windows 11 (AMD64)
- CPU: AMD64 Family 23 Model 104 Stepping 1, AuthenticAMD
- RAM: 15 GB
- GPU: none detected
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8088

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams\stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 44.3% | **95.5%** (+51.2) |
| Problems fixed | 52 / 88 | 84 / 88 |
| Clean cells broken | 13 | 0 |
| Cells exactly right (reference) | 81.2% | 97.6% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 2 | 0 |
| Rows a model lost or garbled (kept as-is) | 24 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 38 | 16 |
| Request seconds (including failures) | 785.4 | 1039.8 |
| Requests | 14 | 45 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 23.0 | 49.5 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 83.3%, vendor 33.3%, amount 94.4%, category 31.6%, note 33.3%

Repair rate per column, yours: date 95.8%, vendor 95.2%, amount 100.0%, category 94.7%, note 83.3%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 14 | 45 |
| Errors | 0 | 0 |
| Prompt tokens | 19910 | 55047 |
| Completion tokens | 7278 | 8026 |
| Avg gateway latency (ms) | 56070 | 23074 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| drop-junk | qwen2.5:3b | 1 | 6 | 22.6 | 0 | 0 |
| fix-vendor | qwen2.5:3b | 8 | 57 | 238.7 | 0 | 0 |
| fix-amount | qwen2.5:3b | 6 | 57 | 160.9 | 0 | 0 |
| fix-category | qwen2.5:3b | 8 | 57 | 143.1 | 0 | 0 |
| fix-date | qwen2.5:3b | 8 | 57 | 183.8 | 0 | 0 |
| fix-note | qwen2.5:3b | 6 | 57 | 139.4 | 0 | 0 |
| dedup-groceries | qwen2.5:3b | 1 | 10 | 30.5 | 0 | 0 |
| dedup-dining | qwen2.5:3b | 1 | 6 | 36.5 | 0 | 0 |
| dedup-transport | qwen2.5:3b | 1 | 8 | 17.0 | 0 | 0 |
| dedup-utilities | qwen2.5:3b | 1 | 1 | 2.9 | 0 | 0 |
| dedup-rent | qwen2.5:3b | 1 | 11 | 22.4 | 0 | 0 |
| dedup-entertainment | qwen2.5:3b | 1 | 6 | 12.1 | 0 | 0 |
| dedup-health | qwen2.5:3b | 1 | 9 | 17.8 | 0 | 0 |
| dedup-office | qwen2.5:3b | 1 | 6 | 12.0 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| drop-junk | 387 | 218 | 1.0% | 2.2% | ollama: 1 |
| fix-vendor | 9619 | 2053 | 18.5% | 23.0% | ollama: 8 |
| fix-amount | 5961 | 1251 | 11.4% | 15.5% | ollama: 6 |
| fix-category | 9869 | 982 | 17.2% | 13.8% | ollama: 8 |
| fix-date | 11846 | 1505 | 21.2% | 17.7% | ollama: 8 |
| fix-note | 6616 | 1005 | 12.1% | 13.4% | ollama: 6 |
| dedup-groceries | 1512 | 117 | 2.6% | 2.9% | ollama: 1 |
| dedup-dining | 1279 | 347 | 2.6% | 3.5% | ollama: 1 |
| dedup-transport | 1386 | 117 | 2.4% | 1.6% | ollama: 1 |
| dedup-utilities | 994 | 17 | 1.6% | 0.3% | ollama: 1 |
| dedup-rent | 1566 | 147 | 2.7% | 2.2% | ollama: 1 |
| dedup-entertainment | 1291 | 77 | 2.2% | 1.2% | ollama: 1 |
| dedup-health | 1451 | 112 | 2.5% | 1.7% | ollama: 1 |
| dedup-office | 1270 | 78 | 2.1% | 1.2% | ollama: 1 |

Most request time: **fix-vendor** (23.0%). Most tokens: **fix-date** (21.2%).

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 12719
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=20261120 PRESET=medium ROWS=50 make fight`. Messy file sha256 `f244b6558da5`. Team file sha256 `6f803fbd38e4`, stock `13571dac3037`.

---

### Second unseen seed (`SEED=424242` — +25.0 points, 86.4% net repair, 1 clean cell broken)

# Fight card: Otari Fight Night

**column-lock-cascade** beat the stock team by **+25.0 points**: net repair 86.4% vs 61.4% on 50 rows (60 messy, 88 problems), preset `medium`. Generated 2026-12-02T11:17:47+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Windows 11 (AMD64)
- CPU: AMD64 Family 23 Model 104 Stepping 1, AuthenticAMD
- RAM: 15 GB
- GPU: none detected
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8088

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams\stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 61.4% | **86.4%** (+25.0) |
| Problems fixed | 58 / 88 | 77 / 88 |
| Clean cells broken | 4 | 1 |
| Cells exactly right (reference) | 86.4% | 90.8% |
| Duplicates kept | 0 | 3 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 0 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 45 | 10 |
| Request seconds (including failures) | 701.3 | 1017.8 |
| Requests | 12 | 45 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 31.8 | 44.8 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 93.8%, vendor 47.1%, amount 77.8%, category 58.6%, note 50.0%

Repair rate per column, yours: date 93.8%, vendor 76.5%, amount 94.4%, category 93.1%, note 62.5%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 45 |
| Errors | 0 | 0 |
| Prompt tokens | 17570 | 55603 |
| Completion tokens | 6719 | 8199 |
| Avg gateway latency (ms) | 58419 | 22584 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| drop-junk | qwen2.5:3b | 1 | 1 | 4.2 | 0 | 0 |
| fix-vendor | qwen2.5:3b | 8 | 59 | 186.5 | 0 | 0 |
| fix-amount | qwen2.5:3b | 6 | 59 | 158.6 | 0 | 0 |
| fix-category | qwen2.5:3b | 8 | 59 | 138.7 | 0 | 0 |
| fix-date | qwen2.5:3b | 8 | 59 | 189.3 | 0 | 0 |
| fix-note | qwen2.5:3b | 6 | 59 | 139.8 | 0 | 0 |
| dedup-groceries | qwen2.5:3b | 1 | 5 | 8.9 | 0 | 0 |
| dedup-dining | qwen2.5:3b | 1 | 8 | 59.2 | 0 | 0 |
| dedup-transport | qwen2.5:3b | 1 | 7 | 12.3 | 0 | 0 |
| dedup-utilities | qwen2.5:3b | 1 | 7 | 14.5 | 0 | 0 |
| dedup-rent | qwen2.5:3b | 1 | 9 | 61.5 | 0 | 0 |
| dedup-entertainment | qwen2.5:3b | 1 | 4 | 8.4 | 0 | 0 |
| dedup-health | qwen2.5:3b | 1 | 8 | 15.2 | 0 | 0 |
| dedup-office | qwen2.5:3b | 1 | 11 | 20.5 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| drop-junk | 237 | 41 | 0.4% | 0.4% | ollama: 1 |
| fix-vendor | 9727 | 1562 | 17.7% | 18.3% | ollama: 8 |
| fix-amount | 6086 | 1291 | 11.6% | 15.6% | ollama: 6 |
| fix-category | 10002 | 1013 | 17.3% | 13.6% | ollama: 8 |
| fix-date | 11969 | 1558 | 21.2% | 18.6% | ollama: 8 |
| fix-note | 6724 | 1052 | 12.2% | 13.7% | ollama: 6 |
| dedup-groceries | 1230 | 52 | 2.0% | 0.9% | ollama: 1 |
| dedup-dining | 1403 | 587 | 3.1% | 5.8% | ollama: 1 |
| dedup-transport | 1331 | 72 | 2.2% | 1.2% | ollama: 1 |
| dedup-utilities | 1332 | 97 | 2.2% | 1.4% | ollama: 1 |
| dedup-rent | 1462 | 593 | 3.2% | 6.0% | ollama: 1 |
| dedup-entertainment | 1170 | 52 | 1.9% | 0.8% | ollama: 1 |
| dedup-health | 1393 | 97 | 2.3% | 1.5% | ollama: 1 |
| dedup-office | 1537 | 132 | 2.6% | 2.0% | ollama: 1 |

Most request time: **fix-date** (18.6%). Most tokens: **fix-date** (21.2%).

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 12719
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=424242 PRESET=medium ROWS=50 make fight`. Messy file sha256 `f5c8e66ceb43`. Team file sha256 `6f803fbd38e4`, stock `13571dac3037`.

---

## 2. Team

**Architecture (`column-lock-cascade`, single `qwen2.5:3b` @ 1.93 GB):**

Rather than adding heavier models (which dilutes net repair per GB and pressures 16 GB RAM), we stayed on the exact same **1.93 GB `qwen2.5:3b`** model as `stock` and redesigned the pipeline around three structural bottlenecks we measured in the fight logs:

1. **Deterministic junk isolation (`isolate-junk` -> `drop-junk`):** Routing `by: id` with `"": drop-junk` sends only empty-id junk rows to a single cheap call (0.4%–2.2% of runtime) so real rows never see junk-drop instructions. Result: **0 junk kept** on both seeds.
2. **Column-locked single-task cascade via 1-model `vote` (`fix-vendor` -> `fix-amount` -> `fix-category` -> `fix-date` -> `fix-note`):** Stock asks a 3B model to fix all 5 columns simultaneously, causing `24` garbled rows and `13` broken clean cells on Seed `20261120`. Running `vote` with a single model (`models: [qwen2.5:3b]`) turns `pipeline.py`'s column guard into a structural lock so a stage can *never* corrupt unrelated columns, while compact 2-key JSON replies (`{"id", "<col>"}`) cut average gateway latency by >2x (`22–23s` vs `56–58s`), keep total completion tokens near stock (`8,026` vs `7,278`), and drop garbled rows from `24` to **`0`** across all 90 requests.
   - **Order matters:** `fix-vendor` canonicalizes casing, spacing, and near-duplicate transposition typos first. `fix-amount` runs *before* `fix-category` so swapped `(amount, category)` rows rescue the numeric price from `category` before `category` is overwritten. `fix-category` then maps canonical vendors to the 8 valid categories, and `fix-date` enforces US `MM/DD/YYYY` month-first parsing unless day > 12.
3. **Post-clean category-bucketed deduplication (`route-dedup` -> 8 `dedup-*` slices):** Shuffled duplicate IDs rarely share a small sequential batch. Routing by canonical `category` groups duplicate pairs into ~5–11 row slices, and running dedup *last* (after `date` and `note` are clean) prevents the 3B model from getting distracted trying to repair dates/notes during deduplication.

**Key measured iterations:**
- Benchmarking `qwen2.5:1.5b` (0.99 GB) on the same pipeline dropped net repair to 47.2% (corrupting decimal places in `amount`), confirming `qwen2.5:3b` is the pound-for-pound sweet spot (**49.5** and **44.8** net repair/GB vs stock's **23.0** and **31.8**).
- Comparing 4 paired dedup buckets (~16 rows/bucket) vs 8 per-category buckets (~5–11 rows/bucket) and moving dedup after `fix-date`/`fix-note` lifted `SEED=20261120` to **95.5% (+51.2 points) with 0 broken clean cells** and held **86.4% (+25.0 points)** on unseen `SEED=424242`.

---

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**
1. **Windows `git` CRLF line endings broke `check-card`:** Cloning on Windows with default `git core.autocrlf=true` checked out `fightnight/` and `teams/stock*` with CRLF (`\r\n`). Because `integrity.py` hashes raw disk bytes while `check-card` hashes `git show` LF blobs, a clean untouched clone failed `check-card` (producing stock sha `4114389c87b4` instead of `13571dac3037` and a referee sha mismatch) until running `git config core.autocrlf false` and re-checking out `fightnight/` and `teams/` in LF. Adding `.gitattributes` (`* text=auto eol=lf`) or normalizing `\r\n` inside `integrity.py` would prevent this trap on Windows.
2. **Duplicate drop semantics in `_merge()`:** `teams/stock/clean.md` instructs the model to mark `"drop": true` on the *second* copy of a duplicate `id`, but `_merge()` uses `by_id.setdefault(gid, a)`, which keeps only the *first* object returned for a duplicated `id` and silently discards `"drop": true` on the second copy. Reading `pipeline.py` revealed why prompts must instruct models to mark *every* occurrence of a duplicated `id` (which `_apply_drops` then keeps one copy of).
3. **Port 8000 conflict on Windows:** Switching to `GATEWAY_PORT=8088` and `OTARI_URL=http://localhost:8088` in `.env` worked cleanly, though the container startup log still prints `http://localhost:8000` (the internal port), which is slightly misleading until you remember the host port mapping.

**What did you look for in Otari (dashboard, logs, config) and not find?**
- Per-stage grouping or custom request tags (e.g. an optional `X-Otari-Stage` header or metadata label) in the Otari usage dashboard and `/api/v1/key/usage/summary`, so you can spot which pipeline stage caused latency or completion-token spikes directly in Otari rather than cross-referencing `fight-log.jsonl`.
- An opt-in local payload viewer in the dashboard to inspect why a specific batch jumped from ~80 to ~500 completion tokens during prompt tuning.

**Would you put Otari in front of your own local models after this? Why or why not?**
- Yes for multi-agent or multi-stage projects where per-key usage tracking, `otari-provider` locality headers, and a single OpenAI-compatible gateway across Ollama and remote providers are genuinely valuable. For a quick single-script local Ollama call on a CPU-only laptop, talking to Ollama directly is simpler, so Otari pays off most once you have multiple keys, stages, or mixed local/hosted routing.

---

## 4. Video

- **3-minute demo & walkthrough (real voice, 2:51):** https://youtu.be/-AnPXoRECRM

