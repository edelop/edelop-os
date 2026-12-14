# Repository checks

Before a pull request, run `mise run check:fast` from the repository root. It needs
[mise](https://mise.jdx.dev) and Bash (on Windows, Git Bash) and runs the commands
below with the pinned Python from `mise.toml`; it fails if no test file is found.
Without mise, run the commands directly with Python 3.12 or later and Bash; the
learner's app workflow does not require either.

```sh
python .github/scripts/check-guidance.test.py
python .github/scripts/check-guidance.py
bash .github/scripts/kit-clean.test.sh
bash .github/scripts/kit-clean.sh
```

The workflow runs `mise run check:fast` on Linux and Windows. The Linux check retains
the `kit-clean` name; the additional Windows check is named `kit-clean-windows`.
Test fixtures use disposable copies and do not require commits or an author identity.
Shell scripts use LF line endings on both platforms through `.gitattributes`.

The guidance checker shall reject missing or empty entry points, a Claude adapter
without its link to `AGENTS.md`, invalid onboarding skill metadata, missing
literal references to onboarding procedures, templates, or state files,
two onboarding skills whose bodies differ after the frontmatter, and a production
rules template (`procedury/onboarding/szablony/zasady-produkcyjne.md`) without a
non-empty `## Bezpieczeństwo` section.
If a checked file cannot be read as UTF-8, then the guidance checker shall exit nonzero.
Generated page names, placeholders, and wildcard examples are outside this check.

Shared rules belong in `AGENTS.md`; `CLAUDE.md` contains its reference and tool-specific
guidance. Both onboarding skills route to `procedury/onboarding/README.md`.
The skill descriptions apply to onboarding requests rather than every unfinished setup.

An interactive check shall open a fresh Codex conversation at the branch root and
confirm that the repository onboarding skill is discovered, the current stage can be
identified, and unrelated requests do not start a lesson. This check shall be read-only
and shall preserve `.onboarding/`, `90-System/`, and `00-Zrodla/`.
If the session cannot run, then the PR shall record the reason and link the open
tracking issue instead of claiming that onboarding behavior was verified.
