# CLAUDE.md — Agrihealth

This file provides context and conventions for AI assistants working in this repository.

---

## Project Overview

**Agrihealth** is an early-stage agricultural health application. The repository was initialized via Google AI Studio (Gemini) and is currently in the pre-development phase. No application code, dependencies, or configuration files exist yet beyond this documentation.

- **Domain:** Agricultural health / farm management
- **Origin:** Bootstrapped via [Google AI Studio](https://aistudio.google.com/apps)
- **Status:** Pre-development (only initial commit exists)

---

## Repository Structure

```
Agrihealth/
├── CLAUDE.md        # This file — guidance for AI assistants
└── README.md        # Project banner / intro
```

As the project grows, the structure should be updated in this file to reflect new directories, modules, and services.

---

## Technology Stack

Not yet defined. When the stack is chosen, document it here. Consider updating this section with:

- **Frontend:** (e.g., React, Vue, Next.js)
- **Backend:** (e.g., Node.js/Express, Python/FastAPI, Go)
- **Database:** (e.g., PostgreSQL, MongoDB)
- **AI/ML:** (e.g., Gemini API, Vertex AI)
- **Infrastructure:** (e.g., Docker, GCP, AWS)

---

## Development Workflows

### Getting Started

Since no project scaffold exists yet, the first contributor should:

1. Choose and initialize the technology stack.
2. Commit a `package.json` (or equivalent) and install dependencies.
3. Create a `.env.example` documenting required environment variables.
4. Update this file with run, test, and build commands.

### Placeholder Commands

Once the project is scaffolded, document commands here. Example patterns:

```bash
# Install dependencies
npm install           # Node.js
pip install -r requirements.txt  # Python

# Run development server
npm run dev

# Run tests
npm test

# Lint
npm run lint

# Build for production
npm run build
```

Replace these placeholders with the actual commands once they exist.

---

## Git Conventions

### Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Chores/tooling: `chore/<short-description>`
- AI-generated branches: `claude/<description>-<session-id>` (auto-generated)

### Commit Messages

Use the imperative mood and keep the subject line under 72 characters:

```
Add crop disease detection module
Fix nutrient recommendation calculation
Update README with setup instructions
```

Avoid vague messages like "fix bug" or "update code".

### Pull Requests

- Keep PRs focused on a single concern.
- Include a brief description of what changed and why.
- Reference any related issues.

---

## Key Conventions for AI Assistants

### Before Making Changes

1. **Read before editing.** Always read a file before modifying it.
2. **Understand scope.** Only change what is directly requested. Avoid opportunistic refactors.
3. **Check for existing patterns.** Match the style and conventions already present in the codebase.

### Code Quality

- Do not introduce security vulnerabilities (SQL injection, XSS, command injection, etc.).
- Do not add unnecessary abstractions or premature generalizations.
- Do not add comments unless the logic is genuinely non-obvious.
- Do not add error handling for impossible scenarios.
- Remove unused code entirely rather than commenting it out.

### Environment Variables

- Never hard-code secrets, API keys, or credentials.
- All secrets must come from environment variables.
- Document new variables in `.env.example` (with placeholder values, never real values).

### Testing

- Write tests alongside new features when a test framework is present.
- Do not break existing tests.
- Run the test suite before committing if possible.

### File Operations

- Prefer editing existing files over creating new ones.
- Never create files that aren't strictly required by the task.
- Do not create documentation files unless explicitly asked.

---

## Environment Configuration

No `.env` file exists yet. When one is created, document the required variables here and add a `.env.example` to the repository. Never commit real secrets.

---

## CI/CD

No CI/CD pipeline is configured. When one is added (e.g., GitHub Actions), document the workflow triggers, required secrets, and deployment targets here.

---

## Domain Context — Agrihealth

This section should be updated as product requirements are clarified. Potential domain concepts to be aware of:

- **Crops:** Types of crops, growth stages, planting/harvest cycles
- **Pests & Diseases:** Detection, classification, treatment recommendations
- **Soil Health:** Nutrient levels, pH, moisture tracking
- **Weather:** Integration with weather data APIs for forecasting
- **Farmers / Users:** Profiles, farm locations, crop history
- **Recommendations:** AI-driven advice based on sensor or image data

---

## Updating This File

This file should be kept current as the project evolves. Update it when:

- The technology stack is decided and scaffolded
- New major directories or modules are added
- Development, test, or build commands change
- New environment variables are introduced
- Architectural decisions are made
