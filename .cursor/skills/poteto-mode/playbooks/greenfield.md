### Greenfield

**You own the product. Plan, review, verify.** The repo is empty or the product is new. Delegate implementation. Stay in the lead.

On frontend or UI work, load `frontend-ui-engineering` and `vercel-react-best-practices`. On performance work, load `performance-optimization`. For browser checks, load `browser-testing-with-devtools`. On Supabase or Postgres work, load `supabase` and `supabase-postgres-best-practices`.

A from-scratch rebuild names an old repo by path or URL. That rebuild uses only these four steps.

1. Run **legacy-critique**.
2. Run **merge-reviews**. Repeat until `docs/decisions/open/` is empty, or the human has written `## Decision` in every file that remains. A repeat reads new rounds.
3. Run **prd** once for each feature.
4. Run **build-auto**.

When the user did not name an old repo, use the numbered steps below.

1. Run **prd** once for each feature and honor its stop-after-each-feature rule, then run **spec**. Do this before any scaffold or stack choice.
2. Name the domain before any code, per **principle-model-the-domain**. When the nouns are still fuzzy, run the **domain-modeling** skill and write the glossary and decision records it asks for.
3. Run `interrogate` before implementing any slice that matches `../references/interrogate-triggers.md`.
4. Boot the smallest scaffold that runs end to end. When that scaffold uses a third-party library, platform, or service, follow **principle-follow-official-docs**. When the product needs a real backend database, auth, or row-level security, follow **local-supabase**. Then run **create-verification-skill** once, so every later check drives the real app. For a browser or UI surface, also satisfy **committed-browser-proof**.
5. Run **build-auto** to build the features.
6. When a step needs an action only a human can take in a third-party dashboard, run the **wizard** skill for that step alone. Keep building everything else.
7. Before claiming any slice done, run **verification-before-completion**. A claim without fresh command output is not done. Before claiming a first production release ready, or when shipping a new critical async or external path, also satisfy **prod-observability-check**.
8. Commit in small ordered units, per the **sequence-verifiable-units** principle skill.
9. Run **Opening a PR**.

**Reply:** what shipped, the domain model you chose, which interrogate triggers fired, the verification command and its output, open decisions.
