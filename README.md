# Kaylee

**Stop prompting and hoping. Write what you want, and it gets checked.**

An open-source declarative language for building real backend software with AI.

AI writes the code. Kaylee's non-AI checker writes and runs the tests against a real throwaway database, so the AI never grades its own homework. `kaylee check` and `kaylee readback` make zero AI calls ($0).

## How it works

1. **Write or draft a `.kle` script.** It says what the backend must do: its stack, its login, its routes and its fields. `kaylee draft` can turn a plain-English request into a script and asks a question for every gap.
2. **Check it.** `kaylee check` checks the script with no AI involved. A missing piece won't run, and the error names what's missing.
3. **Read it back.** `kaylee readback` prints a short plain-English Spec Card, so a person can confirm the script says what they meant before any code is written.
4. **Build and test it.** `kaylee build` has an AI model write the code, starts the app, and runs checks generated from the script by non-AI code against a throwaway database that Kaylee starts and removes itself.

Already have a backend? `kaylee verify` runs a script's checks against it. No AI call.

## Status

Early alpha (v0.1.0). Backend only: API apps, webhooks and syncs. Bring your own front end.

Live-checked stacks: Python + Flask (Postgres and SQLite), C# + ASP.NET Core, Node + Express, Go + net/http, Rust + Axum, and Java + Spring Boot (all on Postgres).

## Links

- Website: [kayleelang.dev](https://kayleelang.dev)
- Language: [kayleelang/kayleelang](https://github.com/kayleelang/kayleelang)
- X: [@kaylee_lang_dev](https://x.com/kaylee_lang_dev)
- License: Apache 2.0
