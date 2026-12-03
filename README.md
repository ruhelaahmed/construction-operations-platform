# Construction Operations Platform

Modular construction operations platform covering payroll verification, budget/quantity tracking, scheduling, variance detection, and notifications.

## Features
- Clean, modular project structure ready for local development
- Environment-based configuration (secrets kept out of source control)
- Practical reference implementation you can extend for production use

## Tech Stack
Python, FastAPI, PostgreSQL, HCSS integrations, email automation

## Getting Started
### Python
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Configuration
Copy `.env.example` to `.env` and fill in required values. Never commit real secrets.

## Repository Hygiene
- No CI/CD pipelines are included in this repository
- Runtime artifacts (`node_modules`, `venv`, caches, sessions) are gitignored
- Replace placeholder credentials before running integrations

## License
This project is provided as source code for portfolio and development use. Add an explicit license file if you plan to redistribute.
