# Matt's ready ticket for Pri-Fly

Install one workflow to take a ready ticket through implementation or review. Give it the text of an existing ticket, a Markdown file or a tracker reference. The engineer gets a checked version, review evidence and product-verification scenarios.

```text
Ticket → read the title and expectations
         ├─ unclear → return the question to the engineer
         ├─ new work → engineer invokes /implement → tests → commit → code-review
         └─ existing candidate → review the current version
```

Install Pri-Fly and Matt Pocock's engineering skills in your agent host. Initialise Pri-Fly once in a Git project. Choose a state directory outside the checkout. [Pri-Fly](https://github.com/StenHigh/prifly) · [Matt Pocock's skills](https://github.com/mattpocock/skills)

```sh
prifly project init --repository "$PWD" --state-root ../my-project-prifly-state --host codex-cli
prifly project workflows add https://github.com/StenHigh/prifly-mattpocock-workflows.git \
  --ref v0.2.0 --path matt-ready-ticket --repository "$PWD"
```

Commit the shared installation before starting in a new worktree. Pass one `ticket` input. Use the returned Run ID in the project's Pri-Fly runner. When new work is required, the engineer invokes `/implement` in that working session. [Preview, start and results](matt-ready-ticket/README.md) · [Example ticket](matt-ready-ticket/examples/ticket.md) · [Workflow catalog](catalog.yaml)
