Build the lab kit for this POC: $ARGUMENTS
(The line gives: ID · what to build · how to break it · done when · size · folder.)

1. Plan first: list the files you will create, then wait for my OK.
2. Folder: the one given, at the top level of this repo. One concept only. Smallest stack:
   TypeScript/Node by default; Python (uv, ruff, pytest) if the line says Python; Go if it says Go.
3. Core or Portfolio size:
   - docker-compose.yml only if a service is needed; a seed script if data is needed.
   - Makefile with targets up, test, break, measure, down. `make break` performs the "break it" action.
     `make measure` prints a markdown table of the "done when" numbers.
   - Leave the core logic as a typed stub with a TODO, plus failing tests that define correct
     behaviour INCLUDING the failure case. Do NOT implement the stub.
4. Micro size: implement everything (under ~150 lines of logic), include break and measure,
   and add 5 comments marked EXPLAIN on the lines I must be able to explain without help.
5. README.md with the exact commands and an empty 5-line section:
   Question · How I broke it · Fix · Number · Lesson.
6. Add one line for this POC to the repo README index.
7. Run `make test` and show me the output (it should FAIL for Core/Portfolio, PASS for Micro).
Do not commit.
