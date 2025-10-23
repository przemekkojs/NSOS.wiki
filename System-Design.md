```mermaid
graph TB
    WEB[Web Client]
    API[API Gateway]
    Core[Core Services]
    ML[ML Service]
    %% or timescale or think of parittioning
    DB[(SQL DB)] 
    Auth[OAuth Provider / SSO]
    %% use 80/20 rule
    Cache[Caching layer]
    Notif[Notifications<br/>Email/SMS]

    WEB --> |HTTPS/WSS| API
    API --> Auth & Core & Cache

    Cache -.-> |Cache Miss| DB
    Core --> DB & Notif & ML
```