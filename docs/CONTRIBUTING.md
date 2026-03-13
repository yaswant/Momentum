# 🤝 Contributing to Momentum&reg; codebase

Thank you for your interest in contributing! We welcome all contributions to
improve Momentum&reg; codebase. 🚀

## 🛠️ How to Contribute

Please refer to
[Simulation Systems Working Practices documentation](https://metoffice.github.io/simulation-systems/)

1. **🍴 Fork the repository**
2. **💻 Clone your fork**  
   `git clone https://github.com/<your-username>/<repo-name>.git`
3. **🌿 Create a branch**  
   `git checkout -b feature/<your-feature-name>`
4. **✏️ Make your changes**
5. **✅ Commit your changes**  
   `git commit -m "Describe your changes"`
6. **📤 Push to your fork**  
   `git push origin feature/<your-feature-name>`
7. **🔁 Open a Pull Request**  
   Submit your PR to the `main` branch.

## 🎨 Code Style

- Follow existing code conventions.
- Write clear, concise commit messages.
- Add tests for new features or bug fixes.

## 🐛 Reporting Issues

- Use GitHub Issues via `https://github.com/MetOffice/<repo-name>/issues`.
- Include steps to reproduce, expected behavior, and screenshots if possible. 📸

## 📜 Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## 🤝 Pull Request Participation Guidelines

To maintain a focused and efficient development workflow, all contributors and
reviewers are expected to follow these boundaries regarding PR etiquette and
branch management.

### 1. 💬 Commenting Protocol (Non-Reviewers & Non-Codeowners)

If you are not an **assigned reviewer** or the **designated Codeowner** for the
modified files, your role is primarily that of an observer.

- **Avoid "Drive-by" Nitpicks:** Refrain from commenting on minor style choices
  (indentation, naming) or non-critical preferences. This prevents notification
  fatigue for the Author.
- **The "Tag-In" Rule:** If you identify a critical bug or security flaw, do not
  comment directly on the line. Instead, **tag the assigned reviewer** in a
  general comment to bring it to their attention. 🚨
- **Curiosity over Criticism:** If you are asking for your own learning, phrase
  it as a question (e.g., _"Help me understand why X was chosen here?"_) rather
  than a directive.
- **Supportive Feedback:** Positive "moral support" comments (e.g., _"Great
  refactor!"_) are always welcome as long as they do not disrupt active
  technical discussions. 🙌

### 2. ⚖️ Conflict Resolution & Branch Management

Handling code conflicts and branch synchronisation is the **sole responsibility
of the PR Author.** See [Emergency Overrides](#4-emergency-overrides).

- **Do Not "Merge Main" for Others:** Never click the "Update branch" or "Merge
  main" button on a PR that is not your own. This can disrupt the Author's local
  history or force an unwanted rebase/merge strategy on them.
- **Hands Off Conflicts:** Resolving conflicts requires an intimate
  understanding of the new logic. Intervening without being the Author risks
  introducing bugs or accidentally reverting intended changes.
- **Exceptions:** Only assist with conflicts if the Author explicitly requests
  help in the PR comments.

### 3. ✅ Approval & Merging

- **The Final Word:** Only assigned Reviewers or Codeowners provide the official
  "Approve" status required for merging.
- **Admin-Led Merging:** To ensure a final layer of quality control and
  security, the **Author is prohibited from merging their own PR.** 🔒
- **Reviewer Responsibility:** Once all CI checks pass and approvals are met, an
  **assigned Reviewer with Admin privileges** must perform the final merge into
  the `main` branch.

### 4. 🚑 Emergency Overrides

In rare cases where an Author is unavailable (Out of Office, sudden illness, or
PTO) and their PR is blocking a release or fixing a critical production bug, an
**Emergency Override** may be performed by a **Codeowner** or **Lead
Developer**.

- **The "Blocker" Criteria:** Overrides should only happen if the PR is critical
  for the current release or a production fix. Non-essential features should
  wait for the Author's return.
- **Audit Trail:** Before taking over, the Reviewer must leave a comment on the
  PR stating the reason for the override.
- **Pairing for Safety:** If resolving conflicts on behalf of an unavailable
  Author, a second developer should review the conflict resolution specifically
  to ensure no intended logic was lost.
- **Post-Merge Handoff:** Tag the Author in a final comment so they are aware of
  the changes made in their absence when they return.

> [!WARNING]
> Failure to follow these guidelines may lead to comments being hidden or PR
> interactions being restricted to ensure project velocity.

Thank you for helping make Momentum&reg; better! 🌟
