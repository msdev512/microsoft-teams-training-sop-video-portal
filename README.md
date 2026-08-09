# Microsoft Teams Training & SOP Video Portal

<!-- Add assets/project-thumbnail.png and remove these comment markers.
<p align="center"><img src="assets/project-thumbnail.png" alt="Microsoft Teams Training and SOP Video Portal" width="900"></p>
-->

A centralized Microsoft Teams portal for delivering SOP videos, role-based learning content and operational guidance directly inside employees' daily workspace.

> **Portfolio notice:** This sanitized case study excludes client names, tenant details, employee identities, private training content and production configuration.

## Business Challenge

Operational knowledge is often scattered across folders, messages and informal demonstrations. Employees—especially low-technical users—need a simple way to find approved training material before starting tasks, activities or meetings.

## Solution Overview

The portal organizes training and SOP videos by department, role, activity and topic. Users access content inside Teams, while authorized content owners maintain resources through SharePoint. Supporting automation can notify users about new or updated material and generate branded reference documents.

```mermaid
flowchart TD
    A[Content owner publishes SOP] --> B[SharePoint content library]
    B --> C[Teams training portal]
    C --> D[Employee selects role or activity]
    D --> E[Watch approved training]
    E --> F[Open related guide or resource]
    B --> G[Power Automate update notification]
```

## Key Capabilities

- Training access within Microsoft Teams
- SOP video library organized by role and activity
- Department and category navigation
- Search and filtering for quick discovery
- Supporting documents and branded reference material
- Controlled content publishing and maintenance
- New-content and update notifications
- Low-friction experience for non-technical users
- Extensible completion and acknowledgment tracking

## Technology Stack

- Microsoft Teams
- SharePoint Online
- Microsoft Lists
- Power Automate
- Microsoft Stream on SharePoint
- Microsoft 365 permissions and identity

## Screenshots

Add sanitized images to `assets`, then remove the comments below.

<!--
![Training portal home](assets/portal-home.png)
![SOP video library](assets/video-library.png)
![Activity training view](assets/activity-view.png)
![Teams portal experience](assets/teams-experience.png)
-->

## Repository Structure

```text
├── README.md
├── NOTICE.md
├── docs/
│   ├── architecture.md
│   ├── deployment-guide.md
│   └── security-and-governance.md
├── samples/content-model.md
└── assets/README.md
```

## Business Benefits

- Improves access to approved operational knowledge
- Reduces repeated one-to-one training
- Supports consistent process execution
- Makes content updates available from one controlled source
- Keeps training inside the familiar Teams environment

## Customization Options

Completion tracking, quizzes, acknowledgments, certificates, multilingual content, Power BI analytics, approvals, AI search or role-based learning paths can be added.

## Documentation

- [Architecture](docs/architecture.md)
- [Deployment guide](docs/deployment-guide.md)
- [Security and governance](docs/security-and-governance.md)
- [Sample content model](samples/content-model.md)

## Implementation Note

Production deployment requires configuration for the target tenant, audience, content ownership, permissions, retention, licensing and Teams governance standards.

