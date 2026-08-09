# Solution Architecture

| Component | Responsibility |
|---|---|
| Microsoft Teams | Employee-facing access point |
| SharePoint site | Hosts portal pages, metadata and supporting content |
| Stream on SharePoint | Stores and streams approved videos |
| Microsoft Lists | Stores categories, activities and optional progress data |
| Power Automate | Supports publishing and update notifications |

```mermaid
flowchart TD
    A[SharePoint and Stream] --> B[Teams portal]
    C[Content metadata] --> B
    B --> D[Employees]
    A --> E[Power Automate]
    E --> F[Teams or Outlook notification]
```

Use audience targeting and underlying SharePoint permissions for appropriate content access. Navigation should remain simple enough for low-technical users.

