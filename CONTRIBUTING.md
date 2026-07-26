# Development workflow

## Branch policy

- `main` contains approved release-ready versions.
- `dev` is the integration branch.
- Every feature branch starts from `dev` and uses the `feature/<name>` format.
- A feature is merged into `dev` only after implementation, verification, review, and explicit product approval.
- Direct feature merges into `main` are not allowed.

## Product approval gate

Every feature follows this sequence:

1. Define the user flow and acceptance criteria.
2. Review and approve the proposed scope.
3. Implement only the approved scope.
4. Verify supported platforms and screen sizes.
5. Present the result for product approval.
6. Merge into `dev` after approval.

## Code rules

- All user-facing content is written in English.
- User-facing strings are stored in resources and are not hardcoded in UI code.
- Code comments are not used in Kotlin, Swift, or Gradle files.
- Layouts must adapt to compact and expanded phone sizes without relying on fixed screen dimensions.
- Platform-specific code is isolated in its platform source set or application target.
- Secrets, signing material, machine-specific paths, and IDE user data are never committed.
