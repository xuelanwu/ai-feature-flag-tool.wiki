# Feature Flag Lifecycle

This page explains the lifecycle of feature flags in this system, why each state exists, and how they interact with approval and runtime activation. The goal is to provide engineering-level understanding for developers and reviewers.

---

## Lifecycle Overview

A feature flag in this system moves through **four main stages**:


Each stage has a clear purpose:

| Stage               | Description                                                                 | Who Acts / Decision Point                             |
|--------------------|-----------------------------------------------------------------------------|-------------------------------------------------------|
| **Submitted**       | Engineer submits a new flag with metadata: name, description, scope, code changes, and initial rollout percentage. | Submitter / Engineer                                   |
| **Pending Approval**| Flag is visible to reviewers. AI-assisted risk analysis provides advisory signals. | Reviewers / Approvers                                 |
| **Approved / Rejected** | Human reviewers decide if the flag is safe to move forward. Reasons for rejection may include high risk score, missing rollback plan, or unclear scope. | Approvers                                             |
| **Active / Inactive** | Approved flags can be toggled on or off in the management console. Active flags are evaluated by application code at runtime. | Engineers / Product / Release Managers                |

---

## Why Each Stage Exists

### 1. Submitted
- Captures **intent** and context for a new feature.
- Ensures that the flag is documented with scope, rollout strategy, and code changes.
- Makes it possible to **track changes** and generate audit logs in the future.

### 2. Pending Approval
- Introduces **governance** without blocking development.
- Decouples code merge from release decision.
- AI risk analysis gives early warning about potential rollout issues (advisory only).

### 3. Approved / Rejected
- Human reviewers make the final call on **whether it is safe to enable** the feature.
- Flags are not automatically activated by AI.
- This separation prevents accidental releases and reduces blast radius.

### 4. Active / Inactive
- Active flags are evaluated by application code at runtime.
- Rollout percentage allows gradual exposure to users.
- Inactive flags are **effectively off**, regardless of code changes.

---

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
         



## Notes on Rollout Percentage

- Each flag can define an initial rollout percentage (e.g., 10% of users).
- Runtime evaluation (via `featureFlagClient.isEnabled()`) uses this value to gate feature exposure.
- Allows teams to **gradually release features**, test, and roll back if needed.

---

## Best Practices

1. **Separate approval from activation** – ensures governance without slowing down development.
2. **Document intent clearly** – name, description, scope, and code changes.
3. **Leverage AI advisory** – it’s a signal, not a decision.
4. **Use small rollout percentages** for high-risk flags.
5. **Audit state transitions** – record who approved/rejected and when.