1. Missing docker compose for local development
2. Root's CLAUDE.md should contain shared topics between FE and BE projects and redirect to backend/CLAUDE.md and frontend/CLAUDE.md files for each specific environment
3. Controllers are documentet but not following the standard of TSDocs. Not following the standard makes harder the automation and self-verification
4. No ADRs found. No ADR template proposed neither
5. Missing `AGENTS.md` following best practices in order to work using different models not from Anthropic
6. GET /api/v1/health — has a live
  implementation and a comment
  referencing a past OpenSpec flow, but
  the spec file was never committed (or
  was archived without leaving a
  spec.md). If you want the spec archive
  to be the source of truth, this one
  is missing.
7. The entire frontend — the specs are
  purely backend-oriented. That's a
  deliberate choice, but it means
  there's no spec coverage for what the
  SPA does, what pages exist, or how it
  manages auth state.
8. No tests found on backend folder


Top 3 carencias que más duelen:
- AGENTS file missing. Using non-anthropic agent clients would lead to unexpected behaviours because agent harness would not work as expected.
- Code docs not following standard TSDoc -> harder to automate docs verifications, risk to stale docs
- Root's claude.md mixed rules and definitions between FE and BE apps. Mixing this could lead agent to apply rules from FE to BE and reverse.

Top 3 cosas que ya están bien:
- OpenSpec initiated with some spec definitions
- Docs folder with the main PRD
- README with some information about useful commands