
# E-Voting System — Digital Election & Voting Management Platform

<p align="center">
  <img src="https://img.shields.io/badge/Project-Digital%20Voting%20Platform-174A7E?style=for-the-badge" alt="Project type" />
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Firebase-Authentication%20%7C%20Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Bootstrap-Responsive%20UI-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
</p>

<p align="center">
  <strong>A web-based voting application demonstrating voter registration, candidate management, election participation and administrative result monitoring.</strong>
</p>

<p align="center">
  <a href="https://votewithjeffery.netlify.app/">Live Demo</a> •
  <a href="https://github.com/FaymusMike/e-voting-system">Source Code</a> •
  <a href="https://www.linkedin.com/in/michael-adedeji-fayoyiwa/">Connect with the Developer</a>
</p>

---

## Overview

The E-Voting System is a web application prototype developed to explore the digitisation of election participation and voting administration.

The project demonstrates how a browser-based platform can support voter account creation, authentication, candidate presentation, voting interactions and administrative monitoring.

It provides separate experiences for voters and administrators, with Firebase services used to manage user authentication and election-related records.

The application is structured around a straightforward objective: make the process of participating in a digital election easier to navigate while providing administrators with tools to manage candidates and monitor voting activity.

This repository represents the existing E-Voting System project and its current implementation.

> **Important:** This is a demonstration prototype. It is not certified, independently audited or suitable for conducting official, public or legally binding elections.

## The Problem It Explores

Manual election processes can involve paper-based registration, physical ballot handling, manual counting and separate administrative record-keeping.

A digital voting platform can explore ways to organise these activities through a centralised interface.

This project demonstrates several of the workflows involved:

- Voter account registration and authentication.
- Separation of voter and administrator experiences.
- Candidate information management.
- Digital vote submission.
- Voter participation tracking.
- Election result monitoring.
- Administrative oversight.

The prototype provides a foundation for exploring digital election workflows, while highlighting the additional engineering requirements necessary for trustworthy electronic voting.

## Core Features

### 1. Voter Registration

The application provides a voter registration workflow that creates user accounts through Firebase Authentication.

Voter information is stored in Firestore and associated with the authenticated user's account.

The registration record includes identity and voting-status information such as:

- Full name.
- Voter identification information.
- User role.
- Voting status.
- Associated biometric-related fields.

### 2. User Authentication & Role Management

The application distinguishes between administrator and voter accounts.

The authentication module supports:

- Account registration.
- Login.
- Logout.
- Authentication state monitoring.
- Retrieval of voter records.
- Role-aware redirection.
- Prevention of administrator access to the voter voting page.

### 3. Candidate Management

The administrative dashboard includes candidate management functionality.

Administrators can work with candidate information such as:

- Candidate name.
- Political party.
- Position being contested.
- Candidate photograph.
- Description.

Candidate records are retrieved from Firestore and presented to voters through the voting interface.

### 4. Digital Voting Interface

The voter interface dynamically displays available candidates.

A voter can select a candidate and proceed through the confirmation workflow.

The current implementation uses Firestore records to maintain candidate voting information and voter participation status.

### 5. Voting Verification Interface

The voting workflow includes camera-based face capture and a separate biometric verification step.

These elements demonstrate how additional verification stages could be incorporated into a voting process.

**Implementation limitation:** The current face and biometric verification routines simulate successful verification after a delay. They do not perform genuine facial identity matching or hardware biometric authentication.

They must not be treated as effective identity verification or fraud prevention.

### 6. Administrative Dashboard

The administrative dashboard provides an overview of election activity, including:

- Total registered voters.
- Votes cast.
- Remaining voters.
- Number of candidates.
- Candidate management.
- Voter management.
- Election results.
- Results visualisation.

Chart.js is used to support graphical presentation of results.

### 7. Firestore-Based Data Management

Firebase services are used for authentication and storage of election-related information.

The current implementation uses records for:

- Voters.
- Candidates.
- Votes.

The application also tracks whether a voter has already voted.

## How the Application Works

```mermaid
flowchart TD
    A([Application Entry]) --> B{User Account}
    B -->|Voter| C[Voter Login]
    B -->|Administrator| D[Administrator Login]
    C --> E[Retrieve Voter Record]
    E --> F[Display Candidates]
    F --> G[Select Candidate]
    G --> H[Open Verification Workflow]
    H --> I[Face Capture Demonstration]
    I --> J[Biometric Verification Demonstration]
    J --> K[Confirm Vote]
    K --> L[Record Vote in Firestore]
    L --> M[Update Voter Status]
    D --> N[Admin Dashboard]
    N --> O[Manage Candidates]
    N --> P[Manage Voters]
    N --> Q[Monitor Election Results]
    M --> R([End])
    O --> R
    P --> R
    Q --> R
```

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and application screens |
| CSS3 | Custom interface styling |
| JavaScript ES Modules | Authentication, voting and application logic |
| Bootstrap | Responsive layouts and interface components |
| Font Awesome | Interface icons |
| Firebase Authentication | User account management |
| Cloud Firestore | Voter, candidate and vote records |
| Chart.js | Election result visualisation |
| Browser MediaDevices API | Camera access in the verification demonstration |
| Netlify | Static application hosting |

## Project Structure

```text
e-voting-system/
│
├── index.html
│
├── assets/
│   └── css/
│       └── styles.css
│
├── js/
│   ├── auth.js
│   ├── biometric.js
│   ├── biometric-simple.js
│   ├── face.js
│   ├── face-simple.js
│   ├── firebase-config.js
│   ├── image-upload.js
│   └── vote.js
│
├── pages/
│   ├── admin-register.html
│   ├── admin.html
│   ├── login.html
│   ├── register.html
│   └── vote.html
│
└── models/
    └── Face recognition model files
```

## Typical User Journey

### Voter

1. Open the application.
2. Register a voter account.
3. Sign in using the registered account.
4. Access the voter interface.
5. View the available candidates.
6. Select a preferred candidate.
7. Proceed through the demonstration verification interface.
8. Confirm the voting action.
9. Receive a voting confirmation message.

### Administrator

1. Access the administrator account.
2. Open the administrative dashboard.
3. Review election activity.
4. Add or manage candidate records.
5. Review registered voters.
6. Monitor recorded votes and election results.

## Local Installation

### Requirements

- A modern web browser.
- Git.
- A Firebase project.
- Firebase Authentication and Firestore configured.
- A local development server.

### Clone the repository

```bash
git clone https://github.com/FaymusMike/e-voting-system.git
```

### Enter the project directory

```bash
cd e-voting-system
```

### Configure Firebase

Configure the Firebase project used by the application.

Update the Firebase configuration in:

```text
js/firebase-config.js
```

Use your own Firebase project and ensure that the Authentication providers and Firestore database are properly configured.

Do not put private service-account credentials or privileged secrets in browser-side JavaScript.

### Start a local server

```bash
python -m http.server 8000
```

Open:

```text
http://localhost:8000
```

The application should be served over a local server rather than opened directly as a file.

## Security, Integrity & Production Readiness

Electronic voting requires a much higher standard of security and reliability than a conventional web application.

This implementation is a learning and demonstration prototype. The following issues must be addressed before any real election use:

### Voting integrity

- Vote submission should use an atomic, server-controlled transaction.
- Candidate totals and voter participation records should not be independently modifiable by an untrusted browser.
- Duplicate voting prevention must be enforced by trusted backend logic and database rules.
- Vote records should be designed to prevent unauthorised alteration or deletion.
- The system needs a reliable way to reconcile individual ballots with published results without exposing voter choices.

### Authentication and authorization

- Firebase Authentication alone does not establish election eligibility.
- Administrator permissions must be enforced using trusted backend authorization.
- Firestore security rules require independent review and testing.
- Administrative actions should be recorded in a tamper-resistant audit system.

### Biometric verification

The face and biometric verification steps in the current implementation are simulated. They should not be represented as working biometric authentication.

A production implementation would require genuine identity matching, secure device integration where applicable, anti-spoofing controls, consent management and privacy safeguards.

### Election transparency

A trustworthy election platform would also require:

- Independent security assessment.
- Election-specific configuration and lifecycle controls.
- Secure ballot handling.
- Independent result verification.
- Comprehensive audit trails.
- Availability and recovery planning.
- Accessibility and usability testing.
- Legal and regulatory review.

## Potential Future Development

The project provides a foundation for further development in areas such as:

- Server-side voting transactions.
- Stronger voter eligibility validation.
- Secure election lifecycle management.
- Improved administrator permission management.
- Auditable election activity.
- Independently verifiable election results.
- Stronger identity verification.
- Accessibility improvements.
- Improved reporting and data export.
- Automated security and integration testing.

## Project Ownership & Collaboration

The E-Voting System is an independently developed software project by **Michael Adedeji Fayoyiwa**.

The repository is publicly available for professional demonstration and technical review. Public visibility does not automatically grant permission to reuse, redistribute, rebrand or commercially deploy the source code.

I welcome opportunities to contribute to further development, improve the architecture, implement additional election workflows or collaborate with organisations exploring digital voting solutions.

For permission to reuse or adapt this project, or to discuss collaboration and custom development, please contact the developer.

Where reuse is authorised, appropriate attribution to the original developer is appreciated.

## About the Developer

**Michael Adedeji Fayoyiwa**  
Frontend Software Engineer | React.js & JavaScript | AI-Integrated & Security-Focused Web Applications

- GitHub: https://github.com/FaymusMike
- LinkedIn: https://www.linkedin.com/in/michael-adedeji-fayoyiwa/
- Email: fayosmichael@gmail.com

---

<p align="center">
  <strong>Building digital workflows that explore accessibility, accountability and practical software solutions.</strong>
</p>
