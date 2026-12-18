# Project rules for Claude

## What this is

LotSizeAlgorithms is a collection of lot sizing heuristics implemented in Java, in package `lotsize`.
There is no build system in the repository, the source files are the product. `README.md` is the user
documentation.

- `Execution.java`: runs the configured heuristics over a range of setup and holding costs.
- `HeuristikEnum.java`: the enum of heuristics, each mapped to its implementation class and
  instantiated by reflection.
- `AbstractVerfahren.java`: the shared skeleton of the algorithms, the concrete methods are overridden
  per heuristic.
- `impl/`: one class per heuristic (Groff, Silver-Meal, Wagner-Within, Stückkosten,
  Stückperiodenausgleich, dynamische Planungsrechnung).
- `Input.java`, `Output.java`, `IOutput.java`, `Solution.java`, `Lot.java`: the data model.

## Building and running

Compile with a JDK. The code references JavaFX (`javafx.concurrent.Task`), so a JDK or module path
with JavaFX is required.

## Known quirks

- **The JavaDoc and several identifiers are German** (`Verfahren`, `Rüstkosten`, `Lagerkosten`). That
  is the existing style of this project, leave it. New code comments follow the English rule below,
  but do not rename the existing German types or translate the existing comments.
- **Heuristics are created by reflection** in `HeuristikEnum.getVerfahren`, the constructor signature
  `(HeuristikEnum, Input)` is load bearing, keep it when you add a heuristic.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.2.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.2`, `1.0.1`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
