# Architecture

```mermaid
flowchart TB
    subgraph apps [Applications]
        Mobile[Mobile PWA]
        Admin[Admin Dashboard]
    end
    subgraph backend [Supabase]
        Auth[Auth]
        DB[(PostgreSQL)]
        Storage[Storage]
        Realtime[Realtime]
    end
    subgraph payments [Payments]
        Stripe[Stripe]
    end
    subgraph door [Door Check-in]
        QR[QR HMAC Check-in]
    end
    Mobile --> Auth
    Mobile --> DB
    Mobile --> Stripe
    Admin --> DB
    Admin --> Storage
    Mobile --> Realtime
    Mobile --> QR
```

## Packages

| Package | Purpose |
|---------|---------|
| @hof/mobile | Member-facing PWA |
| @hof/admin | Staff admin dashboard |
| @hof/ui | Shared UI components |
| @hof/realtime | Realtime subscriptions |
| @hof/door-checkin | Venue entry validation |
