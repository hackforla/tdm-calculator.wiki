# TDM Calculator – Labeling Guide

Labels are the backbone of how we organize our GitHub issues. Each label provides a quick summary that helps contributors understand what the issue involves — often without reading the entire content. This saves time, improves collaboration, and keeps our workflow smooth.

Understanding and using these labels correctly is the responsibility of every team member. This guide introduces the different label categories, explains their purpose, and shows examples of how they are used in the TDM Calculator project.

The rest of this wiki will divide the labels into broad groups:
- labels for new members
- labels for continuing members
- labels for team leads 

We will also provide the following relevant information for each label:
- Name: the name of a label
- Description: The official description of the label and Notes on how this label is used for TDM Calculator

---

## 📌 Label Categories

<details> <summary>Click to See Label Categories</summary> <br>

- `Role` Series – Who the issue is for
- `Feature` Series – Broad system-level functionality
- `P-Feature` Series – Specific pages or UI components
- `Priority` Series – Importance of the task
- `Ready For` Series – Whether an issue is ready for a specific team
- `Level` Series – Technical difficulty
- `Size` Series – Estimated effort (in hours)
- `Milestone` Series – Milestone assignment status
- `Deck` Series – Presentation or staging location
- `Dependency` – Whether another issue must be completed first

<br>
</details>

---

## 🎭 The `Role` Series

These labels specify which role is responsible for the issue. Useful when assigning, triaging, or searching issues by team.

**Label Format:** `Role: [Team or Responsibility]`

<details> <summary>Click to See Role Series Label Examples</summary> <br>

### Examples

- **Name**: `Role: Dev Lead`  
  **Description**: Tasks meant for the development lead only.

- **Name**: `Role: UX/UI Research`  
  **Description**: Tasks related to user research activities.

- **Name**: `Role: UX/UI Design`  
  **Description**: Tasks for interface designers.

- **Name**: `Role: Backend/DevOps`  
  **Description**: Tasks for backend engineers or DevOps specialists.

- **Name**: `Role: Frontend`  
  **Description**: Tasks for frontend developers.

- **Name**: `Role: Product Management`  
  **Description**: Tasks for product or project managers.

- **Name**: `Role: UX Content Writing`  
  **Description**: Tasks related to UX copywriting.

- **Name**: `Role: UX/UI Research Lead`  
  **Description**: Tasks that only the UX research lead should handle.

- **Name**: `Role: Missing`  
  **Description**: Role assignment is missing for this issue.

<br>
</details>

---

## ⚙️ The `Feature` Series

Used to indicate issues related to cross-functional systems or global project-level features. These labels describe what an issue involves at a high level.

**Label Format:** `Feature: [System or Topic]`

<details> <summary>Click to See Feature Series Label Examples</summary> <br>

### Examples

- **Name**: `Feature: Accessibility`  
  **Description**: Tasks that improve accessibility across the app.

- **Name**: `Feature: DevOps`  
  **Description**: Infrastructure and backend engineering tasks.

- **Name**: `Feature: Wiki`  
  **Description**: Documentation-related updates.

- **Name**: `Feature: Recruiting`  
  **Description**: Contributions toward recruiting efforts.

- **Name**: `Feature: Analytics`  
  **Description**: Involving metrics, tracking, or dashboards.

- **Name**: `Feature: Style Guide`  
  **Description**: Enhancements to the design style guide.

- **Name**: `Feature: Code Clean Up`  
  **Description**: Refactoring, linting, or formatting tasks.

- **Name**: `Feature: Security Testing`  
  **Description**: Related to vulnerability assessments or pen tests.

- **Name**: `Feature: Team Instructions`  
  **Description**: Updates to team workflow or onboarding instructions.

- **Name**: `Feature: Spelling`  
  **Description**: Fixes for typos in code, UI, or docs.

<br>
</details>

---

## 🧩 The `P-Feature` Series

These labels refer to specific UI screens or components of the TDM Calculator.

**Label Format:** `P-Feature: [Page or Component]`

<details> <summary>Click to See P-Feature Series Label Examples</summary> <br>

### Examples

- **Name**: `P-Feature: Header`  
  **Description**: Sitewide header component.

- **Name**: `P-Feature: Footer`  
  **Description**: Footer section shown across all pages.

- **Name**: `P-Feature: FAQ Screen`  
  **Description**: Tasks involving the FAQ page.

- **Name**: `P-Feature: My Account`  
  **Description**: User settings and account details.

- **Name**: `P-Feature: Registration Page`  
  **Description**: Work on the sign-up process UI.

- **Name**: `P-Feature: Bonus Packages`  
  **Description**: Pages showing bonus eligibility.

- **Name**: `P-Feature: Strategy Cost`  
  **Description**: UI for users to calculate estimated costs.

- **Name**: `P-Feature: DRO Lookup`  
  **Description**: Data retrieval feature for DROs.

- **Name**: `P-Feature: Admin Guide`  
  **Description**: Admin-facing documentation pages.

<br>
</details>

---

## 🚦 The `Priority` Series

Indicates how important or urgent the task is to project goals.

**Label Format:** `Priority: [Level]`

<details> <summary>Click to See Priority Series Label Examples</summary> <br>

### Examples

- **Name**: `Priority: Must Have`  
  **Description**: Crucial for MVP or release readiness.

- **Name**: `Priority: Should Have`  
  **Description**: Highly important, but not critical.

- **Name**: `Priority: Could Have`  
  **Description**: Nice to include if time allows.

- **Name**: `Priority: Won’t Have This Time`  
  **Description**: Deferred from the current cycle.

- **Name**: `Priority: Won’t Fix`  
  **Description**: Intentionally left unresolved.

- **Name**: `Priority: Missing`  
  **Description**: No priority assigned yet.

<br>
</details>

---

## ✅ The `Ready For` Series

These labels indicate when an issue is ready for a specific team or role to take action. Only team leads should apply these labels, as they signal that the issue has been properly reviewed and meets quality standards.

**Label Format:** `Ready For: [Team or Role]`

<details> <summary>Click to See Ready For Series Label Examples</summary> <br>

### Examples

- **Name**: `Ready For: Prioritization`  
  **Description**: The issue is complete and ready to be added to the backlog.

- **Name**: `Ready For: Product`  
  **Description**: The issue is ready for review by the product team.

- **Name**: `Ready For: Dev Lead`  
  **Description**: Ready for the development lead to assign or begin implementation.

- **Name**: `Ready For: Design Lead`  
  **Description**: Ready for design lead review or design task assignment.

- **Name**: `Ready For: Developer`  
  **Description**: Ready for a developer to start work.

- **Name**: `Ready For: Content Lead`  
  **Description**: The content lead can begin working on this issue.

- **Name**: `Ready For: Research Lead`  
  **Description**: The research lead can begin or assign related research tasks.

<br>
</details>

---

## 🧠 The `Level` Series

Represents how difficult a task is. Set by leads or experienced contributors.

**Label Format:** `Level: [Difficulty]`

<details> <summary>Click to See Level Series Label Examples</summary> <br>

### Examples

- **Name**: `Level: Easy`  
  **Description**: Suitable for newcomers.

- **Name**: `Level: Medium`  
  **Description**: Intermediate knowledge required.

- **Name**: `Level: Hard`  
  **Description**: Advanced experience needed.

- **Name**: `Level: Good First Issue`  
  **Description**: Specifically chosen to onboard new contributors.

- **Name**: `Level: Missing`  
  **Description**: No difficulty set yet.

<br>
</details>

---

## ⏳ The `Size` Series

Estimates the time required to complete the issue, typically in story points.

**Label Format:** `Size: [Points]`

<details> <summary>Click to See Size Series Label Examples</summary> <br>

### Examples

- **Name**: `Size: 0.25 pt`  
  **Description**: ~1.5 hours or less.

- **Name**: `Size: 0.5 pt`  
  **Description**: 2–3 hours.

- **Name**: `Size: 1 pt`  
  **Description**: 4–6 hours.

- **Name**: `Size: 2 pt`  
  **Description**: 7–12 hours.

- **Name**: `Size: 3 pt`  
  **Description**: 13–18 hours.

- **Name**: `Size: 5 pt`  
  **Description**: 19–30 hours.

- **Name**: `Size: 8 pt`  
  **Description**: 31–48 hours.

- **Name**: `Size: 13+ pt`  
  **Description**: Too large. Must be broken down.

- **Name**: `Size: Missing`  
  **Description**: No size assigned.

<br>
</details>

---

## 🎯 The `Milestone` Series

Although GitHub has a built-in milestone feature, this label is used to flag issues missing a milestone assignment.

**Label Format:** `Milestone: [Status]`

<details> <summary>Click to See Milestone Series Label Examples</summary> <br>

### Example

- **Name**: `Milestone: Missing`  
  **Description**: Milestone not yet assigned.

Note : We don't use milestone labels, because we use the build in milestone feature of GitHub, so the only milestone label is milestone: missing

<br>
</details>

---

## 📚 The `Deck` Series

Shows where the issue sits in terms of staging or presentation (e.g., for stakeholder review).

**Label Format:** `Deck: [Stage or Audience]`

<details> <summary>Click to See Deck Series Label Examples</summary> <br>

### Examples

- **Name**: `Deck: Staging`  
  **Description**: Ready to be included in the staging deck.

- **Name**: `Deck: Stakeholder Presentation`  
  **Description**: Intended for stakeholder visibility.

- **Name**: `Deck: Staging Not for Stakeholders`  
  **Description**: Not part of stakeholder review, internal only.

- **Name**: `Deck: Missing`  
  **Description**: No deck assigned yet.

<br>
</details>

---

## 🔗 The `Dependency` Label

Used when an issue is blocked until another task is finished.

- **Name**: `Dependency`  
  **Description**: This issue cannot be started until another issue is resolved.

