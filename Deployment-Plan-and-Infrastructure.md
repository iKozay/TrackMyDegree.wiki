# Deployment Plan and Infrastructure

## 1. Overview
This section indicates TrackMyDegree's deployment plan, deployment steps and the release plan for getting users feedback and testing new features.

TrackMyDegree system is containerized using **Docker container**, which ensure that components - frontend, backend, database are built and work together consistently on different operating systems. Therefore, facilitating the development process, as well as testing and deployment continuously of the project.


## 2. Deployment Plan
The project's services such as frontend, backend, database are containerized deployed and deployed in different environment:
1. Staging: Environment where internal team and stakeholder can early validate the new features, as well as testing new components, funtionalities.
2. Prod: A production environment where stable versions of TrackMyDegree are released for users

### Deployment Services
| Service | Port | Responsibility |
|----------|----------|----------|
| Backend    | 8000     | Provide API endpoints, api docs     |
| Frontend    | 5137     | Provide services for client-side     |
| MongoDB    | 27017     | Data storage, scraper data     |
| Redis    | 6379     | Caching     |


### Release 1 – Public Launch
**Scope:**
Deploy the application to the public for use by Concordia students and advisors.

**Objectives:**
- Deploy a version with the same user interface.
- Deliver improved performance and stability.
- Implement **Feature 1:** Manual unofficial audit performed by students.

---

### Future Releases

#### Release 2 – TBD
Details will be determined based on feedback from Release 1 and user testing. Implement other features.

#### Release 3 – TBD
Long-term enhancements, new features, and performance improvements to be defined as part of the project roadmap.

---

## Infrastructure

### Environment Overview
The system is deployed across two main environments:

| Environment | Purpose | Hosting | Description |
|--------------|----------|----------|--------------|
| **Staging** | Testing & Demos | OVHCloud VPS | Always running the latest version. Used for feature testing, stakeholder demos, and user acceptance testing. |
| **Production** | Public Access | Concordia Server | Stable version used by students and advisors. Receives updates only after thorough testing in staging. |

---

### Additional Notes
- Both environments share the same frontend UI to ensure a consistent experience.
- Data isolation is maintained between staging and production.
