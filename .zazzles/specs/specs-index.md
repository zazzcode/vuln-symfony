# Refactor specification index

Use one row per proposed refactor. Link the ID to its specification and
summarize the behavior or responsibility that needs to change. Read the
[authoring guide](README.md) before adding the first entry.

| ID and specification | Purpose | Finding references | Status | Independent review and reviewed revision | Draft implementation and verification | Owner approval and merge |
|---|---|---|---|---|---|---|
| [RF-001](RF-001-php.md) | Move Ubuntu and PHP together | PHP lifecycle, see design | Proposed | Independent design review passed, SHA-256 `7952e66022d1f349d5a2049e91d7146c90228f7fe9faf733299257742df944ce` | [Runtime draft and verification](https://github.com/zazzcode/vuln-symfony/pulls?q=head%3Aremediation%2Fphp83-runtime-s4) | Pending |

Use **Proposed**, **Accepted**, **In progress**, **Verified**, **Deferred**
or **Superseded**. For deferred work, record the owner and retry condition
in the specification. Link a replacement when a design is superseded.
Pin the independently reviewed revision and link each authorized draft to it.
A PR stays in draft through independent agent review, fixes and re-review.
Link the passing review of the final head. Only the owner, once satisfied,
can mark the PR ready.

A draft remains a proposal until approved and merged. Record owner approval,
signed decisions and merge separately. For mutually exclusive drafts from the
same parent, link each draft with its verification evidence and pros and cons.
