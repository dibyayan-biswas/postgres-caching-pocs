# Engineering POCs
Each top-level folder is one short experiment that answers one question with a measured number.
Every folder has a Makefile (up, test, break, measure, down) and a README with 5 lines:
Question · How I broke it · Fix · Number · Lesson.

Rules for Claude:
- Never write the core logic of a POC (locks, idempotency, retries, signatures, circuit breakers,
  rate-limit scripts, agent loops, ledger postings, RLS policies, ACL filters, SQL validators)
  unless I paste my own version and ask for a review.
- Use the smallest stack that shows the concept. No extra frameworks.
- Plan first for anything bigger than one file; wait for my OK.
- Prove claims: show the command and its output ("tests pass" is not evidence).
- Conventional Commits. Never commit secrets; use .env.example.
