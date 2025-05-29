## **Introduction**

**Labels are the backbone of how we organize our project.**  
Each label provides a concise summary that helps team members understand the content and purpose of an issue at a glance. In most cases, it also indicates what action to take—saving time and reducing confusion.

**Understanding each label’s purpose is a shared responsibility.**  
This guide introduces our labeling system, explains how to read labels, and describes how to use them effectively.

The rest of this wiki divides labels into the following groups:
- **Labels for New Members** – Onboarding and beginner-friendly issues  
- **Labels for Continuing Members** – General development and design work  
- **Labels for Team Leads** – Strategic or approval-based responsibilities

Each label entry includes:
- **Name** – The label's full name  
- **Description** – An official explanation, including how the label is used in the TDM Calculator project

---

## 📌 Label Categories

<details>
<summary>Click to See All Label Categories</summary>
<br>

- **Role Series** – Who the issue is for  
- **Feature Series** – Broad system-level functionality  
- **P-Feature Series** – Specific pages or UI components  
- **Priority Series** – Importance of the task  
- **Ready For Series** – Whether an issue is ready for a specific team  
- **Level Series** – Technical difficulty  
- **Size Series** – Estimated effort (in hours or points)  
- **Milestone Series** – Milestone assignment status  
- **Deck Series** – Presentation or staging location  
- **Dependency** – Whether another issue must be completed first  

</details>

---

## 🎭 The `Role` Series

These labels specify which role is responsible for the issue. Useful when assigning, triaging, or searching issues by team.

**Label Format:** `Role: [Team or Responsibility]`

<details>
<summary>Click to See Role Series Label Examples</summary>
<br>

- **Role: Dev Lead** – Tasks for the development lead.  
- **Role: UX/UI Research** – For user research.  
- **Role: UX/UI Design** – For interface designers.  
- **Role: Backend/DevOps** – For backend or DevOps specialists.  
- **Role: Frontend** – For frontend developers.  
- **Role: Product Management** – For product or project managers.  
- **Role: UX Content Writing** – For UX writers.  
- **Role: UX/UI Research Lead** – For UX research lead only.  
- **Role: Missing** – Role assignment not yet added.  

</details>

---

## ⚙️ The `Feature` Series

These labels are used to indicate issues related to cross-functional systems or global project-level features. These labels describe what an issue involves at a high level.

**Label Format:** `Feature: [System or Topic]`

<details>
<summary>Click to See Feature Series Label Examples</summary>
<br>

- **Feature: Accessibility** – Improve accessibility.  
- **Feature: DevOps** – DevOps and infrastructure tasks.  
- **Feature: Wiki** – Documentation changes.  
- **Feature: Recruiting** – Tasks related to recruitment.  
- **Feature: Analytics** – Metrics or dashboards.  
- **Feature: Style Guide** – Work on design guide.  
- **Feature: Code Clean Up** – Refactoring and linting.  
- **Feature: Security Testing** – Pen tests or vulnerability work.  
- **Feature: Team Instructions** – Team-facing guidance.  
- **Feature: Spelling** – Typos or minor fixes.  

</details>

---

## 🧩 The `P-Feature` Series

These labels refer to specific UI screens or components of the TDM Calculator.

**Label Format:** `P-Feature: [Page or Component]`

<details>
<summary>Click to See P-Feature Series Label Examples</summary>
<br>

- **P-Feature: Header** – Global header.  
- **P-Feature: Footer** – Sitewide footer.  
- **P-Feature: FAQ Screen** – FAQ page.  
- **P-Feature: My Account** – User profile section.  
- **P-Feature: Registration Page** – Sign-up form.  
- **P-Feature: Bonus Packages** – Bonus eligibility pages.  
- **P-Feature: Strategy Cost** – Cost calculation interface.  
- **P-Feature: DRO Lookup** – Lookup utility.  
- **P-Feature: Admin Guide** – Admin documentation.  

</details>

---

## 🚦 The `Priority` Series

These labels indicate how important or urgent the task is to project goals.

**Label Format:** `Priority: [Level]`

<details>
<summary>Click to See Priority Series Label Examples</summary>
<br>

- **Priority: Must Have** – Crucial for release.  
- **Priority: Should Have** – Important but not critical.  
- **Priority: Could Have** – Nice to include.  
- **Priority: Won’t Have This Time** – Skipped for now.  
- **Priority: Won’t Fix** – Won’t be resolved.  
- **Priority: Missing** – Not yet prioritized.  

</details>

---

## ✅ The `Ready For` Series

These labels indicate when an issue is ready for a specific team or role to take action. Only team leads should apply these labels, as they signal that the issue has been properly reviewed and meets quality standards.

**Label Format:** `Ready For: [Team or Role]`

<details>
<summary>Click to See Ready For Series Label Examples</summary>
<br>

- **Ready For: Prioritization** – Ready to be triaged.  
- **Ready For: Product** – Ready for product team.  
- **Ready For: Dev Lead** – Ready for development lead.  
- **Ready For: Design Lead** – Ready for design team.  
- **Ready For: Developer** – Ready for development.  
- **Ready For: Content Lead** – Ready for content updates.  
- **Ready For: Research Lead** – Ready for UX research.  

</details>

---

## 🧠 The `Level` Series

These labels represent how difficult a task is. Set by leads or experienced contributors.

**Label Format:** `Level: [Difficulty]`

<details>
<summary>Click to See Level Series Label Examples</summary>
<br>

- **Level: Easy** – Good for newcomers.  
- **Level: Medium** – Intermediate task.  
- **Level: Hard** – Requires advanced skills.  
- **Level: Good First Issue** – Great onboarding task.  
- **Level: Missing** – Not yet defined.  

</details>

---

## ⏳ The `Size` Series

These labels estimate the time or effort to complete the issue.

**Label Format:** `Size: [Points]`

<details>
<summary>Click to See Size Series Label Examples</summary>
<br>

- **Size: 0.25 pt** – ~1.5 hours.  
- **Size: 0.5 pt** – 2–3 hours.  
- **Size: 1 pt** – 4–6 hours.  
- **Size: 2 pt** – 7–12 hours.  
- **Size: 3 pt** – 13–18 hours.  
- **Size: 5 pt** – 19–30 hours.  
- **Size: 8 pt** – 31–48 hours.  
- **Size: 13+ pt** – Too large, split required.  
- **Size: Missing** – No estimate.  

</details>

---

## 🎯 The `Milestone` Series

Although GitHub has a built-in milestone feature, this label is used to flag issues missing a milestone assignment.

**Label Format:** `Milestone: [Status]`

<details>
<summary>Click to See Milestone Series Label Example</summary>
<br>

- **Milestone: Missing** – Milestone not yet set.  

_Note: GitHub’s built-in milestones are used primarily. This label acts as a fallback._  

</details>

---

## 📚 The `Deck` Series

These labels show where the issue sits in terms of staging or presentation (e.g., for stakeholder review).

**Label Format:** `Deck: [Stage or Audience]`

<details>
<summary>Click to See Deck Series Label Examples</summary>
<br>

- **Deck: Staging** – For staging deck.  
- **Deck: Stakeholder Presentation** – Stakeholder-ready.  
- **Deck: Staging Not for Stakeholders** – Internal only.  
- **Deck: Missing** – No deck assigned.  

</details>

---

## 🔗 The `Dependency` Series

This label is used when an issue is blocked until another task is finished.

<details>
<summary>Click to See Dependency Series</summary>
<br>

- **Dependency** – Cannot start until another issue is completed.  

</details>
