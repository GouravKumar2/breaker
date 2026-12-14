# Breaker

Breaker is a tool that tries to find an input that exposes a bug in a submitted
Python or C++ solution. It uses an LLM to choose test-generation and execution
steps, but every verdict is based on real program execution against a generated
reference implementation.

The project includes:

- a FastAPI backend and browser UI
- an agent that generates tests, executes solutions, and minimizes failures
- Python and C++ sandbox execution
- a SQLite run-history database
- a resumable evaluation harness for known correct and buggy solutions

## How it works

1. Paste a problem statement and a proposed solution.
2. Breaker creates a reference implementation and adversarial test cases.
3. It runs the submitted solution and reference on the same inputs.
4. A differing output or runtime failure produces a failing input.
5. The failing input is minimized, and the run is stored in the database.

The agent supports `generic` and `boundary` test-generation strategies.

## Requirements

- Python 3.10 or newer
- A Gemini API key
- A C++ compiler (`g++`) only if you want to test C++ submissions

## Setup

Create and activate a virtual environment from the project root:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Copy the example environment file:

```powershell
Copy-Item .env.example .env
```

Set your API key in `.env`:

```dotenv
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-3.5-flash-lite
DATABASE_URL=sqlite:///./breaker.db
LLM_CACHE=breaker_llm_cache.jsonl
```

`GEMINI_THINKING_BUDGET` is optional. For example:

```dotenv
GEMINI_THINKING_BUDGET=0
```

## Run the web app

```powershell
uvicorn app.main:app --reload
```

Open <http://127.0.0.1:8000>.

The API also exposes:

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/break` | `POST` | Start an analysis run |
| `/jobs/{job}` | `GET` | Read live job status and agent steps |
| `/runs` | `GET` | List recent runs |
| `/runs/{run_id}` | `GET` | Read run details and test results |
| `/examples` | `GET` | List built-in example problems |

Interactive API documentation is available at
<http://127.0.0.1:8000/docs>.

## Run evaluations

The evaluation harness tests known correct solutions and buggy mutants:

```powershell
python -m eval.run_eval
python -m eval.run_eval --problems max_subarray --strategies boundary
python -m eval.run_eval --problems lower_bound longest_inc_run --n-tests 20
```

Useful options:

- `--mutants-per-type <n>`: limit generated mutants per bug type
- `--n-tests <n>`: set the test limit
- `--seed <n>`: set mutant-generation randomness
- `--ref-validation on|off`: validate the generated reference against statement examples
- `--no-confirm`: skip dropping mutants without a confirmed witness
- `--report-only`: rebuild reports from existing raw results

Evaluation output is written to:

- `eval/results/raw.jsonl`
- `eval/results.csv`
- `eval/results.md`

LLM responses are cached to `eval/cache/llm_cache.jsonl` by the evaluation
harness, while the web app uses `breaker_llm_cache.jsonl` by default.
Rerunning evaluation is resumable and typically reuses cached responses.

## Smoke scripts

The scripts in `scripts/` exercise individual parts of the system:

```powershell
python scripts\smoke_core.py
python scripts\smoke_sandbox.py
python scripts\smoke_db.py
python scripts\smoke_llm.py
python scripts\smoke_agent.py
python scripts\smoke_shrink.py
```

If the script that calls the LLM fails, verify `GEMINI_API_KEY` and
`GEMINI_MODEL` in `.env`.

## Database

The default database is `sqlite:///./breaker.db`. Set `DATABASE_URL` to use
another SQLAlchemy-supported database:

```dotenv
DATABASE_URL=sqlite:///./breaker.db
```

PostgreSQL dependencies are included, so a URL such as
`postgresql+psycopg://user:password@host/database` can be used.

## Sandbox safety

Submitted code is executed on the host in an isolated temporary working
directory. The implementation applies time, memory, output, file-size,
environment, and process limits where supported.

This is **not a security boundary**: submitted code may still read files
accessible to the current user, including environment files, and is not
suitable for running untrusted code in a public multi-tenant service.
Use a container or virtual machine with network and filesystem restrictions
for production or public deployments.
