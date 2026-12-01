## Project

Planning Poker is a static web application for agile estimation. Users join a shared room, vote privately, reveal votes together, and agree on an estimate.

- The frontend is this repository and is deployed to GitHub Pages.
- The backend is maintained separately.
- The product backlog is the source of truth for planned features and acceptance criteria.
- [README.md](README.md) describes setup and project structure.
- [docs/api-contract.md](docs/api-contract.md) is the source of truth for frontend/backend WebSocket behavior.

## Architecture

- Build the entire application as a single HTML file containing HTML, CSS, and JavaScript.
- Do not use frameworks, build systems, bundlers, or preprocessors.
- Use plain HTML, CSS, and vanilla JavaScript only.
- Keep runtime code, styles, and markup in the repository root entry HTML file unless project requirements later explicitly change this constraint.
- Do not implement or duplicate backend functionality in the frontend.

## Backend Contract

- Connect to `wss://planning-poker-backend-ymq7.onrender.com/ws`.
- Room and display-name parameters are mandatory:
  - `room`: lowercase alphanumeric segments separated by dashes; 4–128 characters.
  - `name`: 1–32 characters after trimming.
  - `deck`: optional frontend-controlled deck identifier, up to 32 characters after trimming.
- Treat every `state` message as a full snapshot and replace, rather than merge, client state.
- Store the `welcome.userId` and compare it with `state.users[].id` and `state.hostId`.
- Never send `userId` from the client; identify users by the backend connection mapping.
- Keep vote values private while `revealed` is false.
- Hide or disable reveal/reset controls for non-host users, but treat server `error` messages as authoritative.
- Do not invent authentication. Room IDs are shareable join codes.
- Every reconnect is a fresh session with a new user ID and no vote or regained host role.
- Follow [docs/api-contract.md](docs/api-contract.md) for message shapes, validation, errors, disconnect behavior, heartbeat behavior, and host promotion.

## Repository Conventions

- Keep documentation in Markdown under `docs/` or at the repository root.
- Keep agent-specific instructions and reusable skills under `.agents/skills/`.
- Preserve existing naming and file organization; make only focused changes.
- Validate changes in a browser where applicable and test WebSocket flows against the documented contract.
- Do not commit secrets or environment-specific credentials.
- Update directly related documentation when behavior or API usage changes.

## Working as an Agent

- Read `README.md`, `AGENTS.md`, and relevant files under `docs/` before making changes.
- Prefer implementation over speculative abstractions.
- Use the smallest single-file change that satisfies the request.
- Do not add dependencies for functionality that plain HTML, CSS, and JavaScript can provide.
- Verify responsive UI behavior, keyboard usability, and state transitions when editing the frontend.
- Surface errors and failed validation rather than hiding them behind fallback behavior.

## Git and Pull Requests

- Start with a descriptive feature branch.
- Inspect `git status` before staging so unrelated or untracked files are not included.
- Stage only task-related files.
- Commit with a meaningful imperative-mood message.
- Push the branch to the configured remote.
- Open a pull request with a concise summary and testing performed.
