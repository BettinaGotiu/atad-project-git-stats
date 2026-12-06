# M2 architecture

The service listens on port 8080. A GET request to /stats selects a checkout under the configured root. The handler resolves a revision, the Git reader streams commit and file records, and the counter applies the requested filters and identity rules. The handler returns sorted statistics as JSON or plain text.

The counter keeps totals per contributor, UTC period and path for the life of a request. Startup alias rules and the job store live in process memory. The store supports ID allocation and cancellation, and reset clears its entries. A restart clears runtime state.

## Three decisions

1. One streamed Git log avoids launching a diff process for each commit.
2. Both merge policies skip merge diffs so integrating a branch cannot duplicate its line churn. The count policy still records the merge as an activity event.
3. The Git reader and the counter are separate packages so small fixtures can test aggregation without walking a large repository.

## Work still due

Public GitHub URL reads, the HTTP routes for saved analyses and editable identity rules, and the timed Prettier benchmark are the next milestones.
