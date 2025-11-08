# Deployment Plan and Infrastructure

## Deployment Plan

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
