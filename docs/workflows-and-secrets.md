# Day-to-Day Workflows & Key Management

When [`hooks/guard.py`](../hooks/guard.py) blocks an agent from reading `.env` or running `source .env`, the goal is simple: keep live credentials out of the LLM context and session transcripts while keeping your local dev loop fast.

## Quick Path: Choose Your Workflow

| Situation | Recommended workflow | Agent can restart solo? |
|---|---|---|
| Teams or frequent server/test restarts | **Runtime injection** (`op run`, `infisical run`, `doppler run`) with `.env.template` | Yes |
| Local proxies, DBs, or services needing real `.env` | **Human-started daemon** in your terminal + `.env.example` for agent tests | Daemon: manual / Tests: yes |
| Local convenience without a secret manager | **Wrapper / `Makefile` / `direnv exec`** (with strict no-log rules) | Yes (reduced isolation) |
| Python virtual environments (`.venv`, `uv`, `pytest`) | Invoke `.venv/bin/python` or `uv run` normally | Yes |

---

## 1. Runtime Secret Injection (Recommended for Automatic Restarts)

Instead of storing plaintext secrets in a workspace `.env` file and asking the user to run every restart manually, store references in a safe template file and inject secrets into process memory at launch.

1. Commit a `.env.template` (explicitly allowed by [`hooks/guard.py`](../hooks/guard.py)):
   ```env
   DATABASE_URL="op://Dev/App/database_url"
   OPENAI_API_KEY="op://Dev/OpenAI/api_key"
   ```
2. Document the execution wrapper in your repository's `CLAUDE.md` / `AGENTS.md` so the agent uses it automatically:
   ```bash
   # 1Password CLI
   op run --env-file=.env.template -- uv run pytest

   # Infisical CLI
   infisical run -- npm run dev

   # Doppler CLI
   doppler run -- caddy run --config Caddyfile
   ```
3. **Why it works:** `.env.template` contains no secrets, and the CLI injects real values straight into the child process's memory. The agent can start, stop, and restart services as needed without `.env` ever entering its context.

> [!IMPORTANT]
> Make sure the wrapped command does not dump environment variables or print secret values in stack traces — `stdout` and `stderr` still return to the agent's context.

---

## 2. Human-Started Daemons + Safe Templates (Zero Extra Tooling)

If you prefer a standard local `.env` file without adopting a secret manager:

1. **You start credentialed services once in your terminal:**
   ```bash
   set -a && source .env && set +a
   caddy run --config scripts/local-ollama/Caddyfile
   ```
   Once the service is listening (for example on `localhost:8090`), the agent can send requests to that endpoint without reading `.env`. Use a watcher (such as `watchexec` or `docker compose watch`) if you want automatic reloads when config files change.
2. **The agent develops and tests against safe templates:**
   Keep `.env.example`, `.env.sample`, or `.env.template` populated with non-sensitive dummy values. The agent can read these files and run unit/integration suites freely.
3. **You run final `.env`-backed smoke tests:**
   When a CLI requires `--env-file .env` against live credentials, the agent hands you the exact command to run in your shell and you share back only the non-secret output.

---

## 3. Local Wrappers, `Makefile`, and `direnv exec` (Know the Tradeoffs)

[`hooks/guard.py`](../hooks/guard.py) inspects the **command string and tool arguments** — it does not open or parse the contents of shell scripts (`scripts/*.sh`) or `Makefile` targets.

That means a wrapper command that does not mention `.env` on the command line (for example `make dev`, `bash scripts/run-proxy.sh`, or `direnv exec . pytest`) is **allowed** by Layer 1 even if the script internally loads `.env`.

Before relying on wrappers, weigh the security tradeoffs:

- **No `set -x` or env dumps:** Never echo loaded variables or run `env` inside the wrapper; any output on `stdout`/`stderr` goes into the agent context.
- **Keep wrappers outside agent-editable paths when handling sensitive keys:** Because Layer 1 shell parsing is heuristic, if an agent can edit `scripts/run-proxy.sh`, it could modify the script to print secrets.
- **Prefer Pattern 1 or Pattern 2 for production, cloud, or paid API keys.** Use wrappers only for low-risk local workflows where you accept that tradeoff.

---

## 4. `.venv` vs `.env` (Python Projects)

`agent-secret-guard` **does not block Python virtual environments**. `.venv`, `.venv/bin/python`, `source .venv/bin/activate`, and `uv run` are all allowed because [`hooks/guard.py`](../hooks/guard.py) checks for `.env`, `.env.*`, `*.env`, keys, and credential files — not `venv`.

A Python command is only blocked when the command string itself references `.env` (for example `source .env && .venv/bin/pytest` or `uv run python -m app --env-file .env`). In that case, apply Pattern 1, 2, or 3 above.

---

## Key Management Checklist

- [ ] Real secrets live in a secret manager (`op`, `infisical`, `doppler`) or in a gitignored `.env` that only you load.
- [ ] Safe placeholders live in `.env.example`, `.env.sample`, or `.env.template` so the agent knows expected variable names.
- [ ] `AGENTS.md` / `CLAUDE.md` specifies your project's approved runner command (`op run ...`, `make ...`, or dummy test env).
- [ ] `.gitignore`, `.pre-commit-config.yaml` (`gitleaks` + `detect-private-key`), and GitHub Push Protection backstop Layer 1 (see [GitHub Guardrails](github-guardrails.md)).
- [ ] If a key ever leaks into git or agent output, rotate it immediately using the [Secret Leak Response Runbook](secret-leak-runbook.md).
