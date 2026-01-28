# Feature Flag Lifecycle

This page explains the **state machine of feature flags** in the system and how flags transition from creation to runtime activation. The focus is on **what happens to a flag**, not who approves it or why.

## Overview

A feature flag progresses through four main states:


### State Descriptions

- **Submitted**  
  - Initial state when a new flag is defined.
  - Captures the feature intent, description, scope, and rollout strategy.

- **Pending Approval**  
  - Flag is ready for governance review.
  - System can attach advisory signals (AI risk score), but no decisions are enforced automatically.

- **Approved / Rejected**  
  - Outcome of the review process.
  - Approval does not automatically toggle the feature.
  - Rejection may require resubmission with more context or risk mitigation.

- **Active / Inactive**  
  - Controls runtime behavior in the application.
  - Active flags are evaluated by application code at runtime.
  - Rollout percentage determines fraction of users exposed.

### Rollout Percentage

- Each flag can define a rollout percentage (e.g., 10%).  
- Runtime evaluation uses this value to gradually expose the feature.  
- Allows teams to test and mitigate risk without impacting all users.

## Feature Flag State Diagram

ASCII representation of the flag lifecycle:

```
             [Submitted]
                  |
                  v
          [Pending Approval]
             /           \
            v             v
       [Approved]     [Rejected]
        /      \
       v        v
  [Active]   [Inactive]

```
### Notes

- This lifecycle separates **flag definition, review, and runtime execution**.  
- It provides clarity and auditability without prescribing detailed approval policies.        