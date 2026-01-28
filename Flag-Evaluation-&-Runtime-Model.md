# Flag Evaluation & Runtime Model

This page explains how feature flags are evaluated at runtime in the system. The focus is on **how application code interacts with flags**, how **rollout percentages affect exposure**, and how the **runtime model is separated from approval governance**.

## Runtime Evaluation Concept

- Application code does **not hardcode feature behavior**.
- Instead, code queries the **feature flag service** to determine whether a feature should be enabled for a given user or request.

Example usage in frontend or backend code:

```ts
const isDarkModeEnabled = featureFlagClient.isEnabled("enable-dark-mode", { userId });

if (isDarkModeEnabled) {
  renderDarkMode();
} else {
  renderLightMode();
}
```

- `featureFlagClient.isEnabled()` is the runtime API provided by the system.  

- The returned boolean is based on **flag activation state** and **rollout percentage**.

---

## Rollout Percentage Handling

- Each flag can define a **rollout percentage** (0–100%).  
- At runtime, `isEnabled()` uses this percentage to **determine probabilistically** whether the feature should be active for a specific user.  

Example:

- 10% rollout → roughly 10% of users see the feature.

**Benefits:**

- Enables **gradual feature release** and testing in production.  
- Reduces **blast radius** if a feature has issues.  
- Allows **safe rollback** by toggling the flag inactive.

> In this system, rollout is stored in the database and evaluated per request. Advanced user segmentation or hash-based evaluation can be added in future iterations.

---

## Separation from Approval Workflow

- **Approval** governs intent, ensuring that a flag is safe to deploy.  
- **Runtime evaluation** governs execution, determining which users actually see the feature.  
- Approved flags are **not automatically exposed**; engineers or product managers toggle them active/inactive.

---

## Best Practices

- Always check `isEnabled()` in the **critical code paths** that are gated by the feature.  
- Keep rollout percentages **small for high-risk features**.  
- Avoid hardcoding feature behavior; rely on the **flag client** for dynamic evaluation.  
- Combine with **monitoring and logging** to observe user impact.

---

## Future Considerations

- Add **environment-specific flags** (dev/staging/prod) to isolate releases.  
- Support **user-targeted rules** (e.g., beta users, premium users).  
- Implement **SDKs** for easier integration into different languages and platforms.
