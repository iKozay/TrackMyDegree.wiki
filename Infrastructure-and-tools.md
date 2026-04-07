# Infrastructure and Tools

This page documents all major libraries, frameworks, services, and developer tooling used in TrackMyDegree.  
Update this whenever dependencies or infrastructure change.

---

## Front-End

| Technology                                | Purpose |
|-------------------------------------------|---------|
| React                                     | Core UI framework |
| React Router (`react-router-dom`)         | Client-side navigation |
| Axios                                     | HTTP requests to backend API |
| TailwindCSS                               | Utility-first styling |
| Bootstrap / React-Bootstrap               | Component styling & layout |
| @dnd-kit/core / @dnd-kit/sortable         | Drag-and-drop course & term sequencing |
| Framer Motion                             | Animations and transitions |
| Recharts                                  | Data visualization (progress, credits, trends) |
| react-toastify                            | User notifications |
| html2canvas + jsPDF                       | Export planner views to PDF |
| typewriter-effect                         | Landing page UI flair |
| react-icons / react-feather               | Iconography |
| moment                                    | Date formatting (legacy; evaluate modern alternative) |
| web-vitals                                | Capture performance metrics for UX quality |

## Back-End

| Technology                                | Purpose |
|-------------------------------------------|---------|
| Node.js / Express                         | REST API framework |
| TypeScript                                | Static typing & improved developer ergonomics |
| Mongoose + MongoDB                        | Primary application data store (post MSSQL deprecation) |
| Redis                                     | Rate limiting state and future caching layer |
| jsonwebtoken (JWT)                        | Stateless authentication tokens |
| bcryptjs                                  | Secure password hashing |
| cookie-parser                             | Parses cookies for auth/session handling |
| express-rate-limit + rate-limit-redis     | Request throttling & abuse mitigation |
| multer                                    | Transcript PDF uploads |
| pdf-parse / pdf2json                      | Extract structured course & grade data from PDFs |
| nodemailer                                | Transactional email (Ethereal planned for dev/testing) |
| dotenv                                    | Environment variable management |
| axios                                     | Server-side outbound HTTP (if/when needed) |
| @sentry/node + @sentry/profiling-node     | Error & performance monitoring |

## Python Scraping

| Technology            | Purpose |
|-----------------------|---------|
| requests              | HTTP retrieval of official curriculum pages |
| beautifulsoup4 / bs4  | HTML parsing |
| lxml                  | Fast parsing backend |
| pytest                | Scraper test suite |

## Observability & Analytics

| Technology            | Purpose |
|-----------------------|---------|
| Sentry (frontend/backend) | Error & performance monitoring |
| PostHog               | Product usage & behavior analytics |
| SonarCloud            | Code quality, maintainability, coverage gates |

## Testing

| Technology                  | Purpose |
|-----------------------------|---------|
| Jest / ts-jest              | Unit & integration tests (TypeScript/JavaScript) |
| React Testing Library       | Component & interaction tests |
| Supertest                   | HTTP endpoint integration tests |
| mongodb-memory-server       | Ephemeral MongoDB instances for isolated tests |
| PyTest                      | Python scraper tests |
| faker                       | Synthetic test data generation |
| coverage / coverage-lcov    | Coverage reporting (JS/TS & Python) |
| Testcontainers             | Containerized tests using ephemeral databases |
| k6                          | Performance testing (load generation) |
| InfluxDB                    | Time-series database for storing k6 metrics |
| Grafana                     | Visualization and monitoring dashboards |

## Build & Developer Tooling

| Technology                                    | Purpose |
|-----------------------------------------------|---------|
| TypeScript, ts-node                           | Typed development & direct TS execution |
| ts-patch, tsconfig-paths, typescript-transform-paths | Path aliasing & build adjustments |
| Babel                                         | Transpilation (React + TS presets) |
| ESLint (+ react, hooks, node, sonarjs, prettier) | Linting & static analysis |
| Prettier                                      | Consistent formatting |
| cpx                                           | Copy static assets during build |
| Docker / Docker Compose                       | Local + production environment parity |
| Yarn / npm                                    | Package management |

## Email

| Environment   | Tool / Service | Purpose |
|---------------|----------------|---------|
| Development   | Ethereal | Fake SMTP inbox for safe testing |
| Production    | nodemailer (real SMTP config) | User notifications & workflows |

---

## Updating This Page

1. Add or remove dependencies → Update relevant section & table.  
2. Infrastructure change (e.g., database migration) → Document transitional status and action plan.  
3. New tooling (e.g., Ethereal added) → Add configuration example + environment variable list.  
4. Run periodic (monthly) audit: Remove unused libraries to reduce cognitive load.

---