# Deployment Plan and Infrastructure

## 1. Overview
This section indicates TrackMyDegree's deployment plan, deployment steps and the release plan for getting users feedback and testing new features.

TrackMyDegree system is containerized using **Docker container**, which ensure that components - frontend, backend, database are built and work together consistently on different operating systems. Therefore, facilitating the development process, as well as testing and deployment continuously of the project.


## 2. Deployment Services
| Service | Port | Responsibility |
|----------|----------|----------|
| Backend    | 8000     | Provide API endpoints, api docs     |
| Frontend    | 5137     | Provide services for client-side     |
| MongoDB    | 27017     | Data storage, scraper data     |
| Redis    | 6379     | Caching     |

Also see the [architecture diagram](https://github.com/iKozay/TrackMyDegree/wiki/Architecture#overall-architecture).

## 3. Deployment
See [README](https://github.com/iKozay/TrackMyDegree?tab=readme-ov-file#deployment) for instructions.

## 4. Release 
### Release Plan
In order to maintain the consistent progress, collect regular feedback from team members and most importantly stakeholder and users. TrackMyDegree's release plan is a combination of iterative small release at the end of every sprint (2 weeks) and end of term releases. 

At the end of every sprint, a new version of the project is deployed in staging, in which team members and stakeholder is able to access and early provide feedback. During these releases, team members can perform throughout testing, integration testing, bug fixings to validate the functionality of features, product's stability, end to end testing. This ensure that the project perform as expected.

In addition, TracKMyDegree also has end of term releases which is correspondent to the Capstone project schedule. In these release, a version, which combine new features, improvements, are deployed in production. This provides the accessibility of the project to users: Concordia's ENCS students to experience and provide feedback. 

### Release 1
**Scope:**
Deploy the application to the public for use by Concordia students and advisors.

**Objectives:**
- Deploy a version with the same user interface.
- Deliver improved performance and stability.
- Implement **Feature 1:** Manual unofficial audit performed by students.

---


### Release 2
**Scope:**
Deploy the application to the public for use by Concordia students and advisors. [TrackMyDegree](https://trackmydegree.ca/)

**Objectives:**
- Deploy a version with some UI improvements in user profile, timeline.
- Deliver improved performance and stability.
- Implement **Feature 2:** Unofficial degree audit, **save timeline** to keep track of changes, **improve data scraper** to provide accurate degree information
- Implement **Feature 3:** Co-op Compliant Course Sequence to validate if the timeline sequence follows all Co-op rules.
---

### Release 3
**Scope:**
Deploy the application to the public for use by Concordia students and advisors. [TrackMyDegree](https://trackmydegree.ca/)

**Objectives:**
- Addressed all user and stakeholder feedback.
- Fix bugs and address all vulnerabilities
- Deliver improved performance and stability.
- Implement **Feature 4:** Class Schedule Builder
---

---

## Infrastructure

### Environment Overview
The system is deployed across two main environments:

| Environment | Purpose | Hosting | Description |
|--------------|----------|----------|--------------|
| **Staging** | Testing & Demos | OVHCloud VPS | Always running the latest version. Used for feature testing, stakeholder demos, and user acceptance testing. |
| **Production** | Public Access | OVHCloud VPS | Stable version used by students and advisors. Receives updates only after thorough testing in staging. |

The plan is to move the production deployment to a Concordia-owned server at the end of the project.

---

### Additional Notes
- Both environments share the same frontend UI to ensure a consistent experience.
- Data isolation is maintained between staging and production.
