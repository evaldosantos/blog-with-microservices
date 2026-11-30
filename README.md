# Blog with microservices

A small blog (posts and comments) split into independent Node.js/Express services that talk only through events. It is a hands-on study of event-driven architecture: each service owns its data, publishes what happened, and reacts to what others publish.

```
             ┌──────────── React client ────────────┐
             │ create post     add comment   list   │
             ▼                 ▼               ▼
        posts :4000      comments :4001    query :4002
             │                 │               ▲
             └──────┐   ┌──────┘               │
                    ▼   ▼                      │
                 event bus :4005 ──────────────┤
                    ▲   │                      │
                    │   ▼                      │
                moderation :4003 ──────────────┘
```

| Service | Port | Responsibility |
| --- | --- | --- |
| `posts` | 4000 | Creates posts and emits `PostCreated` |
| `comments` | 4001 | Creates comments as `pending`, emits `CommentCreated`; on `CommentModerated` stores the status and emits `CommentUpdated` |
| `query` | 4002 | Read model: builds posts with their comments from events, so the client lists everything with one request |
| `moderation` | 4003 | Approves or rejects each new comment and emits `CommentModerated` |
| `event-bus` | 4005 | Receives every event and forwards it to all services |
| `client` | 3000 | React app to create posts, comment and list |

## Design notes

- **No service calls another directly.** They only post to the event bus, so `query` keeps answering even if `posts` or `comments` is down.
- **CQRS-style read model.** Writes go to `posts` and `comments`; reads come from `query`, which joins the data in advance.
- **Moderation is asynchronous.** A comment shows as "awaiting moderation" until the moderation event arrives. The rule is a placeholder (comments containing "orange" are rejected).
- **Known limits, on purpose for a study project:** data lives in memory, and the bus does not store events, so a service that restarts misses what happened while it was down. A natural next step is an event store the bus can replay to services that come back online.

## Run it

Each folder is its own Node project. In six terminals:

```bash
cd posts && npm install && npm start
cd comments && npm install && npm start
cd query && npm install && npm start
cd moderation && npm install && npm start
cd event-bus && npm install && npm start
cd client && npm install && npm start
```

Then open http://localhost:3000.
