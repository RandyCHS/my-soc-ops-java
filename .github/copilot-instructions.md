# Soc Ops Workspace Instructions

## Mandatory Development Checklist (Required)
- [ ] Lint: run the configured lint command in socops. If no lint tool is configured, explicitly report "No lint task configured" in your final update.
- [ ] Build: cd socops && ./mvnw clean package
- [x] Test: cd socops && ./mvnw test

## Project Scope
- Java Spring Boot app for social bingo; main module is socops.
- Keep edits small, targeted, and consistent with existing structure.

## Core Rules
- Java 21 + Spring Boot 3.x; use Maven Wrapper.
- Do not introduce new Maven dependencies without explicit user approval. If a dependency is needed, propose it with justification before adding it to pom.xml.
- Keep controller methods to request mapping, input validation, and response building only; all business logic must live in @Service classes.
- Preserve existing naming under com.socops.*.
- Add a single-line comment only when a non-trivial algorithm, workaround, or business rule is implemented inline and cannot be clarified by renaming.

## Frontend And Styling
- Reuse utilities in socops/src/main/resources/static/css/app.css.
- Follow .github/instructions/css-utilities.instructions.md and .github/instructions/frontend-design.instructions.md.
- If a referenced .github/instructions/*.md file is not accessible, ask the user to provide its contents before proceeding with design or styling changes.

## Validation And Delivery
- If mvnw test fails after your changes, diagnose and fix the failures before presenting the solution as complete. Do not leave failing tests and ask the user to resolve them.
- Keep local and CI Java versions aligned; avoid workflow/deployment changes unless requested.
- Update README/workshop docs when commands or user-facing behavior change.