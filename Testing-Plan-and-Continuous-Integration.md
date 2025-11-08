# Testing Plan and Continuous Integration

## Testing Plan

### System Testing
To ensure the overall reliability of the system, testing is performed across different components:

- **Backend:**
  Thorough unit tests cover core business logic, API endpoints, and database interactions.

- **Frontend:**
  Unit tests validate component behavior, state management, and UI interactions to ensure a consistent user experience.

- **Python Scraper:**
  Scraper module includes unit tests to verify data extraction accuracy.

All tests are continuously updated as new features are developed to maintain high coverage and prevent regressions.

---

## Continuous Integration (CI) Strategy

### GitHub Actions
The project uses **GitHub Actions** as the CI platform.
Each push or pull request triggers automated workflows that:

- Run all **unit tests** for the backend, frontend, and Python scrapers.
- Perform **linting and formatting checks** to ensure the code adheres to the project's style and quality standards.  
- Generate and upload **SonarCloud reports** for:
  - Code smells
  - Test coverage
  - Maintainability metrics

---

## Pull Request Workflow

Each **pull request (PR)** corresponds to a specific **GitHub Task (Issue)**.

### PR Requirements
- Every PR must be reviewed by **at least one other team member** before merging.  
- The reviewer ensures that:
  - The PR correctly addresses the requirements described in the linked issue.
  - Proper **naming conventions** are followed.
  - The code runs successfully **locally** and behaves as expected.
  - Any unclear sections receive comments or change requests.

### Approval and Merging
- Once all review comments are resolved and the reviewer approves the PR, it can be merged into the main branch.
- Upon merge, the CI pipeline automatically builds and publishes **Docker images** for both the **frontend** and **backend**, preparing them for deployment to the appropriate environment.

---

## Summary
This testing and CI process ensures that:
- Bugs and regressions are caught early.
- Code quality remains consistent across the codebase.
- Deployments are stable and traceable through automated build pipelines.