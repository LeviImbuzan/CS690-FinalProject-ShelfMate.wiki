## Future UC1: Implement Static Application Security Testing (SAST)  
**Purpose**: Scan the source code for security vulnerabilities during the build process.  
**User**: Developers and security teams  
**Description**:  
Integrate a Static Application Security Testing (SAST) tool into the continuous integration pipeline.  
- The tool scans the source code for potential vulnerabilities (e.g., SQL injection, cross-site scripting).
- Alerts are sounded if vulnerabilities are found, and the build will not pass if critical vulnerabilities remain.
- Issues can be fixed before deployment to production.  

### Functional Requirements:
- [**FFR1**: **SAST Integration**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/31) – The application must automatically trigger the SAST tool during the build process.
- [**FFR2**: **Security Alerts**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/32) – The system should generate alerts for any critical or high vulnerabilities detected in the source code.
  
### Non-Functional Requirement:
- [**FNFR1**: **Response Time**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/33) – Vulnerability scan results should be available within 5 minutes of build completion.

---

## Future UC2: Implement Dynamic Application Security Testing (DAST)  
**Purpose**: Scan the running application for security vulnerabilities during testing or staging environments.  
**User**: QA and security teams  
**Description**:  
A Dynamic Application Security Testing (DAST) tool is integrated into the staging environment.  
- The DAST tool simulates attacks on the live application to identify runtime vulnerabilities (e.g., XSS, CSRF).
- When vulnerabilities are found, they are reported to the security team for resolution before the app is deployed to production.  
- The tool performs regular scans to ensure security during the lifecycle.  

### Functional Requirements:
- [**FFR3**: **DAST Integration**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/34) – The DAST tool must be executed automatically when the application is deployed to staging.
- [**FFR4**: **Vulnerability Reports**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/35) – The system should generate a report with identified vulnerabilities and their severity levels.
  
### Non-Functional Requirement:
- [**FNFR2**: **Scan Frequency**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/36) – DAST scans should be run at least once a week and before each production release.

---

## Future UC3: Implement Software Composition Analysis (SCA)  
**Purpose**: Continuously monitor third-party dependencies for known security vulnerabilities.  
**User**: Developers and security teams  
**Description**:  
A Software Composition Analysis (SCA) tool is used to monitor all third-party libraries and dependencies.  
- The tool checks for known vulnerabilities in dependencies, such as outdated packages or insecure versions.
- Alerts are sent in real-time about any security issues in the dependencies used by the application.
- Critical vulnerabilities will prevent merging or deployment until resolved.  

### Functional Requirements:
- [**FFR5**: **SCA Integration**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/37) – The SCA tool must automatically scan dependencies during the build process and on each pull request.
- [**FFR6**: **Real-Time Alerts**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/38) – The system should notify developers immediately about vulnerabilities found in third-party libraries.
  
### Non-Functional Requirement:
- [**FNFR3**: **Scalability**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/39) – The SCA tool must handle up to 100 dependencies without performance degradation, providing results within 3 minutes.
