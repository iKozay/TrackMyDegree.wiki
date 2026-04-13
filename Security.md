# TrackMyDegree Security Plan

**Last Updated:** 2026-04-12

## Overview
The security of **TrackMyDegree** is a top priority. This document outlines our strategies to protect user data and maintain system integrity.

## 1. Data Protection
- **Encryption in Transit:** All data is encrypted in transit using HTTPS.  
- **Password Security:** Sensitive information such as passwords is securely hashed with salts.  
- **Access Controls:** Strict access controls are enforced. Certain frontend pages and backend routes are restricted to **admin-only access**, while others are accessible to both admins and users based on authorization rules.  
- **Data Limitation:** The application only stores data necessary for its core functionality and avoids unnecessary data collection.  

## 2. Authentication & Authorization
- **Secure Logins:** Users authenticate using email and password.  
- **Session Management:** Active sessions use secure tokens with expiration policies.  
- **Authorization:** Role-based access ensures proper separation between admin and user privileges.  

## 3. Network and Application Security
- **DDoS Protection:** Traffic is protected using Cloudflare to mitigate distributed denial-of-service (DDoS) attacks.  
- **Vulnerability Scanning:** Automated security scanning is performed daily using CodeQL and Snyk to detect vulnerabilities in both code and dependencies.  
- **Input Validation:** All user inputs are validated to prevent common attacks such as injection and malformed requests.  

## 4. Monitoring and Incident Response
- **Error Monitoring:** Sentry is used for real-time error tracking and monitoring.  
- **Incident Handling:** Detected issues are investigated and addressed promptly to maintain system reliability and security.  

---

**For questions or security concerns, contact:**  
**Email:** admin@trackmydegree.ca  

© 2025 TrackMyDegree