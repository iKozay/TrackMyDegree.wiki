# Integration Test Suite
The integration test suite uses Jest, Supertest, and Testcontainers for validation. The setup runs with a single command and provides diagnostics for data integrity across the different database models.
## Running the Test Suite
The test suite is included in the CI/CD pipeline and can be run locally with the following steps.
### Prerequisites
1. Install the backend dependencies by running:
```bash
cd Back-End/src
npm i
```
The following (but not limited to) will be installed
  - Testcontainer
  - Jest
  - Supertest
  - Mongoose
2. Docker must be available and running.

### Start Test Suite
```bash
cd Back-End/src
npm run test:integration
```

## High-Level Architecture of Test Suite
  - Test runtime orchestrated by Jest with a dedicated integration config.
  - Per-suite lifecycle:
    - Global setup spins up MongoDB Testcontainer and initializes schemas, creates test admin user, and starts Python utils container for the scraper.
    - Global teardown ensures a clean shutdown to avoid orphaned containers. 
  - Mock layer replaces non-core dependencies (Redis, ioredis, Sentry, BullMQ).
  - Utilities split by concern (API client, validation, data generation, containers, test app bootstrap).
  - A single test app wrapper (testApp.js) provides a consistent server instance and authentication context.
  - Collection and reporting of any validation failures across processed collections.


<img width="1131" height="1810" alt="integration_test_diagram" src="https://github.com/user-attachments/assets/bb801bf3-28e1-4a3b-b3bb-4b92410aa894" />


### Directory Structure
```
tests/integration/
├── setup/
│   ├── globalSetup.js          # Starts Testcontainers, initializes models
│   ├── globalTeardown.js       # Cleans up containers/resources
│   └── mockSetup.js            # Stubs external services (Redis/Sentry/etc.)
├── utils/
│   ├── validation/
│   │   ├── degreeValidator.js      # Domain-specific validation logic
│   │   ├── validationHelpers.js    # Shared helpers for source/target field validation
│   │   └── errorReporter.js        # Categorized error aggregation & formatting
│   ├── database/
│   │   ├── testContainer.js        # MongoDB 7 Testcontainer startup/config
│   │   └── testAccounts.js         # Test admin user seeding (bcrypt auth)
│   ├── api/
│   │   └── apiClient.js            # Cookie-based authenticated HTTP client
│   ├── data/
│   │   ├── courseDataHelper.js     # Helpers to load and navigate course catalogue
│   │   ├── scraperData.js          # Scraper execution and temp file management
│   │   └── seedTestHelpers.js      # Orchestrates validation + progress tracking
│   └── app/
│       └── testApp.js              # Wraps express/server init for tests
│   └── python/
│       └── testContainer.js        # Python Utils Service Testcontainer startup/config
└── seed-data.integration.test.js   # Integration test for seed data API endpoint
```


### Implemented Tests
---
#### `seed-data.integration.tests` seeds degree content and validates:
  - API Response: /admin/seed-data/degreeName endpoint returns 200 status
  - Degree Fields: Name and total credits match between scraped data and database
  - Course Pool Existence: All course pools referenced by degrees exist in the database
  - Course Pool Fields: Name and credits required match between scraped data and database
  - Course Pool Arrays: Course arrays contain all expected course IDs
  - Course Existence: All courses referenced by pools exist in the database
  - Reference Integrity: Degrees properly reference their course pools
  - Data Completeness: All degrees, pools, and courses from scraped data are successfully seeded
  - Co/Prerequisites: Course rules are properly exported to the database and exist in the courses document
---
