# New Architecture
## Overall Architecture
![System Design](https://github.com/user-attachments/assets/8c91856a-9eb7-475e-b827-1f9b4759749e)

## Detailed Architecture Diagram
![architectural-diagram(1)](https://github.com/user-attachments/assets/7bfd78d5-18e5-4081-94d8-bc2e6c726abb)

## Domain Model
<img width="951" height="478" alt="image" src="https://github.com/user-attachments/assets/31b8d2a9-c56b-4689-9f48-16e65b1bcfaa" />

---

## Frontend
## Backend
### Controllers
#### AdminController
#### AuthController
#### BaseMongoController
#### DegreeController
#### FeedbackController
#### TimelineController
#### UserController
#### Redis Client
The Redis client provides shared key–value storage (e.g., rate limiting). It auto‑connects from REDIS_URL (defaulting to the local service) and reports runtime errors to Sentry, giving a single observability point for all Redis-backed features.
### Course Data
Course data and degree requirements are still being gathered through scraping the Concordia website with some differences with the old method. Currently there are 6 python scripts that works together to get the requirements for any engineering degree. The server makes a request to the main python script. That same script returns a Json object will the necessary data. The object follows this format:
```
{
   "degree": degree object,
   "course_pool": [array of course pool objects],
   "courses": [array of course objects]
}
```
The three types of objects have the following format
Degree:
```
{
   "_id": string,
   "name": string,
   "totalCredits": integer,
   "coursePools": [array of course pool ids],
}
```
Course Pool:
```
{
   "_id": string,
   "name": string,
   "creditsRequired": integer,
   "courses": [array of course ids],
}
```
Course:
```
{
   "_id": string,
   "title": string,
   "credits": integer,
   "description": string,
   "offeredIN": [string],
   "prerequisites": string,
   "corequisites": string
}
```

### Middleware
#### Async Handler
Utility wrapper for async route handlers that converts rejected promises into Express errors. Instead of adding try/catch in every route, we wrap handlers so thrown/rejected errors are forwarded to the global error handler.
#### Auth Middleware
Handles authentication for protected routes by validating the access token cookie, checking token/session integrity, and attaching user identity to the request for downstream use. An additional admin gate builds on this by verifying elevated privileges and blocking unauthorized access with clear HTTP status codes. This central layer ensures consistent authentication and role checks.
#### Error Handler
The `errorHandler` middleware is responsible for centralizing error management. It intercepts errors occurring downstream of request processing, enabling consistent error responses. Instead of scattering error-handling logic throughout the codebase, the `errorHandler` middleware acts as a single point of control for logging errors and formatting responses.
#### Rate Limiter
The `rateLimiter` middleware controls the rate of incoming requests per user/IP. Uses Redis when available (memory fallback in tests) to support accurate distributed counting. It tracks request counts within a fixed time window, allowing only a specified maximum number of requests and returning an appropriate rate limit error when the limit is exceeded. 
#### Timeline Validators
Provide early request validation for timeline endpoints: ensure the required timeline data and identifying parameters are present before business logic runs. Keeps route handlers focused on core operations by rejecting malformed or incomplete requests up front with 400 responses.
### Services
#### Mail Service

The MailService provides a dedicated email-sending solution for password resets, built with Nodemailer. In development, it uses Ethereal for safe, no-delivery testing with preview URLs; in production, it leverages Gmail via OAuth2 for secure, real-world email delivery. The OAuth2 integration uses a three-legged flow with automatic token refresh, requiring Google app credentials and tokens (client ID/secret, refresh/access tokens, and expiry). To deploy in production, set the following environment variables: `EMAIL_USER`, `SMTP_CLIENT_ID`, `SMTP_CLIENT_SECRET`, and `SMTP_REFRESH_TOKEN`. No environment variable needed for development, the mail service will use Ethereal automatically.

---

# Old Architecture
<img width="871" height="1131" alt="384757884-33882e54-da5f-4e20-aa02-e4de52b5222c" src="https://github.com/user-attachments/assets/6f97f9d1-4e96-48b2-a7c3-7d017fcf007e" />

## Frontend
### Credits calculation
### Pre/Co-requisite verification
### Update/Save timeline
### Download pdf
### Upload transcript
- UploadTranscript Component ([front-end/src/pages/UploadTranscriptPage.js](https://github.com/iKozay/TrackMyDegree/blob/main/front-end/src/pages/UploadTranscriptPage.js))
  - Handles uploading and processing of student transcript PDF files.
  - Accepts PDF files via drag-and-drop or file selection.
  - Utilizes the `react-pdf` library to read and parse PDF content in the browser.
  - Uses utility functions (`extractTranscriptComponents` and `matchCoursesToTerms` of `transcriptUtils.js`) to extract structured data: academic terms, courses, degree details, and extended credit status from the uploaded PDF.
  - Stores the processed transcript data and related information in local storage.
  - Navigates to the [timeline page](https://github.com/iKozay/TrackMyDegree/blob/main/front-end/src/pages/TimelinePage.js) (`/timeline_change`) with the extracted data for further use.

- Transcript Utilities ([front-end/src/utils/transcriptUtils.js](https://github.com/iKozay/TrackMyDegree/blob/main/front-end/src/utils/transcriptUtils.js))
  - Provides functions to clean and parse raw transcript text.
  - Extracts academic terms, course details (ID and credit amount), and degree information from the transcript using regular expressions from `regexUtils.js`.
  - Groups and matches courses to their corresponding terms, and provides the total amount of credits taken within each term.
  - Maps degree names to standardized degree IDs for consistent identification.
 - Regex Utilities ([front-end/src/utils/regexUtils.js](https://github.com/iKozay/TrackMyDegree/blob/main/front-end/src/utils/regexUtils.js))
    - Defines and exports regular expressions for matching transcript elements:
      - Degree names and concentrations
      - Course entries (including exemptions)
      - Term headers and separators
      - Extended credit program status
   - Provides helper functions to apply these patterns for parsing transcript text.

## Backend
### Store Transcript/Acceptance Letter data

#### Data Privacy Approach
The application follows a **client-side processing, server-side timeline storage** model that prioritizes student privacy:

**What is NOT stored on the server:**
- Raw PDF files (transcripts, acceptance letters)
- Extracted text content from PDFs  
- Any personally identifiable information from documents
- Original document metadata

**What IS stored on the server:**
- Final timeline structures only (planned course sequences)
- Course codes organized by semester/year
- Degree program associations
- User-defined timeline names
- Extended Credit Program flags

#### Database Storage Structure
Timeline data is stored across 5 normalized MySQL tables:
- `AppUser`: User identification
- `Degree`: Program information (SOEN, COMP, etc.)
- `Timeline`: Timeline metadata (name, degree, ECP status)
- `TimelineItems`: Individual semesters (Fall 2025, Winter 2026)
- `TimelineItemXCourses`: Course assignments per semester

#### Processing Flow
1. **Upload Phase**: PDFs processed entirely in browser using PDF.js
2. **Planning Phase**: Extracted data used to build interactive timeline
3. **Storage Phase**: Only the final course arrangement sent to backend
4. **Persistence**: Timeline structure stored in database, source documents discarded

This approach ensures that sensitive academic documents never leave the student's device while still providing the benefits of saved, shareable academic plans.

### Timeline

The timeline is essentially a planned sequence of courses a user will take to graduate.Tthe timeline is defined by the following entities/fields (user, degree, year, semester courses). The frontend will allow the user to create/update/delete a timeline then makes http request to the backend to store the timeline. The user can have multiple timelines.

- DB Tables: 

This is an example on how data is stored in MySQL tables(AppUser, Degree, Timeline, TimelineItems, TimelineItemXCourses)
      
AppUser                                    

| id | name  |           
| -- | ----- |
| u1 | Alice |

Degree  

| id | name  |           
| -- | ----- |
| d1 | SOEN  |

Timeline 

| id | user_id | name      | degree_id | isExtendedCredit | last_modified    |
| -- | ------- | --------- | --------- | ---------------- | ---------------- |
| t1 | u1      | Fall Plan | d1        | 0                | 2025-09-27 12:00 |

TimelineItems  

| id  | timeline_id | season | year |
| --- | ----------- | ------ | ---- |
| ti1 | t1          | fall   | 2025 |
| ti2 | t1          | winter | 2026 |


TimelineItemXCourses  

| timeline_item_id | coursecode |
| ---------------- | ---------- |
| ti1              | SOEN490    |
| ti1              | SOEN321    |
| ti2              | COMP335    |
| ti2              | ENG301     |

The Database Schema for this particular functionality is good for now and it can be used for the present development phase. However we might change stuff as we develop.

- API BACKEND: 

The timeline API has 3 endpoints, save, delete, and get All the timelines of a particular user. Those endpoints are handled by 3 controllers, which access sql db and perform the operations.

 1- Save endpoint: /timeline/save 

Save is using POST request to perform 3 things ( create, update, and get) this is not a good API design. This code needs to be refactored to use appropriate http method for different crud operations. (The method is also super long)

Another issue is frequent db access when inserting timeline data. Here is an example of that:

```
const uniqueCourses = Array.from(new Set(item.courses));
for (const courseCode of uniqueCourses) {
  await transaction
    .request()
    .input('timelineItemId', Database.msSQL.VarChar, timelineItemId)
    .input('courseCode', Database.msSQL.VarChar, courseCode)
    .query(
      `INSERT INTO TimelineItemXCourses (timeline_item_id, coursecode) 
       VALUES (@timelineItemId, @courseCode)`,
    );
}
```
We can use insert bulk instead.

2-  delte endpoint: /timeline/delete 

This endpoint is used to delete a timeline. Again, It's using post for delete! 

3- getAll endpoint: /timeline/getAll 

This endpoint is used to retrieve all timelines of a particular user. Again, it;s using post instead of get! 

Improvements: 

- API needs to improve  

- Refactor functions (routes, controllers) 

- Data base access needs to get reduced 

### Course information
### Scraping course Lists
There are multiple instances of scraping scripts in the codebase. Their locations are [Scraping/Scrapers](https://github.com/iKozay/TrackMyDegree/tree/main/Scraping/Scrapers), [Back-End/course data/Scraping/Scrapers](https://github.com/iKozay/TrackMyDegree/tree/main/Back-End/course-data/Scraping/Scrapers), and [course-data/Scraping/Scrapers](https://github.com/iKozay/TrackMyDegree/tree/main/course%20data/Scraping/Scrapers). Although there are differences between the scripts, they all work in the same way. The first thing to note is that the scrips come in groups with one for each course type (COMP, SOEN, ELEC, etc...). Those scripts are all identical with the only difference being the URL of the page being scraped and the output file. This means that much of the code relating to the scrapers is very redundant.

The script being analyzed here is the one present in [Back-End/course data/Scraping/Scrapers](https://github.com/iKozay/TrackMyDegree/tree/main/Back-End/course-data/Scraping/Scrapers) as it is the most complete one.

The scripts work as follows:
1. Uses a User-Agent header to get the content of the page (This is to mimics a browser and avoids bot detection).
2. Detects the correct HTML encoding
3. Parses the page using `BeautifulSoup`, an imported module
4. Cleans the text result
5. Using the `<div class="course">` tags to parse the page into individual courses
6. Extracts course info (Title, Credits, Description, Prerequisites, Corequisites, Notes)
7. Creates a dictionary with all the data
8. Saves the dictionary to a `.json` file

The `.json` files and the scripts do not appear to be mentioned anywhere else in the code which seems to indicate that they were only used to initially populate the database as that is how the courses are accessed in the rest of the code.      
### Controllers      
In TrackMyDegree, controllers serve as the primary layer that connects API routes with the database. Each controller focuses on a specific domain of the application: authentication, admin functionality, user management, course-to-pool mappings, and so on. This separation keeps responsibilities clear, making it easier to reason about changes or extend functionality without mixing unrelated logic. The controllers rely on the DBController to open and manage connections to the SQL Server database, ensuring a single, consistent access point for all database interactions.

Controllers are also responsible for structuring the flow of data. They validate and transform incoming requests into well-defined queries, while responses are normalized into project-wide result codes such as DB_OPS. These codes standardize how success, failure, or specific error states are communicated back to the API layer. This design allows the routes to remain lightweight, only handling input/output, while the controllers encapsulate the actual business rules and database operations.

Error handling and monitoring are tightly integrated within the controllers as well. Sentry is used to capture unexpected failures, while console logs provide runtime feedback during development. This ensures that both operational issues and unexpected runtime errors are captured. Finally, codebase is subject to some minor improvements.
## Database
## Logging
TrackMyDegree uses two main methods for runtime logging and error reporting:
- **Console Logging** for basic debugging and development
- **Sentry** for advanced error tracking, crash reporting, and performance monitoring

# Course Data

## Overview
- The course data folders (data, backend, frontend) serve as a centralized repo for storing and managing course-related data, including course's critical path, prerequisites, courses information. It contains parser and scraper scripts to access URLs containing course data, and retrieve these information for processing and using in later phases.

## Course Data folder
- The course data folder plays as a centralized database for storing course data. It contains files such as degree-regs/ that specified the courses required for specific degrees. At the moment, the course data contains only engineering majors at Concordia University.
- Course data folder includes JSOB files which contain the processed data after scraping from course data URLs
- This folder also includes the scripts for organizing and scraping data. This will be discussed in the improvements section.

## Back-End
- This folder is responsible for scraping, processing, and preparing course data for use in the backend of the application.
- It contains scrapers to extract information from Concordia University websites. It parsers raw HTML from websites to the project's repo and then scrapers will convert them into structured data like JSON. 

## Front-End
- This folder is used to store course data that is consumed by the front-end of the application
- It also contains scrapers, parsers, course data as in course data folder and backend
- In Front-End, only SOEN program's courses were extracted and displayed. This will be discussed in the improvements section.

## Idea for Improvement
- **Consolidate**: If possible, consolidate the scraping, parsing logic into one directory to avoid redundancy. Currently, parser, scrapers, data are stored in all course data folder, front-end, and back-end. This could cause confusion when it comes to fixing errors, debugging.
- **Separation of concern**: Restructured course data, front-end, back-end, so that each will be responsible for one functionality.
- **Clean Up**: Remove unused code section to simplify the project structure.

# Authentication System Documentation

## Overview
JWT-based authentication system supporting three user types (student, advisor, admin) with role-based access control.

## Technology Stack
- **Backend**: Node.js/TypeScript with express, Microsoft SQL Server
- **Authentication**: JWT with encrypted session tokens
- **Security**: bcryptjs, rate limiting, CORS, Sentry monitoring

## Core Components
- **Auth Controller**: Login, registration, password reset with OTP
- **JWT Utils**: Token generation/verification, cookie config
- **Session Utils**: AES-GCM encrypted tokens with device binding
- **Middleware**: Auth verification, admin checks, rate limiting

## Authentication Flow
1. **Login**: Email/password → bcrypt verification → JWT + session token → HttpOnly cookie
2. **Registration**: Input validation → password hashing → database insertion
3. **Password Reset**: Email → 4-digit OTP (2min expiry) → email notification → reset
4. **Session Refresh**: JWT verification → device validation → new tokens

## Security Measures
- **Passwords**: bcryptjs (10 salt rounds), no plain text storage
- **JWT**: HttpOnly cookies, HTTPS-only in production, 1-hour expiry
- **Sessions**: Device/IP binding, AES-GCM encryption, automatic refresh
- **Rate Limiting**: 5 login/signup per minute, 5 forgot-password per 2min
- **CORS**: Whitelist origins, credential support
- **Monitoring**: Sentry error tracking, failed attempt logging

## User Types
```typescript
enum UserType { STUDENT, ADVISOR, ADMIN }
```

## Key Improvements Needed
- **Security**: 2FA, password policies, account lockout, email verification
- **Performance**: Redis caching, bulk database operations
- **UX**: Social login, password strength meter, remember me option

## Configuration
```env
JWT_SECRET, JWT_ORG_ID, JWT_EXPIRY=1h, SESSION_ALGO=aes-256-gcm
EMAIL_USER, EMAIL_PASSWORD, NODE_ENV
```

### Frontend Sentry Integration

**Initialization:**  

Sentry is initialized in `front-end/src/middleware/sentry_instrument.js`:

- The DSN is set in environment variables.

- Initialization is imported in `src/App.js` so Sentry is active for the whole app.

**Error Capture:**  

Manual calls to Sentry are made for unexpected errors:

```javascript

try {

  // ...code

} catch (error) {

  Sentry.captureException(error);

}

```

Custom error classes may also capture automatically:

```javascript

class TimelineError extends Error {

  constructor(message) {

    super(message);

    this.name = 'Error in Timeline Page';

    Sentry.captureException(this);

  }

}

```

**Performance:**  

Browser tracing is enabled, so navigation, rendering and slow component loads are tracked.


### Backend Sentry Integration

**Initialization:**  

Sentry is initialized in `Back-End/middleware/sentryMiddleware.ts`.

**Error Capture:**  

- Used in try/catch blocks in controllers and services to log handled errors.

- Integrated into global error handlers to log unhandled errors and routing errors:

  ```typescript

  export const errorHandler = (err, req, res, next) => {

    Sentry.captureException(err);

    res.status(err.status || 500).json({

      error: err.message || 'Internal Server Error',

    });

  };

  ```

**Performance:**  

Backend request profiling is enabled for slow API diagnostics.
## CI/CD
This section describes the current system setup, including testing, deployment, and containerization. It also outlines potential improvements to enhance security, consistency, and automation in the workflow.

1. System Testing
- Runs tests on push and pull requests
- Verifies exit status of the test-container
- Cleans up resources after completion

2. Deployment
- Connects to a VPS on DigitalOcean via SSH (key-based authentication)
- Pulls the latest version of the `main` branch
- Runs `docker-compose up`

3. Docker Compose
- Defines containers for: 
  - Backend tests
  - Frontend app 
  - Backend app 
  - MS SQL
  - Redis 

4. Dockerfiles (Backend & Frontend)
- Install dependencies
- Start the application

5. SQL Entrypoint Script
- Starts SQL Server
- Runs initialization script

Areas for Improvement

1. Integrate SonarCloud into CI for code quality and coverage reporting
2. Add a build step in CI and publish images to GitHub Container Registry
3. Reconsider test setup:
   - Run frontend tests within the existing test-container, or
   - Remove the test-container if redundant
4. Improve `deploy.yml`:
   - Replace `git pull main` with:
     ```bash
     docker-compose pull
     docker-compose up -d
     ```
   - Or remove `deploy.yml` entirely and use a service like [Watchtower](https://github.com/containrrr/watchtower) in `docker-compose`
5. Review network setup in `docker-compose.yml` (minimize exposed ports)
6. Switch to Docker secrets for sensitive values
7. Backend Dockerfile: remove line 13 (currently suppresses ESLint errors)
8. Standardize frontend and backend Dockerfiles:
   - Address minor inconsistencies
   - Investigate why dependency manager was switched from `npm` to `yarn`
9. Improve SQL entrypoint script:
   - Pass the password securely (e.g., via secrets)

