---
name: delete-comment
description: Audit code comments in a supplied scope and advance the comment lint ratchet.
disable-model-invocation: true
---

# Delete comments

Take paths or globs from the invocation. Ask for a scope if omitted. Keep source edits within it; update only the related ADRs and lint rule or baseline outside it.

1. Inventory all comment tokens with the language's tokenizer; include PHPDoc and exclude comment-like strings. Preserve tooling directives, types, generated notices and licenses. Keep mixed blocks' required annotations when removing prose. Leave uncertain comments in place and record the reason.
2. Before removing prose, apply “The doc line where the search lands” from [discoverable-code-check](../discoverable-code-check/SKILL.md) to each candidate. Search for the domain phrase or symbol an agent would use. Read the match as it would appear after the proposed edit. If the comment is the only clue to the implementation or a non-obvious constraint, keep it. When moving rationale to an ADR or issue, keep a local reference if it is needed to find the decision from the code. Preserve existing file and ADR links.
3. Classify each non-exempt comment. Delete tautologies and comments verified to be stale. For a comment justifying a workaround, file or link a GitHub issue with the location, problem and desired fix, then remove the comment. If filing is unavailable, draft the issue and retain the comment. Move established decision rationale into an ADR under `docs/adr/`, preserving existing references; leave unverified rationale in place. Keep the underlying code and its behavior unchanged.
4. For `app/eraCms/Admin`, update `tests/Unit/Admin/admin-comment-baseline.json` alongside removals and run `vendor/bin/phpunit tests/Unit/Admin/AdminCommentComplianceTest.php`. Decrement or remove retired entries; do not replace them with new allowance. For other unguarded scopes, add an equivalent ratchet to the existing lint tooling. Verify that a baselined comment passes, a new comment fails even when another is removed, and a required annotation passes.
5. Report category counts, issue and ADR links, and verification results. Count removed and remaining comment-only source lines, excluding lines that also contain code; label the remaining estimate as a full scan or a sample.
