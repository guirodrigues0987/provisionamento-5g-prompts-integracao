# provisionamento-5g-prompts-integracao

Coursework: using an LLM to create integration test cases for IoT device provisioning on a private 5G network, comparing a simple and a refined prompt. Documentation only, no code.

## Where things are
- `cenario/contrato-api.md`: API contract, the source of truth.
- `prompts/`: four prompts (two types, simple and refined).
- `casos-gerados/`: LLM outputs, each with a review at the end.

## Rules for this repo
- Generated outputs are evidence: do not edit them, only their review section.
- If a prompt is run again, use a separate session without the previous outputs, then update the counts in `README.md`.
- Check every number in `README.md` against the files. There are no automated checks.

## Working rules
- Existing content is in Portuguese: keep the language of the file you edit. New files, commits and PRs are in English. Talk to the owner in informal Brazilian Portuguese.
- Do only what was asked. Suggest extras instead of adding them.
- Run the checks above before saying something is done, and report what you did not test.
- Work on a short branch and ask for approval before committing or pushing.
- Never commit secrets or personal data.
- At the end of a session, update `docs/STATUS.md`: what changed, what failed and the next step. Keep it short and remove what is no longer true.

@docs/STATUS.md
