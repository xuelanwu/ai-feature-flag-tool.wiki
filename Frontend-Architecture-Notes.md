# Frontend Architecture Notes

This page explains the frontend design of the AI Feature Flag Tool, including **component structure, state management, data flow, and key design decisions**.


## Component Design

- **FlagCard**  
  - Represents a single feature flag in lists.  
  - Handles **local UI state** like editing rollout percentage.  
  - Uses **props + callbacks** (`onToggle`, `onUpdate`) to communicate changes to parent pages.  

- **RiskAnalysisCard / ApprovalCard**  
  - Display AI risk assessment and approval status.  
  - Purely presentational, receives data from parent pages via props.  

- **Pages**  
  - `SubmitFlagPage` – collects flag metadata and sends API request.  
  - `PendingApprovalsPage` – allows filtering/searching pending submissions.  
  - `FlagManagementPage` – shows all flags, allows toggling and updating rollout percentage.

---

## State Management

- **Local state**:  
  - UI interactions like editing rollout percentage, form input, and modal visibility.  
- **Parent-managed state**:  
  - Flag lists are fetched in parent page components.  
  - `onToggle` and `onUpdate` callbacks propagate changes upward to refresh the list.  
- **Data fetching**:  
  - `flagsApi` provides async API calls to backend endpoints.  
  - `useEffect` hooks trigger fetching when filters change.  

> This approach keeps components **reusable and decoupled**, while ensuring that the displayed list is always consistent with backend state.

---

## Data Flow

1. User interacts with a component (e.g., toggles a flag or edits rollout).  
2. Component calls the callback (`onToggle` or `onUpdate`).  
3. Parent page calls the API via `flagsApi`.  
4. After API response, parent refreshes the flag list and passes updated props down to components.  

> This unidirectional data flow simplifies state consistency and reduces race conditions.

---

## Design Decisions

- **Separate editing state from global list**  
  - FlagCard manages its own temporary state for rollout editing to avoid blocking other UI interactions.  

- **Callbacks instead of global state**  
  - Keeps the system simple without introducing Redux or other complex state management for a small project.  

- **Responsive grid layout**  
  - Uses Tailwind's `grid-cols-1 md:grid-cols-2` to adapt to different screen sizes.  

- **UI feedback**  
  - Buttons indicate saving/loading states.  
  - Colors convey flag status (`approved`, `active`, `inactive`, `rejected`, `pending`).  

---

## Future Enhancements

- Introduce **global state management** (e.g., Zustand, Redux) for larger flag datasets.  
- Add **pagination and infinite scrolling** for performance.  
- Implement **role-based UI controls** to hide approve/reject buttons from unauthorized users.  
- Add **real-time updates** via WebSocket to reflect flag changes immediately.


