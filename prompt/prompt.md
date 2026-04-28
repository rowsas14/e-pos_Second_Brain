
**backend implement**
Feature to implement:
[FEATURE NAME]

Module:
[MODULE NAME]

Before implementing this feature, first read:

16-ai-ide/backend-implement.md

Then follow every linked document inside that file from the Obsidian vault.

You must read the required links mentioned in backend-implement.md before writing or changing backend code.

Important:
- If the related module/feature folder does not exist, create it first.
- If feature-spec.md does not exist, create it using 12-templates/feature-spec-template.md.
- If feature-history.md does not exist, create it using 12-templates/feature-history-template.md.
- If this feature affects a real workflow and the user-flow file does not exist, create the correct user-flow file first.
- After creating or reading the required documentation, implement the backend feature.
- Do not implement code before reading backend-implement.md and its required linked documents.
- Do not invent requirements.
- Follow Clean Architecture.
- Do not use CQRS.
- Follow Service Pattern and Repository Pattern.
- Enforce tenant isolation, RBAC, feature access, validation, DTO, mapping, audit, caching, and API rules.

Expected output:
- Read the required 2nd Brain documents first.
- Create missing documentation if needed.
- Then implement only this feature.
- Do not modify unrelated modules or files.



**frontend implement**

Feature to implement:
[FEATURE NAME]

Module:
[MODULE NAME]

Before implementing this frontend feature, first read:

16-ai-ide/ai-ide-frontend-feature-implementation-guide .md

Then read the required linked documents from the Obsidian vault.

Rules:
- If feature-spec.md or feature-history.md is missing, create them first using the templates.
- If this feature needs a user-flow and it is missing, create it first.
- If this feature needs a page, read 16-ai-ide/frontend-page-ui-ux-gate-rule.md before creating or refactoring the page.
- Then implement only this frontend feature.
- Do not invent requirements.
- Do not modify unrelated files.
- Follow React TypeScript, Tailwind CSS, TanStack Query, Zustand, offline, tenant, feature-access, and UI/UX rules.

Expected output:
- Read the required 2nd Brain documents first.
- Create missing documentation if needed.
- Create missing user-flow/page only if required.
- Then implement only this frontend feature.
- Do not modify unrelated modules or files.