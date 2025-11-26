```mermaid

flowchart LR
    A[Leads / Opportunities] --> B[Qualify Lead]
    B --> C{Convert to Opportunity?}
    C -- Yes --> D[Opportunity in Pipeline]
    C -- No --> E[Archive/Discard]
    D --> F[Schedule Activities - Call/Meeting/Email]
    F --> D
    D --> G[Pipeline Stages]
    G --> H[Won]
    G --> I[Lost]
    H --> J[Create Customer]
    G --> J
    D --> J
    J --> K[Sales / Invoicing Process]
    A -.-> L[Existing Contacts/Customers]
    J -.-> L