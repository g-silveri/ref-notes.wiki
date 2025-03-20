## Examples of common `commit` use cases

-   Add: Introducing new features, components, or dependencies.

    > Example: "Add new card component"

-   Fix: Addressing bugs, issues, or errors in the codebase.

    > Example: "Fix dropdown menu alignment issue"

-   Hotfix: For urgent corrections that need immediate deployment.

    > Example: "Hotfix critical security vulnerability in login"

-   Update: Modifying existing features, dependencies, or documentation.

    > Example: "Update jQuery to version 3.5.1"

-   Improve: Enhancing performance, accessibility, or code quality.

    > Example: "Improve form validation feedback"

-   Refactor: Restructuring code without changing its external behavior to improve readability or maintainability.

    > Example: "Refactor grid system for better responsiveness"

-   Remove: Deleting code, features, or dependencies that are no longer needed.

    > Example: "Remove deprecated glyphicons"

-   Revert: Undoing previous commits or changes.

    > Example: "Revert 'Add experimental feature X'"

-   Merge: Combining branches or integrating changes from different sources.

    > Example: "Merge branch 'feature/navbar-redesign'"

==================================================

General commit structure:

Commit title

* Commit general topic (use the bare infinitive e.g., fix)

Subtopic title: (use the bare infinitive e.g., fix) [*OPTIONAL*]
- Commits detailed subtopic (use the present tense e.g., removes)
- Commits another detailed subtopic (use the present tense e.g., reuses)

* Commit another general topic (use the bare infinitive e.g., add)

Commit general topic comment (use the bare infinitive e.g., apply)

Co-authored-by Name Surname <name.surname@email.com>
Co-authored-by Name Surname <name.surname@email.com>

==================================================

Repo releases:

Release v1.x.x-alpha (no alpha version, doesn't anticipate multiple releases before moving to the next stage)
Release v1.x.x-beta.1 (includes beta version, anticipates multiple releases before moving to the next stage)


Dependency releases:

Bump x from x.x.x to x.x.x.
Bump version to x.x.x.



##SemVer

The range is set in `package.json` under `dependencies` or `devDependencies`. It follows **semantic versioning** (`semver`) rules:

- `^1.2.3` → Allows updates within the same **major version** (e.g., `1.2.4`, `1.3.0`, but not `2.0.0`).
- `~1.2.3` → Allows updates within the same **minor version** (e.g., `1.2.4`, but not `1.3.0`).
- `1.2.3` → **Exact version**, no updates unless manually changed.
- `*` → Allows **any version**.
- `>=1.2.3` → Allows updates to **any newer version**.

You can check and modify it in `package.json`.	