# Database Buddy

A Pipedream workflow by Mentalize that builds an IT knowledge base. On a schedule it scans a OneDrive folder,
classifies each new or changed document with OpenAI and files it in one of ten Notion databases, one per IT
category. It is a prototype: the step logic is unit tested with fakes, but the workflow has not been run end to
end since the latest step changes. `README.md` has the record shape, the step wiring and the Notion properties.

## Parts

- `steps/`: the seven Pipedream code steps (ES modules, `defineComponent`), numbered in run order.
- `test/steps.test.mjs`: unit tests. `test/load-step.mjs` loads a step with its imports stubbed.
- `.github/workflows/ci.yml`: syntax check of every step as `.mjs`, then the unit tests.
- `docs/images/`: README diagrams. The README says which parts of them are out of date.

## Commands

- Tests: `node --test test/*.test.mjs` (Node 22 in CI; no install step, no package file)
- Syntax check, as CI runs it: copy a step to a `.mjs` file and run `node --check` on it.

## Rules for every change

1. **The ten categories agree.** The step 1 prompt lists exactly the names step 4 routes
   (`getDatabaseMapping`). Routing order stays: canonical name in any case, then exact alias, then whole-word
   alias in a longer label, longest first.
2. **No duplicate pages.** Step 4 looks up a page by `Source ID` (the OneDrive item id) and updates it instead of
   creating a second one.
3. **The record shape is a contract.** Fields in the README's record shape table, and `id` and `pageId` in
   particular, survive every step. Step 6 never lets the model overwrite `id` or `pageId`.
4. **Unchanged files are skipped, failed ones are retried.** Step 1 stores id and eTag only for files it
   classified, and skips a file only when the stored eTag matches.
5. **Partial failure keeps going; total failure fails the run.** Steps collect per-item errors. Steps 1, 4, 6
   and 7 throw when nothing they were given succeeded, so Pipedream's alerts fire.
6. **Step 7 never sends `parent`** and skips records that step 6 could not enhance. Archiving only happens when
   `archiveExisting` is on.
7. **OpenAI calls use JSON mode** and pass the step's `$`. Classification uses `gpt-4o`; enhancement defaults to
   `gpt-4o-mini`.
8. **No secrets in code.** OneDrive, OpenAI and Notion go through Pipedream app connections. No key, token,
   folder id or database id is committed, and `.env` files stay ignored.
9. **Notion property names are exact.** `Name`, `Source`, `Source ID`, `Source URL`, `Category`,
   `Content Type`, `Tags`, `Created Date`, `Last Modified`, `Content Summary`. Renaming one is a breaking change.

## Working rules

- One topic per branch and pull request.
- A change in step behaviour comes with a test in `test/steps.test.mjs` that fails without it. Tests use fakes
  only; no test calls OneDrive, OpenAI or Notion.
- When a step's behaviour, props or record fields change, update `README.md` in the same PR.

## Reviewing a pull request

- Check the change against the nine rules first, then look for bugs.
- Say which rule a finding breaks and name the file and line.
- Flag a behaviour change without a test, and a test loosened to make it pass.
- Skip style and naming, and problems that were there before the pull request. The README's "Known
  limitations" are known; they are not findings.
