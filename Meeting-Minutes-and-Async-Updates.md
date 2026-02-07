# Templates
## Meeting Minutes
~~~
## Meeting ## (YYYY-MM-DD)
```
Attendance: <people’s names>
Absent: <people’s names>
Note taker: <rotate person>
Notes: <bullet points>
Action items: <bullet points on what you will do, ideally linked to issues>
```
~~~
## Async Written Updates
~~~
- Name
```
What did I work on since the last update?
What am I planning to work on next?
What blockers are impeding my progress?
```
~~~
# Iteration 1
## Meeting 01 (2025-09-20)
```
Attendance: Zeiad, Jessica, Omar, Yassine, Miskat, Abdelmalek, Anh Thien, Beaudelaire, Mohamed, Sadee
Absent: Ayaan
Note taker: Zeiad
Notes: 
- Discussed the change from SmartGrocer to TrackMyDegree
  - SmartGrocer was the last resort if no stakeholder was found. With TrackMyDegree we have one
- Discussed the scope of TrackMyDegree and how we can work on many aspects of the project
- Quickly went over the current system architecture
Action items:
- Write a more detailed proposal to consolidate project requirement with stakeholder (Zeiad)
- Document the current system of TrackMydegree (Everyone)
```
## Async Written Updates (2025-09-24)
- Zeiad
```
What did I work on since the last update?
- Annotated files that are part of CI/CD (PR #3)
What am I planning to work on next?
- Fill the CI/CD section under Architecture in the wiki
What blockers are impeding my progress?
- None
```
- Jessica
```
What did I work on since the last update?
- Started commenting the files that are part of the Upload Transcript flow
What am I planning to work on next?
- Finish commenting the files that are part of the Upload Transcript flow
- Update the Front End - Upload Transcript in the Google document Track My Degree Code Documentation
What blockers are impeding my progress?
- None
```
- Thien
```
What did I work on since the last update?
- Started reading the section related to Course Data and how it is used ([issue](https://github.com/iKozay/TrackMyDegree/issues/5)).
What am I planning to work on next?
- Documenting the findings and merge to main
What blockers are impeding my progress?
- None
```
- Omar
```
What did I work on since the last update?
- Analyzed the scraping scripts and added their description to the wiki
What am I planning to work on next?
- Document the different pages in the front end
What blockers are impeding my progress?
- None
```
- Ayaan
```
What did I work on since the last update?
- Went over last meeting notes and TrackMyDegree overview
What am I planning to work on next?
- Understanding the TrackMyDegree project and the repo
What blockers are impeding my progress?
- None
```
- Sadee
```
What did I work on since the last update?
- Went all around the website, located some dysfunctional components and noted some UI improvements
What am I planning to work on next?
- Document how the Controllers work in the backend and explain their behavior
What blockers are impeding my progress?
- None
```
- Miskat
```
What did I work on since the last update?
- Explored the codebase to understand its structure and functionality.
- Ran the demo and observed how different components interact.
- Started reviewing backend controllers to get a sense of current behavior.

What am I planning to work on next?
- Document the backend controllers in detail and explain their functionality.
- Add comments and notes in the code to make it easier for the team to understand.
- Update the Wiki with summaries of controller behaviors and usage.

What blockers are impeding my progress?
- None

```
- Yassine
```
What did I work on since the last update?
- Set up the development project
- Read  some parts of the code
What am I planning to work on next?
- Planning to document timeline functionality
What blockers are impeding my progress?
- None
```
- Abdelmalek
```
What did I work on since the last update?
- Set up and run the project
- Went through parts of the code
What am I planning to work on next?
- Try to understand the general picture of whats happening and at least some part of the code.
What blockers are impeding my progress?
- None
```
## Async Written Updates (2025-09-26)
- Zeiad
```
What did I work on since the last update?
- Finished documenting CI/CD
- Drafted detailed project features documents that will be presented in next meeting. This document will be used to create the epics and user stories
What am I planning to work on next?
- I will pick a new component from Architecture diagram to document
What blockers are impeding my progress?
- None
```
- Jessica
```
What did I work on since the last update?
- Finished documenting UploadTranscript
    - Added comments in the component and related functions, as well as the tests.
    - Updated the UploadTranscript section in the wiki
What am I planning to work on next?
- Will verify which sections from the Architecture need to be handled next on Sunday or Monday morning
What blockers are impeding my progress?
- None
```
- Ayaan
```
What did I work on since the last update?
- Going over the repo and trying to understand the architecture
What am I planning to work on next?
- Picking a project component and document my findings
What blockers are impeding my progress?
- None
```
- Thien
```
What did I work on since the last update?
- Documented and merged changes about Course Data for Back-End, Front-End, Course Data ([issue](https://github.com/iKozay/TrackMyDegree/issues/5)).
What am I planning to work on next?
- Set up project and looking into how to refactor current project.
What blockers are impeding my progress?
- None
```

- Mohamed
```
What did I work on since the last update?
- Documented the timeline routes (/save, /getAll, /delete) with current behavior and refactoring opportunities.
- Reviewed Jest tests for timeline routes and noted inconsistencies (e.g., getAll returning message vs. error).
- Added structured documentation for controller methods like removeUserTimeline with improvement notes.
What am I planning to work on next?
- Refactor timeline routes and controller to use consistent response objects and move DB logic into repository.
- Update and align test cases with the refactored API contract.
What blockers are impeding my progress?
- Some tests pass in container but fail locally due to inconsistent handling of null vs. empty results.
- Need clarity on expected API contract for getAll (should return message or error when no timelines found).
```
- Sadee
```
What did I work on since the last update?
- Annotated 8 of 17 Controllers in the Back-End, explained their purposes and functionality (PR #23)
What am I planning to work on next?
- Annotate the rest of the Controllers and document the entire functionality of Controllers in the Architecture under Wiki
What blockers are impeding my progress?
- None
```
- Miskat
```
What did I work on since the last update?
- Documented rest of the backend controllers with in-code comments explaining their purpose, inputs, outputs, and error handling.
What am I planning to work on next?
- Start updating GitHub Wiki pages to reflect the documented controllers with summaries and usage notes.
- Verify that all annotations are consistent in style and format across all controllers.
- Start updating GitHub Wiki pages to reflect the documented controllers with summaries and usage notes.
What blockers are impeding my progress?
- None
```
- Abdelmalek
```
What did I work on since the last update?
- Decided to work on understanding the logging process
What am I planning to work on next?
- Document the logging
What blockers are impeding my progress?
- There are some parts of the logging process that i dont understand. I will ask for help in the next meeting.
```
- Yassine
```
What did I work on since the last update?
- Document the timelline functionalities
- Created issues for timeline refactoring
- Started refactoring timelinePage (ongoing)
What am I planning to work on next?
- Continue working on refactoring!
What blockers are impeding my progress?
- None
```
## Meeting 02 (2025-09-27)
```
Attendance: Zeiad, Omar, Yassine, Abdelmalek, Anh Thien, Beaudelaire, Mohamed, Sadee, Ayaan
Absent: Jessica, Miskat
Note taker: Anh Thien

NOTES:
- Team members discussed about what have been done during current sprint
  - CI/CD
  - Scraper
  - Course Data
  - Timeline
- Discussed about UI and improvement plans
- Discussed the features suggested by the stakeholders
- Discussed about what should be done in the next sprint
  - Refactoring the code 
  - Considering to implement new features
- Which features should be refactored

ACTION ITEMS:
- Set up database, credentials, project running in order to start refactoring the current project codebase.
- Consider a feature should be worked on along with refactoring (consider between displaying what student is missing and produce sequence)
- Starting to refactor current code
```
## Async Written Updates (2025-09-29)
- Zeiad
```
What did I work on since the last update?
- Review PRs for documentation
- Created user stories based on project proposal
- Created user story for improving ci/cd (#31)
What am I planning to work on next?
- Create the individual tasks for ci/cd
- Start tackling them one by one
What blockers are impeding my progress?
- None
```
- Jessica
```
What did I work on since the last update?
- Review PRs for documentation
- Copied the Figma project to my account so we don't lose access
What am I planning to work on next?
- See with the rest of the team which task I can tackle next
What blockers are impeding my progress?
- None
```
- Thien
```
What did I work on since the last update?
- Review PRs from other team members
- Research about the refactoring features 
What am I planning to work on next?
- Select a feature to start working on refactoring
What blockers are impeding my progress?
- None
```
- Miskat
```
What did I work on since the last update?
- Finished the commenting
What am I planning to work on next?
- understand rest of the comments by other teammates
What blockers are impeding my progress?
- None
```
- Ayaan
```
What did I work on since the last update?
- Documenting Store Transcript Info and Upload Transcript/Acceptace Letter
What am I planning to work on next?
- Documenting Timeline (Frontend)
What blockers are impeding my progress?
- None
```

- Yassine
```
What did I work on since the last update?
-  Refactoring timelinePage (ongoing)
What am I planning to work on next?
- Improve code 
What blockers are impeding my progress?
- None
```
- Abdelmalek
```
What did I work on since the last update?
- Created issue for documenting the logging
- Documented the logging functionality in the wiki page
What am I planning to work on next?
- Refactoring the upload acceptance page
What blockers are impeding my progress?
- None
```

# Iteration 2
## Async Written Updates (2025-10-01)
- Zeiad
```
What did I work on since the last update?
- Integrated SonarQube in CI pipeline
- Started researching domain name and hosting platform options for deployment
What am I planning to work on next?
- Once I finish research, I will share findings with rest of team and take decision during next meeting
What blockers are impeding my progress?
- None
```
- Ayaan
```
What did I work on since the last update?
- Documented Timeline (Frontend)
- Published PR for documenting Upload Acceptance Letter/Transcript and Timeline 
What am I planning to work on next?
- Start working on other refactoring tasks
What blockers are impeding my progress?
- None
```
## Short Meeting (2025-10-02)
```
Attendance: Zeiad, Yassine, Abdelmalek
Absent: 
Note taker: Zeiad
Notes:
- What are the current risks that need to be handled ASAP?
  - Parsing transcript and acceptance letter is broken
  - Course data is stale/old. Need to automate it
  - Very High code complexity in frontend (especially timeline)
- Course data (number of credits, pre/co-requisites, description)
  - Need to update scrapers to: (1) update data periodically and (2) generalize parsing to adapt to all degrees
  - Will keep the current db schema
- Course schedule (course section, semester, number of seats from Concordia OpenData)
  - Will keep it as is for now: pull data on demand. In the future, we may look into the benefits of caching schedule
- Suggestion to move from MS SQL to MongoDB. Main argument points:
  - Data is already in JSON
  - Too many RAW sql queries in backend. Using an ORM/ODM (mongoose in this case) will significantly improve productivity, maintainability and performance
  - We can use in parallel with a graph db (Neo4j for example). So MongoDB will store course data and neo4j will store course dependencies graph
Action items:
- Create a migration plan to move from MS SQL to MongoDB (+ maybe graph-based db). Present plan to the whole team for discussion on next meeting
```
## Async Written Updates (2025-10-04)
- Zeiad
```
What did I work on since the last update?
- Finished researching domain name and hosting platform options for deployment
- Meeting yesterday with Yassine and Abdelmalek discussing design changes
What am I planning to work on next?
- Set the goals for this sprint and assign tasks to everyone
What blockers are impeding my progress?
- None
```
- Jessica
```
What did I work on since the last update?
- Started working on task 42: Implement Docker Secrets
What am I planning to work on next?
- Keep working on my current task
What blockers are impeding my progress?
- Db login issues after implementing the secrets - secrets are properly propagated to the Docker secrets and to the backend. I think it might be something with the init SQL script, but I'm having trouble pinpointing what is causing issues - I've reached out to Zeiad for help.
```
- Yassine
```
What did I work on since the last update?
- Document existent API using swagger
- Planning migrations
- Discussing schema with members
What am I planning to work on next?
- finalized the schema with the members
- start migration of controllers and db
What blockers are impeding my progress?
- None
```
- Thien
```
What did I work on since the last update?
- Reviewed PRs from CI/CD related tickets.
- Started working on configuring CI pipeline to publish docker image
What am I planning to work on next?
- Complete publishing Docker Image
What blockers are impeding my progress?
- None
```
- Abdelmalek
```
What did I work on since the last update?
- Tried understanding the code of the upload acceptance page.
- Found out that this functionality is not working (it doesn't even work in the trackmydegree website).
- Meeting yesterday with Yassine and Zied discussing design changes
What am I planning to work on next?
- Continue working on the upload acceptance page
What blockers are impeding my progress?
- None
```
- Ayaan
```
What did I work on since the last update?
- Understand the scope and functioning of database migration
What am I planning to work on next?
- Start working on migrating Admin and AppUser controller 
What blockers are impeding my progress?
- None
```
- Miskat
```
What did I work on since the last update?
- Attended sprint planning meeting; 
- received database migration tasks for userDataController, sectionController, and coursepoolController.

What am I planning to work on next?
- Analyze existing SQL controllers and Mongoose models to understand migration requirements and patterns.

What blockers are impeding my progress?
- None currently.
```
## Meeting 03 (2025-10-04)
```
Attendance: Abdelmalek Mouhamou, Anh Thien Nguyen, Jessica Beauchemin, Miskat Mahmud, Mohamed Saidi, Omar Hammodan, Sadee Mohammad Shadman, Syed Ayaan Jilani, Yassine Ibhir, Zeiad Badawy
Absent: Beaudelaire Tsoungui Nzodoumkouo
Note taker: Omar Hammodan
Notes: 
- Went over the risks of the project
	- Parser doesn't work
	- Course data was uploaded manually
	- Front end is not optimized
- Deployment options
	- Server options
	- Domain name
- Possibly use a graph database to store degree requirements
- How to update the database diagram

Action items:
- Load course data automatically
- Eliminate as many risks as possible
- Migrate the database from Microsoft SQL Server to MongoDB
```
## Async Written Updates (2025-10-06)
- Zeiad
```
What did I work on since the last update?
- Purchased VPS and updated Budget documentation page
- Created MongoDB schema and set a plan for migration
What am I planning to work on next?
- Work on CI/CD tasks to finish them asap
- Review db migration PRs if any
What blockers are impeding my progress?
- None
```
- Thien
```
What did I work on since the last update?
- Configured CI pipeline to publish docker image to Github Container Registry
What am I planning to work on next?
- Improve CI pipeline to download built packages.
What blockers are impeding my progress?
- None
```
- Jessica
```
What did I work on since the last update?
- Completed the tasks 42 and 45 to use docker secrets in docker-compose, backend, and entrypoint script
What am I planning to work on next?
- Work on CI/CD task 43 to setup ESLint
What blockers are impeding my progress?
- None
```
- Ayaan
```
What did I work on since the last update?
- Understand the code of old AppUser controller
- Create the new mongo AppUser controller
What am I planning to work on next?
- Understand the code of old Admin controller
- Create new mongo Admin controller
What blockers are impeding my progress?
- None
```
- Miskat

```
What did I work on since the last update?
- Analyzed migration requirements for all three controllers; 
- implemented userDataController_mongo.ts with Timeline flattening and embedded data handling;

What am I planning to work on next?
- Resolve TypeScript type issues and module path resolution; 
- verify userDataController tests pass.

What blockers are impeding my progress?
- Module resolution issues with @Util/DB_Ops path alias and TypeScript null type assertions for _id fields.

```

## Async Written Updates (2025-10-08)
- Zeiad
```
What did I work on since the last update?
- Started working on proxy and ssl setup (#40 and #44)
- Did db migration for feedback controller
What am I planning to work on next?
- push changes for proxy and ssl setup (#40 and #44)
- migrate DegreeXCPController.ts
What blockers are impeding my progress?
- None
```
- Jessica
```
What did I work on since the last update?
- Worked on setting up ESLint (#43) - it is now in PR
What am I planning to work on next?
- Will see if there are any other tasks that I can pick up in CI/CD; otherwise, might pick up the creation of personas.
What blockers are impeding my progress?
- None
```
- Thien
```
What did I work on since the last update?
- Worked on adding Watchtower to automatically pulling docker images from GHCR
What am I planning to work on next?
- I will work on Data Migration related tasks
What blockers are impeding my progress?
- None
```
- Ayaan
```
What did I work on since the last update?
- Understand the code of old Admin controller
- Create new mongo Admin controller
What am I planning to work on next?
- Write test for both new controllers
What blockers are impeding my progress?
- None
```

- Miskat

```
What did I work on since the last update?
- Fixed all userDataController issues
- analyzed sectionController and determined no migration needed (external API only); 
- implemented coursepoolController_mongo.ts with 19 test cases.

What am I planning to work on next?
- Resolve Mongoose DocumentArray type issues and schema validation conflicts in coursepoolController tests.

What blockers are impeding my progress?
- Mongoose schema validation conflicts (empty name requirement) and DocumentArray type issues with filter/pull methods.

```
## Async Written Updates (2025-10-10)
- Yassine
```
What did I work on since the last update?
- coded requisite and courseXCP controllers for mongo. (pr #88)
- wrote tests
What am I planning to work on next?
- improve code when suggested
- refactor timeline
What blockers are impeding my progress?
- None
```
- Jessica
```
What did I work on since the last update?
- Worked on migration of authController and wrote tests (task 55)
What am I planning to work on next?
- Will review my work and make a PR
What blockers are impeding my progress?
- None
```
- Ayaan
```
What did I work on since the last update?
- Write tests for new Admin and AppUser controllers
What am I planning to work on next?
- Publish PR both new controllers
What blockers are impeding my progress?
- None
```
- Thien
```
What did I work on since the last update?
- Create exemption Controller for MongoDB
- Write tests for this controller
- Create a PR for the new changes
What am I planning to work on next?
- Take the tasks of writing Personas
What blockers are impeding my progress?
- None
```
- Miskat

```
What did I work on since the last update?
- Resolved all coursepoolController issues using splice() method 
- completed 2 controller migrations
- documented migration differences for PR comments.

What am I planning to work on next?
- Push branches, create PRs for code review; 

What blockers are impeding my progress?
- None currently.

```
- Zeiad
```
What did I work on since the last update?
- push changes for proxy and ssl setup (#40 and #44)
- migrate DegreeXCPController.ts
What am I planning to work on next?
- Review PRs for db migration and merge to main
What blockers are impeding my progress?
- None
```
## Meeting 04 (2025-10-11)
```
Attendance: Abdelmalek Mouhamou, Anh Thien Nguyen, Jessica Beauchemin, Miskat Mahmud, Mohamed Saidi, Omar Hammodan, Sadee Mohammad Shadman, Syed Ayaan Jilani, Yassine Ibhir, Zeiad Badawy, Beaudelaire Tsoungui Nzodoumkouo
Absent: None
Note taker: Ayaan Jilani
Notes: 
- Progress update on DB migration
	- All the new controllers must have sufficient test coverage
- Progress update on trancript and acceptance letter
	- Testing the new fix with unoffical transcripts of team members
- All PR's for the above should be merged by Sunday which is sprint deadline
- Plan for DB Migration Phase 2
	- Refactor and optimize new controllers
	- Remove redundant routes
- Plan for Frontend refactoring
	- Create and assign tasks
	- Preferrably done within reading week holiday
- Meeting with stakeholder on Oct 16

Action items:
- Give progress update to the stakeholder
- Ask plan for release 1 (focus on refactoring or features) and additional feedback
- Jump on to DB Migration Phase 2 and Frontend refactoring ASAP
```
## Async Written Updates (2025-10-13)
- Thien
```
What did I work on since the last update?
- Created personas
- Review PRs
What am I planning to work on next?
- Will discuss with the team
What blockers are impeding my progress?
- None
```



## Async Written Updates (2025-10-14)
- Yassine
```
What did I work on since the last update?
-  Refactoring timelinePage (ongoing)
What am I planning to work on next?
- Improve code 
- Write tests
What blockers are impeding my progress?
- None
```
- Miskat
```
What did I work on since the last update?
- Reviewed project requirements and identified areas in AdminPage that required modular refactoring.
- Analyzed component structure, responsibilities, and testing gaps.
- Planned breakdown into separate UI components and hooks.

What am I planning to work on next?
- Begin refactoring AdminPage into smaller, reusable parts and define consistent hook patterns.

What blockers are impeding my progress?
- Some unclear naming conventions and coupling between state logic and UI components.

```

# Iteration 3
## Async Written Updates (2025-10-15)
- Jessica
```
What did I work on since the last update?
- Started working on task 106 Fix issues flagged by sonarqube, there are a lot of minor issues and about a dozen methods with high complexity that need to be broken down. This task will take some time, but almost all minor issues are fixed.
What am I planning to work on next?
- Breakdown highcomplexity methods and fix some other issues.
What blockers are impeding my progress?
- None
```
## Async Written Updates (2025-10-17)
## Async Written Updates (2025-10-19)
- Yassine
```
What did I work on since the last update?
-  Refactoring timelinePage 
-  More tests (ongoing)
What am I planning to work on next?
- Improve code 
- Write tests
What blockers are impeding my progress?
- None
```

- Miskat
```
What did I work on since the last update?
- Completed refactor of AdminPage into modular components.
- Implemented useBackupManager, useDatabaseTables, and useTableRecords hooks for better separation of logic.
- Created BackupManagement, TablesList, and RecordsTable components for clearer UI hierarchy.

What am I planning to work on next?
- Write comprehensive test cases for all AdminPage hooks and components.

What blockers are impeding my progress?
- Minor issues with mock handling during hook testing and coverage configuration.
```
## Async Written Updates (2025-10-20)
## Async Written Updates (2025-10-22)
- Jessica
```
What did I work on since the last update?
- Finished task 106 Fix issues flagged by sonarqube.
What am I planning to work on next?
- Start working on task 112
What blockers are impeding my progress?
- None
```

- Miskat
```
What did I work on since the last update?
- Finalized AdminPage refactor and validated functionality through unit tests.
- Achieved full coverage for BackupManagement, TablesList, and RecordsTable.
- Ensured proper prop validation and test isolation.

What am I planning to work on next?
- Begin analysis and refactoring of CourseListPage for improved maintainability.

What blockers are impeding my progress?
- SonarQube not properly detecting coverage despite successful Jest test execution.
```
## Async Written Updates (2025-10-24)
- Jessica
```
What did I work on since the last update?
- Started working on task 112 - add tests for transcriptParser.
What am I planning to work on next?
- Will keep working on task 112.
What blockers are impeding my progress?
- None
```
-Miskat
```
What did I work on since the last update?
- Completed implementation of CourseListPage components and hooks.
- Refactored page to use modular architecture and Framer Motion for transitions.
- Added PropTypes for all components and resolved ESLint/SonarQube warnings.

What am I planning to work on next?
- Develop and run test cases for each hook and component to ensure high coverage.

What blockers are impeding my progress?
- Jest environment configuration needed adjustments for jsdom and fetch mocking.
```
- Omar
```
What did I work on since the last update?
Added course scraping when requesting for degree requirements
What am I planning to work on next?
Add degree specific constraints and rules
What blockers are impeding my progress?
none
```
## Meeting 05 (2025-10-25)
```
Atendance: Ayaan, Zeiad, Jessica, Miskat, Anh Thien, Beaudelaire, Sadee, Abdelmalek
Absent: Omar, Yassine, Mohamed
Note taker: Anh Thien
Notes: 
- Discussed the key takeaways of team lead with Dr. Rigby
  - First release documentations
- Discussion with the stakeholders
  - Plan for the first sprint: first feature 
- Discussion the current individual progress
- Make sure to improve based on Sonarqube
- New UI designs: improvements
- Direction for feature 1 from stakeholder
```
## Async Written Updates (2025-10-25)
- Yassine
```
What did I work on since the last update?
-  finished timeline refactoring
-  finished testing
- imporove code coverage
What am I planning to work on next?
- build a new timeline prototype 
- design data structure for the timeline
What blockers are impeding my progress?
- None
```

## Async Written Updates (2025-10-27)
- Miskat
```
What did I work on since the last update?
- Finalized tests for CourseListPage, achieving consistent coverage across all hooks and UI components.
- Verified all pages render correctly and respond properly across desktop and mobile layouts.
- Ensured full code review compliance and documentation updates.

What am I planning to work on next?
- Review integration with main branch and address any merge or coverage tracking issues.

What blockers are impeding my progress?
- None at the moment; awaiting team feedback for final merge.
```
# Iteration 4
## Async Written Updates (2025-10-27)
## Async Written Updates (2025-10-29)
## Async Written Updates (2025-10-31)
## Meeting 06 (2025-11-01)
```
Attendance: Abdelmalek Mouhamou, Anh Thien Nguyen, Jessica Beauchemin, Miskat Mahmud, Mohamed Saidi, Omar Hammodan, Sadee Mohammad Shadman, Syed Ayaan Jilani, Yassine Ibhir, Zeiad Badawy, Beaudelaire Tsoungui Nzodoumkouo
Absent: None
Note taker: Yassine Ibhir
Notes: 

- Make release notes better
- Review all the tasks that you worked to make sure to have Priority, Risk, Size, Estimate and Iteration defined properly
- Try to finish MongoDB migration and get rid of SQL asap.
- Finishing documentation in the wiki.
- Questions and ideas
  - Discuss the state of the project.
  - State of the scraper, Acceptance letter, and Transcript
  - make a new timeline data structure
  - Discuss prototypes
Action items:
- Finaliza the migrations
- Remove all the sql controllers
- build a prototype for the new features
- build a prototype for the timeline

Yassine
```
What did I work on since the last update?
-  finished timeline refactoring
-  finished testing
- imporove code coverage
What am I planning to work on next?
- build a new timeline prototype 
- design data structure for the timeline
What blockers are impeding my progress?
- No
## Async Written Updates (2025-11-03)
- Miskat
```
What did I work on since the last update?
- got assigned to work on feature 1

What am I planning to work on next?
- discussion with sadee for plan

What blockers are impeding my progress?
- none
```
## Async Written Updates (2025-11-05)
## Async Written Updates (2025-11-07)
-Jessica
```
What did I work on since the last update?
- Worked on investigating and updating the middleware in the backend last week and updating documentation in the wiki (completed the task).
- Worked on dedicated mail service; it is ready but waiting on task 140.
- Worked on wiki documentation: Name Conventions and Infrastructure and Tools.

What am I planning to work on next?
- Finish my task for the mail service (143) whenever I'm unblocked.
- Keep on updating wiki where needed.

What blockers are impeding my progress?
- Waiting for merge of task 140 so I can complete 143.
```

-Miskat
```
What did I work on since the last update?
- decided that sadee will work on implementation and i will do testing

What am I planning to work on next?
- Develop and run test cases 

What blockers are impeding my progress?
- waiting for sadee to finish implementation
```
## Meeting 07 (2025-11-08)
```
Attendance: , Anh Thien Nguyen, Jessica Beauchemin, Miskat Mahmud, Mohamed Saidi, Sadee Mohammad Shadman, Yassine Ibhir, Zeiad Badawy, Beaudelaire Tsoungui Nzodoumkouo
Absent: Abdelmalek Mouhamou, Omar Hammodan, Syed Ayaan Jilani (Due to exams)
Note taker: Miskat Mahmud
Notes:
- Talked about release 1 presentation
- planned for demo
- plan for completing documentation (and assigned to team members different sections)
- Deployment strategy
- Discussion about Typescript vs Javascript (majority agreed on switching to Typescript)
Action items:
- Finish the documentation
- merging The PR before release
```
## Async Written Updates (2025-11-10)
-Miskat
```
What did I work on since the last update?
- finished the tests
- fix the sonarqube issues

What am I planning to work on next?
- waiting for PR to be reviewed

What blockers are impeding my progress?
- none
```
- Jessica
```
What did I work on since the last update?
- Finished MailService task

What am I planning to work on next?
- 

What blockers are impeding my progress?
- none
```
# Iteration 5
**NOTE: Async Written Updates have been [moved](https://github.com/iKozay/TrackMyDegree/discussions/183) here.**
## Meeting 08 (2025-11-15)
```
Attendance: Anh Thien Nguyen, Jessica Beauchemin, Miskat Mahmud, Mohamed Saidi, Abdelmalek Mouhamou, Omar Hammodan, Syed Ayaan Jilani , Yassine Ibhir, Zeiad Badawy, Beaudelaire Tsoungui Nzodoumkouo
Absent: Sadee Mohammad Shadman
Note taker: Zeiad
Notes:
- Written updates are now done in Github Discussion instead of this wiki. Once a week every Wednesday
- Sprint 5 plan:
  - fix bugs in current deployment
  - implement new UI for timeline and requirements page
  - Add integeration, performance and stress testing
- Sprint 6 plan:
  - This sprint is 4 weeks long. We will use this sprint to start implementing Feature 2 (automatic unofficial audit) and Feature 3 (Co-op sequence compliance)
- Assign everyone tasks for Sprint 5
- Yassine demo his timeline prototype and new data structure used by the timeline page 
Action items:
- everyone creates github issues for their tasks and work on them
- If you find any bugs, create a github issue for it under https://github.com/iKozay/TrackMyDegree/issues/179
```
# Iteration 6
## Meeting 9 (2025-11-29)
```
Attendance: Jessica Beauchemin, Miskat Mahmud, Mohamed Saidi, Sadee Mohammad Shadman, Yassine Ibhir, Zeiad Badawy, Beaudelaire Tsoungui Nzodoumkouo, Abdelmalek Mouhamou, Omar Hammodan
Absent: Anh Thien Nguyen, Syed Ayaan Jilani
Note taker: Jessica Beauchemin
Notes:
- Went over sprint goals
  - Frontend:
    - Move current frontend to new UI
    - Refactor components to use TypeScript instead of JavaScript
  - Backend:
    - Improve/fix issues with TranscriptParser and Scraper
- Next meeting will be on December 13th at 14:00
Action items:
- Zeiad will investigate the issues with configuration with Concordia Server for prod
- Schedule a meeting with stakeholder before end of year
  -  Everyone: write down any questions/concerns for the stakeholder
```
## Meeting 10 (2025-12-16)
```
Attendance: Jessica Beauchemin, Mohamed Saidi, Zeiad Badawy, Omar Hammodan, Anh Thien Nguyen
Absent: Sadee Mohammad Shadman, Yassine Ibhir, Beaudelaire Tsoungui Nzodoumkouo, Abdelmalek Mouhamou
Note taker: Zeiad Badawy
Notes:
- Need to prioritize critical tasks
- Advisor going on vacation until Feb
- Get production server online
- Need to get as many users as possible. We will post on Discord (ENCS Concordia) and Reddit and share with friends
- Feedback mechanism is currently broken in staging. Needs to fix before pushing to prod
- Breakdown Feature 2 and Feature 3 into tasks

Action items:
- Send email to advisor: Overview for Release 2 (Feature 2 and Feature 3) and ask her to give a point of contact with other advisors during her vacation
- Get a running production deployment
- Low priority task: Assess if Posthog is sufficient for our needs
- Low priority task: Replace Sentry to give visibility to everyone because it only supports 1 user on the free plan
```
### Typescript Frontend Scope
```
Attendance: Zeiad Badawy, Yassine Ibhir, Abdelmalek Mouhamou
Note taker: Zeiad Badawy
- We revisited the plan to rewrite the entire frontend in TypeScript.
- Based on further discussions, we agreed to limit the rewrite to the Timeline page only, as the rest of the frontend is stable and would not benefit significantly from a full migration.
- The current Timeline implementation handled ECP but not COOP. The ECP integration itself is partial — not all ECP courses are included, and those that are were added through hardcoded logic. This makes the feature inconsistent with the rest of the system and difficult to extend or maintain.
- Even though we previously tried to decouple the original ~2000-line TimelinePage file into smaller components, the overall architecture remains non‑modular, making debugging and maintenance challenging.
- Some functionality, such as the ECP-specific logic, is implemented through multiple scattered edge‑case conditions, which further limits extensibility.
- Rewriting the Timeline page in TypeScript will improve state management and establish a more modular structure, enabling smoother integration of upcoming features.
```
## Meeting 11 (2025-12-20)
```
Attendance: Jessica Beauchemin, Mohamed Saidi, Sadee Mohammad Shadman, Yassine Ibhir, Zeiad Badawy, Beaudelaire Tsoungui Nzodoumkouo, Abdelmalek Mouhamou, Omar Hammodan, Anh Thien Nguyen
Absent: Miskat Mahmud, Syed Ayaan Jilani
Note taker: Anh Thien Nguyen
Notes:
- Discussion about Typescript and JavaScript 
- Current issues with Time Line: need to pull from the backend, Timeline setup page does not work properly
- Reset password functionality
- Other low priority tasks will be discussed later
- Get Users for testing the product
- Features 2,3
- Bugs

Action items:
- Decide to change to TS for only some necessary file
- Need to work on Timeline file: pull from the backend
- Work on Timeline setup page
- Work on fixing reset password
- Get users to try on Discord, Reddit, friends, family
- Features 2,3: divide team to complete primarily core functionalities
- Fixing bugs
```
## Meeting 12 (2025-12-27)

```
Attendance: Jessica Beauchemin, Mohamed Saidi, Sadee Mohammad Shadman, Yassine Ibhir, Zeiad Badawy, Beaudelaire Tsoungui Nzodoumkouo, Abdelmalek Mouhamou, Omar Hammodan, Anh Thien Nguyen
Absent: Miskat Mahmud, Syed Ayaan Jilani
Note taker: Beaudelaire Tsoungui Nzodoumkouo

Notes:
- Discussion regarding the upcoming meeting on the 8th to review Feature 2 and Feature 3
- Jessica noted that a technical representative more involved in development should attend to discuss these features
- Request for all team members to contribute to Sprint 5 and Sprint 6 release notes, specifically adding summaries or retrospectives
- Technical discussion on handling degree "options" (e.g., Option A vs. Option B in Building Engineering) within the same course pool
- Decision to implement separate course pools for each option to simplify backend logic
- The frontend will require a prompt/filter so users can select their specific degree option
- Strategy for Timeline data: Focus on storing raw data in the database first before finalizing the result structure and logic
- Mention of a missing course pool for Computer Engineering that needs to be added
- Status update on Co-requisite and Pre-requisite work; code is written but not yet pushed to the main branch

Action items:
- All members: Add contributions to Sprint 5 and Sprint 6 release notes
- Omar: Push ECP (Extended Credit Program) code to the main branch by Monday evening to support the audit feature
- Omar: Add Computer Science degree data and fix the missing Computer Engineering pool
- Jessica: Complete integration tests once the Pre-requisite/Co-requisite changes are pushed
- Abdelmalek & Yassine: Coordinate on the database storage structure for Timeline data
- Mohamed: Confirm which knowledgeable developers can attend the meeting on the 8th
```
## Meeting 13 (2026-01-03)

```
Attendance: Jessica Beauchemin, Mohamed Saidi, Sadee Mohammad Shadman, Yassine Ibhir, Zeiad Badawy, Beaudelaire Tsoungui Nzodoumkouo, Abdelmalek Mouhamou, Omar Hammodan, Anh Thien Nguyen
Absent: Miskat Mahmud, Syed Ayaan Jilani
Note taker: Sadee Mohammad Shadman 

Notes:
- Discussion regarding the plan for the upcoming two sprints, how to attend the deadlines and ensure all assigned tasks are understood by all assignees
- Strategy for ensuring current features have been finalized to give enough time for usability testing data
- Finalizing timeline page and some minor details and polishes
- Update on current features' progress
- Some points raised regarding scrapers, some suggestions added
- Planning for the meeting with the professor, what to discuss and what points to raise

Action items:
- Finish assigned tasks for Sprint 7, especially finalizing the current feature developments
- Finalize the timeline page and deploy to staging for production
- Push at least an initial version for the features during Sprint 7 to be able to run them, fund bugs, test it fully and deploy to staging
- Raise points to the professor regarding getting users to test released features, giving an update/demoing regarding the features on hand and features yet to be complete
- Potentially sending an email to Gina Cody advisors regarding using our app and using the feedback feature to send us a feedback
```
## Meeting 18 (2026-02-07)

```
Attendance:,, Sadee Mohammad Shadman, Yassine Ibhir, Zeiad Badawy, Beaudelaire Tsoungui Nzodoumkouo, Omar Hammodan, Anh Thien Nguyen, Syed Ayaan Jilani, Mohamed Saidi
Absent: Jessica Beauchemin, Miskat Mahmud, Abdelmalek Mouhamou
Note taker: Anh Thien Nguyen

Notes:
- Reviewing current PR
- The goal of this week is to fix bugs based on users feedback
- Prioritize list of bugs that are needed to fix first
- Fetching data for course schedule

Action items:
- Most of PR is reviewed, need to review the new design of homepage
- Fix bugs in Degree Audit feature
- Need to fix fetching course schedule
```
# Iteration 7
# Iteration 8
# Iteration 9
# Iteration 10
# Iteration 11
# Iteration 12
# Iteration 13