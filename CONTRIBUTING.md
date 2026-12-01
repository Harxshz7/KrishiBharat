# Contributing to KrishiBharat

Thank you for your interest in contributing to **KrishiBharat**. This document outlines the standards, workflows, and expectations for contributing to the project.

---

## Code of Conduct

We are committed to maintaining a respectful, inclusive, and collaborative environment for all contributors.

- Be constructive and respectful in code reviews, issues, and discussions.
- Focus on technical merit and user impact, especially for farmers and FPOs.
- Harassment, discrimination, or personal attacks will not be tolerated.
- Maintainers reserve the right to close issues, reject pull requests, or restrict participation for behavior that violates these standards.

---

## Reporting Bugs and Requesting Features

Before opening a new issue, search existing issues to avoid duplicates.

### Bug Reports
Include the following details:
- Clear summary of the problem and expected behavior
- Steps to reproduce
- Environment details (OS, Python/Node versions, browser if applicable)
- Relevant logs, error tracebacks, or screenshots (redact any sensitive data)

### Feature Requests
Include the following details:
- Problem being solved and which user role benefits (Farmer, FPO, Buyer, Logistics Provider, Admin)
- Proposed behavior or API/UI changes
- Any edge cases or trade-offs to consider

---

## Development Setup

### Prerequisites
- Python 3.11+
- Node.js 18+ and `npm`
- PostgreSQL 15+
- Redis 7+
- S3-compatible local storage (e.g., MinIO) for file upload testing

### 1. Fork and Clone
```bash
git clone https://github.com/<your-username>/KrishiBharat.git
cd KrishiBharat
git remote add upstream https://github.com/<your-org>/KrishiBharat.git
```

### 2. Backend Setup
```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env             # Update local DB, Redis, and JWT values
alembic upgrade head
```

Run the API and Celery worker:
```bash
uvicorn app.main:app --reload --port 8000
celery -A app.worker.celery_app worker --loglevel=info
```

### 3. Frontend Setup
```bash
cd frontend
npm install
cp .env.example .env             # Set VITE_API_BASE_URL=http://localhost:8000/api/v1
npm run dev
```

---

## Branching Strategy

We follow a structured branching model:

- `main` — Stable, release-ready branch. Direct commits are not allowed.
- `develop` — Integration branch for completed features and fixes.
- `feature/<short-description>` — New features (branched from `develop`), e.g., `feature/fpo-lot-aggregation`.
- `fix/<short-description>` — Bug fixes (branched from `develop`), e.g., `fix/net-realization-rounding`.
- `docs/<short-description>` — Documentation updates.

Always sync your branch with `upstream/develop` before opening a Pull Request:
```bash
git fetch upstream
git rebase upstream/develop
```

---

## Commit Message Conventions

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```text
<type>(<scope>): <short summary>
```

### Allowed Types
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Formatting or lint fixes (no logic change)
- `refactor`: Code restructuring without changing external behavior
- `test`: Adding or updating tests
- `chore`: Build, dependency, or tooling updates

### Examples
- `feat(matching): add distance penalty factor to buyer ranking`
- `fix(realization): handle zero transport cost in net calculation`
- `test(fpo): add unit tests for multi-farmer lot aggregation`
- `docs(readme): update local celery startup command`

---

## Pull Request Process

1. Ensure your branch is up to date with `develop`.
2. Keep PRs focused and reasonably sized; split unrelated changes into separate PRs.
3. Verify that all linters, formatters, and tests pass locally.
4. Fill out the PR description clearly:
   - What changed and why
   - Related issue number (e.g., `Closes #42`)
   - Screenshots or API request/response samples if applicable
   - Confirmation that tests were added or updated
5. Address all review comments before merging. At least one maintainer approval is required.

---

## Code Style Guidelines

### Frontend (TypeScript + React)
- Use strict TypeScript types; avoid `any` unless explicitly justified.
- Follow project **ESLint** and **Prettier** configurations.
- Run checks before committing:
  ```bash
  cd frontend
  npm run lint
  npm run format:check
  npm run typecheck
  ```
- Use `shadcn/ui` primitives and Tailwind CSS utility classes consistently; avoid inline styles unless required for dynamic map/chart dimensions.

### Backend (Python + FastAPI)
- Format code with **Black** and sort imports with **isort**.
- Add Python **type hints** to all function signatures, service methods, and Pydantic schemas.
- Run checks before committing:
  ```bash
  cd backend
  black --check .
  isort --check-only .
  ```
- Keep FastAPI route handlers thin: validate input with Pydantic schemas, enforce RBAC via dependencies, and delegate business logic to `app/services/`.

---

## Testing Expectations

Every behavioral change must be accompanied by tests:

- **Backend (`pytest`):**
  - Unit tests for service-layer logic, calculations, and edge cases.
  - Integration tests for API endpoints, database queries, and RBAC permission boundaries (verify unauthorized roles receive `403 Forbidden`).
  - Run with:
    ```bash
    cd backend
    pytest
    ```
- **Frontend:**
  - Component and utility tests for critical user flows (e.g., Net Realization Calculator inputs, form validation, role-restricted views).
  - Run with:
    ```bash
    cd frontend
    npm test
    ```

PRs that reduce test coverage on core services or break existing tests will not be merged.

---

## Working with Matching Engine & Net Realization Logic

The **Intelligent Matching Engine** and **Net Realization Calculator** are critical business logic. Errors here directly affect farmer income decisions and marketplace trust.

Follow these strict rules when modifying either module:

1. **Deterministic & Explainable:**
   - Every match score and ranking must be reproducible from its inputs.
   - Matching outputs must include human-readable explanation factors (e.g., distance, net price advantage, trust score contribution) rather than opaque scores.
2. **Financial Precision:**
   - Use `Decimal` (not floating-point `float`) for all monetary values, quantities, transport rates, storage fees, and deductions in the Net Realization Calculator (`Gross - Transport - Storage - Other Costs`).
   - Define and test explicit rounding rules.
3. **Comprehensive Edge-Case Testing:**
   - Test boundary conditions: zero costs, negative net realization, partial FPO lot fulfillment, missing price confidence scores, and expired offers.
4. **No Silent Formula Changes:**
   - Any change to scoring weights, cost formulas, or confidence thresholds must be documented in code comments, reflected in API schemas/docs, and explicitly highlighted in the PR description for maintainer review.

---

## Documentation Expectations

- Update `README.md` or module-level docs whenever you add or change environment variables, CLI commands, or architectural components.
- Keep FastAPI endpoint docstrings, Pydantic field descriptions, and OpenAPI tags accurate.
- Document non-obvious business rules and formula assumptions inline where they are implemented.

---

## Security Notes

- **Never commit secrets:** Do not commit `.env` files, API keys, JWT secrets, database passwords, or S3 credentials.
- **RBAC Enforcement:** Every protected endpoint must explicitly enforce role permissions (Farmer, FPO, Buyer, Logistics Provider, Admin) and resource ownership checks (e.g., a farmer or FPO can only modify their own listings).
- **Input Validation & File Uploads:** Validate all inputs via Pydantic and restrict uploaded file types and sizes before storing in S3-compatible storage.
- **Reporting Vulnerabilities:** Do not open public GitHub issues for security vulnerabilities. Contact the maintainers privately with reproduction details so a fix can be coordinated before disclosure.
