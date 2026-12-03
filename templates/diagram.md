# Diagram: <system name>

## Context
```mermaid
flowchart LR
  User([User]) -->|requests| System[System]
  System -->|calls| External[(External service)]
```

## Container
```mermaid
flowchart LR
  Client -->|HTTPS| API[API]
  API -->|events| Queue[(Queue)]
  Queue -->|consume| Worker[Worker]
  Worker -->|SQL| DB[(Database)]
```

Rules: label every arrow with what flows; one diagram per level; no more than 10 nodes per diagram.
