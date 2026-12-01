# Matt's ready ticket

Give the workflow one existing ticket as plain text, a Markdown file, or a tracker reference. It reads the ticket and chooses the engineering work that is still needed. The engineer receives a reviewed version, evidence from actual checks and a short list of things to try.

```text
Existing ticket → read title, expectations and comparison base
                  ├─ unclear → ask the engineer one specific question
                  ├─ work needed → engineer invokes /implement → tests → commit → code-review → fixes
                  └─ candidate exists → review the current version or reuse its review
                                                                 ↓
                                                version, evidence and next human check
```

The route follows Matt Pocock's engineering skills. The engineer invokes `/implement` in the working session. The skill uses `tdd` at agreed seams where possible. It calls `code-review` after committing and records fixes on top. The workflow keeps human product verification and publication with the owning engineer. [Implement](https://github.com/mattpocock/skills/blob/fe3b143d813e0d9f0b22531e4e4c5f239745d643/skills/engineering/implement/SKILL.md) · [Invocation rules](https://github.com/mattpocock/skills/blob/fe3b143d813e0d9f0b22531e4e4c5f239745d643/.agents/invocation.md) · [Matt's development process](https://www.aihero.dev/my-7-phases-of-ai-development)

## Install in a Git project

1. Install Pri-Fly and use a supported agent host. This version was checked with Pri-Fly `0.13.102`. Install the author's `implement`, `tdd` and `code-review` skills for that host. For external tickets run the author's `/setup-matt-pocock-skills` once and select your tracker. A Markdown ticket can be passed directly. [Skills and installation](https://github.com/mattpocock/skills) · [Pri-Fly](https://github.com/StenHigh/prifly)
2. Use a Git checkout containing the `matt-ready-ticket` directory as the source. For the standalone distribution, clone its single-package bundle first.

```sh
git clone /absolute/path/to/matt-ready-ticket.bundle /tmp/matt-workflow-source
```

3. From the target repository, initialise Pri-Fly once. Choose a new state directory outside the repository. For an existing Pri-Fly project, use its configured state and host.

```sh
prifly project init --repository "$PWD" --state-root ../my-project-prifly-state --host codex-cli
prifly project workflows add /tmp/matt-workflow-source --path matt-ready-ticket --repository "$PWD"
```

4. Commit the shared workflow installation in your target project so a fresh worktree sees it. The machine-specific Pri-Fly configuration stays local.

## Run one ticket

From the target repository use Bash to preview and start the installed workflow. Replace the example with your Markdown file. A text file containing only a ticket URL or a project-qualified ID also works. Include a candidate branch or commit and comparison base when an implementation already exists.

```bash
ticket=.prifly/workflows/matt-ready-ticket/examples/ticket.md
options=(--repository "$PWD" --launch matt-ready-ticket --host codex-cli --workspace worktree --input "ticket=$ticket")
preview=$(prifly --json project questionnaire "${options[@]}" --prepare)
printf '%s\n' "$preview"
digest=$(printf '%s' "$preview" | python3 -c 'import json,sys; print(json.load(sys.stdin)["review_digest"])')
prifly --json project start "${options[@]}" --expected-launch-digest "$digest"
```

Use the project's Pri-Fly runner in the selected host to service the returned Run ID. When work is needed, type `/implement <ticket>` in that working session. An unattended host can return the command and checkout to the engineer. After an external implementation, start from the resulting branch or name its commit in the ticket. Use `--workspace checkout` when the candidate is in the current working copy.

`succeeded` delivers a reviewed candidate. `partial` delivers a question, an outstanding finding or the next human action. The exported `report` contains the source, summary, evidence and next steps. A review of the same verified head can be reused. A changed head needs current evidence. [Example ticket](examples/ticket.md) · [Host and result commands](https://github.com/StenHigh/prifly/blob/v0.13.102/examples/operations/hosting.md)
