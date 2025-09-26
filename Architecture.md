# Current Architecture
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
### Store transcript data
### Timeline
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
## Database
## Logging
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
