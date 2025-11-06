# Name Conventions

Keep names clear, consistent, and intention‑revealing. Prefer descriptive terms over abbreviations unless they are widely recognized (API, URL, HTML, ID).

## Rationale

Consistency makes code more searchable and easier to understand. When naming, ask: “Will someone new to the codebase immediately understand this purpose?”

## Quick Reference

| Thing | Style | Example |
|-------|-------|---------|
| Directories | kebab-case | `degree-plans/`, `components/` |
| React/TS Components | PascalCase filename | `DegreeTimeline.tsx` |
| JS/TS variables & functions | camelCase | `calculateCredits()` |
| Hooks | `use` + Pascal/camel | `useDegreeAudit()` |
| Classes / Types / Interfaces | PascalCase | `DegreeAuditEngine`, `CourseRequirement` |
| Constants / Env vars | SCREAMING_SNAKE_CASE | `MAX_CREDITS_PER_TERM`, `API_BASE_URL` |
| Enums (choose one style and stick to it) | Enum name PascalCase; members PascalCase OR ALL_CAPS | `DegreeStatus.Planned` |
| Python modules | lowercase (underscores sparingly) | `degree_audit.py` |
| Python functions & vars | snake_case | `calculate_remaining_credits()` |
| Python classes | PascalCase | `DegreePlanner` |
| Private Python members | leading underscore | `_normalize_course_code()` |
| Shell scripts | kebab-case filenames | `seed-database.sh` |
| Docker build stages | UPPERCASE descriptive | `AS BUILD`, `AS RUNTIME` |
| CSS classes | BEM (recommended) | `.degree-progress__bar--completed` |
| JSON keys (pick one) | camelCase OR snake_case | `remainingCredits` or `remaining_credits` |
| MongoDB collections | plural lowercase (snake_case if multi-word) | `degree_plans` |
| MongoDB field names | match JSON style | `remainingCredits` |
| MongoDB references | chosen style + Id | `degreePlanId` |
| PK fields | singular_id | `course_id` |
| FK fields | referenced_table_id | `degree_plan_id` |
| Test files (TS/JS) | Mirror component + `.test` | `DegreeTimeline.test.tsx` |
| Test files (Python) | `test_*.py` | `test_degree_audit.py` |
| Test function naming | should_verb_expected | `test_should_calculate_remaining_credits` |

## Extended Guidelines

### Directories & Files
- Use kebab-case for folders to avoid case conflicts on different filesystems.
- Co-locate tests with code or in a parallel `__tests__/` directory—mirror naming exactly.

### JavaScript / TypeScript
- Avoid single-letter variables except for conventional loop indices (`i`, `j`).
- Event handlers: `handleX` (`handleSubmit`, `handleCourseAdd`).
- Functions: verb + noun (`calculateCredits`)
- Booleans: `is/has/can/should/needs` (`isValid`)
- Arrays: plural (`courses`); maps: `XById` / `idToX`
- Types / interfaces / classes: PascalCase (no `I` prefix)
- Enums / union members: choose ONE style (PascalCase or ALL_CAPS) and stay consistent
- Constants: SCREAMING_SNAKE_CASE (`MAX_CREDITS_PER_TERM`)
- Errors: PascalCase + `Error` (`InvalidCourseSequenceError`)
- No type noise: `plan` not `planObj`; `courses` not `courseArray`

### React
- One component per file unless trivial.
- Hooks must start with `use` to cooperate with lint rules.

### Enums
Pick and document ONE style for members:
Option A (PascalCase): `DegreeStatus.Planned`
Option B (ALL_CAPS): `DegreeStatus.PLANNED`
Changing later is noisy—decide early.

### Python
- Prefer explicit names over shortened forms (`reqs` → `requirements`).
- Module-level constants in SCREAMING_SNAKE_CASE.
- “Private” helpers start with `_`; don’t enforce access, just intent.

### CSS (BEM Recommended)
Pattern: `.block__element--modifier`
Example: `.degree-progress__bar--completed`
Avoid presentational names (`.green-text`); use semantic (`.warning-text`).

### Shell / Docker
- Scripts should be verbs or verb-noun (`build-image.sh`, `migrate-db.sh`).
- Docker stages named for role: `BUILD`, `RUNTIME`, `TEST`.

### JSON / API
Choose camelCase if primarily consumed by JS/TS clients; snake_case if Python-centric. Do not mix styles in the same API surface.

### MongoDB
Collections:
- Plural, lowercase (snake_case for multi-word): `courses`, `degree_plans`.
- Avoid hyphens.

Fields:
- Use project-wide key style (camelCase or snake_case); do not mix.
- Semantic names: `remainingCredits`, not `remCreds`.

Primary Key:
- Use default `_id`. Add extra UUID only if required.

References:
- Store ObjectId in field: `degreePlanId` / `degree_plan_id`.
- Embed arrays with plural names: `semesters`, `requirements`.

Indexes (optional naming):
- `idx_<collection>_<field>` or allow Mongo defaults.

Avoid:
- Mixing camelCase & snake_case in same collection.
- Dots or `$` in field names.
- SQL terms (table, foreign key) in code/comments.


### Tests
Name describes expectation, not implementation:
Bad: `test_calc1`
Good: `test_should_reject_overloaded_credit_plan`

### Constants & Feature Flags
- Constants: `MAX_CREDITS_PER_TERM`
- Feature flags: boolean sounding (`enableNewAuditEngine`, `showLegacyPlanner`).

### Avoid
- Ambiguous abbreviations: `cr`, `dt`, `pln`
- Generic names: `helper`, `manager`, `data`
- Overloaded terms: `plan` (clarify with `degreePlan`, `semesterPlan`)

## Change Process

1. Open an issue titled: `Naming Convention Change: <topic>`
2. Provide: current pattern, proposed change, examples, justification.
3. Gain consensus (review + approval) before applying broadly.

## Examples

Good:
```ts
const remainingCredits = calculateRemainingCredits(plan, completedCourses);
```

Bad:
```ts
let rc = calc(plan, done);
```

Good (Python):
```python
def calculate_remaining_credits(plan, completed_courses): ...
```

Bad (Python):
```python
def calcRem(plan, cc): ...
```

## FAQ

Q: What if I can’t follow a rule (external constraint)?  
A: Document the exception inline with a short comment and optionally reference the issue approving it.

Q: Should I rename legacy inconsistent code?  
A: Only when already touching that file for other changes; avoid large renames without coordination.

---

If something you need isn’t covered, propose adding it through the proper channels.

## References
- Python PEP 8 Naming: [PEP 8](https://peps.python.org/pep-0008/#naming-conventions)
- React Hooks Prefix Rule: [React – Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- BEM CSS: [BEM Methodology](https://en.bem.info/methodology/quick-start/)
- TypeScript Handbook: [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- Jest Testing Conventions: [Jest Docs](https://jestjs.io/docs/getting-started)
- Pytest Good Practices: [pytest Good Practices](https://docs.pytest.org/en/latest/explanation/goodpractices.html)
- Docker Multi-stage Builds: [Docker Docs – Multi-stage](https://docs.docker.com/build/building/multi-stage/)
- JSON Style Reference: [Google JSON Style Guide](https://google.github.io/styleguide/jsoncstyleguide.xml)
- MongoDb: [MongoDB Naming Conventions](https://thecodebuzz.com/mongo-db-naming-conventions-standards-guidelines/)
- Feature Flags Rationale: [Feature Toggles – Martin Fowler](https://martinfowler.com/articles/feature-toggles.html)