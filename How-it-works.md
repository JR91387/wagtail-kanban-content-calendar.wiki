# How it works

```mermaid
flowchart LR
    new([New idea]) --> idea[Idea]
    idea --> next[Up next] --> write[Writing]
    write --> review[Reviewing]
    review -->|approved| ready[Ready to publish]
    review -.->|changes requested| write
    ready -->|go-live time, or Publish now| live[Published]
    live -.->|unpublish| write
    idea & next & write & review & ready -.->|cancel| cancelled[Cancelled]
```

Most of the stage comes from Wagtail's own state. The add-on stores only what Wagtail has no field for.

| Stage | Where the stage comes from |
|---|---|
| Published | The page is live |
| Reviewing | A Wagtail workflow is in progress (or a plain stage, if you turn workflows off) |
| Ready to publish | A revision is scheduled (or approved and waiting for a date) |
| Idea, Up next, Writing, Cancelled | The add-on's own table, one row per page; your page models are never changed |

## The moving parts

```mermaid
flowchart TB
    subgraph admin[Wagtail admin]
        menu[Sidebar: Content planner] --> board[Board] & cal[Calendar]
        editor[Page editor: header tag, Publish menu]
        dash[Dashboard panel]
    end
    board & cal & editor & dash --> rules[Stage rules]
    rules -->|Wagtail actions| wagtail[(Wagtail pages,<br/>revisions, workflows)]
    rules -->|own state| entry[(Planner entry<br/>per page)]
```

## One site, or all of them

```mermaid
flowchart LR
    picker{Site picker} -->|site A| a[Board and calendar for site A<br/>site A's settings]
    picker -->|site B| b[Board and calendar for site B<br/>site B's settings]
    picker -->|All sites| all[Every site you can edit<br/>each card tagged with its site]
```
