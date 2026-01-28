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

## 3. Deployment

For production deployment with SSL/HTTPS support, follow these additional steps:

### Prerequisites for Production

- A domain name pointing to your server
- Docker and Docker Compose installed on your production server

### Production Setup Instructions

1. **Download `docker-compose.prd.yml`, `frontend.env.example`, `backend.env.example`, `mongo.env.example` and `traefik/dynamic.yml`**

2. **Configure Environment Variables**:
   - **Rename `docker.env.example` to `.env` and replace yourdomain.com with your actual domain name:**
     ```bash
     mv docker.env.example .env
     ```
   - **Create a `secrets` folder and a `traefik/certs` folder**
     ```bash
     mkdir ./secrets
     mkdir ./traefik
     mkdir ./traefik/certs
     ```
   - **Move `frontend.env.example`, `backend.env.example` and `mongo.env.example` inside the secrets folder and replace placeholders with actual values for each:**
     ```bash
     mv frontend.env.example ./secrets/frontend.env
     mv backend.env.example ./secrets/backend.env
     mv mongo.env.example ./secrets/mongo.env
     ```
   - **Move `dynamic.yml` downloaded earlier to the traefik folder.**
     ```bash
     mv dynamic.yml traefik/dynamic.yml
     ```
   - **Either use your own certs or use Cloudflare origin certs and put both inside `traefik/certs` folder. Name them `origin.key` and `origin.pem`**
   - **Final folder structure:**
     ```bash
     root-folder
     ├── traefik
     │   ├── dynamic.yml
     │   └── certs
     │       └── origin.key
     │       └── origin.pem
     ├── secrets
     │   ├── backend.env
     │   ├── frontend.env
     │   └── mongo.env
     ├── .env
     └── docker-compose.prd.yml
     ```

3. **Deploy the application**:
   Run the production deployment command:

   ```bash
   docker compose -f docker-compose.prd.yml up -d
   ```

   This will:
   - Build and start all services in detached mode
   - Set up the reverse proxy with SSL termination

4. **Verify deployment**:
   - Your application should be accessible at `https://yourdomain.com`

**Production Notes:**
- Ensure your domain's DNS A record points to your server's IP address
- Allow port 443 (HTTPS) through your firewall
- Monitor logs with `docker compose logs -f` if needed


## 4. Release 
### Release Plan
In order to maintain the consistent progress, collect regular feedback from team members and most importantly stakeholder and users. TrackMyDegree's release plan is a combination of iterative small release at the end of every sprint (2 weeks) and end of term releases. 

At the end of every sprint, a new version of the project is deployed in staging, in which team members and stakeholder is able to access and early provide feedback. During these releases, team members can perform throughout testing, integration testing, bug fixings to validate the functionality of features, product's stability, end to end testing. This ensure that the project perform as expected.

In addition, TracKMyDegree also has end of term releases which is correspondent to the Capstone project schedule. In these release, a version, which combine new features, improvements, are deployed in production. This provides the accessibility of the project to users: Concordia's ENCS students to experience and provide feedback. 

### Release 1 – Public Launch
**Scope:**
Deploy the application to the public for use by Concordia students and advisors.

**Objectives:**
- Deploy a version with the same user interface.
- Deliver improved performance and stability.
- Implement **Feature 1:** Manual unofficial audit performed by students.

---


#### Release 2 – Public launch
**Scope:**
Deploy the application to the public for use by Concordia students and advisors. [TrackMyDegree](https://trackmydegree.ca/)

**Objectives:**
- Deploy a version with some UI improvements in user profile, timeline.
- Deliver improved performance and stability.
- Implement **Feature 2:** Unofficial degree audit, **save timeline** to keep track of changes, **improve data scraper** to provide accurate degree information
---
### Future Releases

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
