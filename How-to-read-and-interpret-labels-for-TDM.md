## **Introduction**

Labels are key to keeping our project organized.  

Each label provides a small piece of information that quickly summarizes the content of an issue before it’s even read.  

The labels are most used by product managers who need to prioritize and volunteers looking for their next issue to work on.

Understanding the purpose of each label is a responsibility shared by the entire team.  

This guide introduces our labeling system, explains how to read labels.

Information about each label can be found below:
* **Name**: `the name of a label`
* **Description**: The official description of the label

---

## 📌 Label Categories

<details>
<summary>Click to See All Label Categories</summary>
<br>

- **Role Series** – Who the issue is for  
- **Feature Series** – Broad system-level functionality  
- **P-Feature Series** – Specific pages or UI components  
- **Priority Series** – Importance of the task  
- **Level Series** – Technical difficulty  
- **Size Series** – Estimated effort (in points and hours)  
- **Deck Series** – Slide deck the issue appears in (Presentation or staging) 
- **Missing Series** – All missing label indicators  
- **Ready For Series** – Whether an issue is ready for a team lead and/or an action  
- **Dependency** – Whether another issue must be completed first  

</details>

---

## 🎭 The **Role** Series

These labels identify the role responsible for an issue. They're especially useful when you're:  
- Searching for tasks in your area of expertise  
- Assigning or triaging issues by team  
- Reviewing which team members should be involved

**Label format:** `Role: [Team or Responsibility]`

<details>
<summary>Click to see Role series label examples</summary>
<br>

- `Role: UX/UI Research Lead` – UX research leadership  
- `Role: UX/UI Research` – User research  
- `Role: UX/UI Design` – Interface design  
- `Role: UX Content Writing` – UX writing  
- `Role: Dev Lead` – Development lead tasks  
- `Role: Backend/DevOps` – Backend or DevOps engineering  
- `Role: Frontend` – Frontend development  
- `Role: Product Management` – Product or project management  

</details>

---

## ⚙️ The **Feature** Series

These labels describe the broader system or project area the issue involves. They're useful for identifying cross-functional work, infrastructure needs, or global project concerns.

**Label format:** `Feature: [System or Topic]`

<details>
<summary>Click to see Feature series label examples</summary>
<br>

- `Feature: Accessibility` – Accessibility improvements  
- `Feature: DevOps` – Infrastructure and CI/CD  
- `Feature: Wiki` – Documentation updates  
- `Feature: Recruiting` – Hiring and outreach  
- `Feature: Analytics` – Metrics and tracking  
- `Feature: Style Guide` – Visual design standards  
- `Feature: Code Clean Up` – Refactoring or linting  
- `Feature: Security Testing` – Vulnerability assessments  
- `Feature: Team Instructions` – Team workflow guidance  
- `Feature: Spelling` – Minor typo fixes  

</details>

---

## 🧩 The **p-Feature** Series

These labels refer to specific screens or components in the TDM Calculator. Use them to identify issues related to individual pages or reusable interface elements.

**Label format:** `p-Feature: [Page or Component]`

<details>
<summary>Click to see p-Feature series label examples</summary>
<br>

- `p-Feature: Header` – Global navigation header  
- `p-Feature: Footer` – Universal footer  
- `p-Feature: FAQ` – FAQ page  
- `p-Feature: Update Account` – User profile section  
- `p-Feature: Create Account` – Sign-up UI  
- `p-Feature: Bonus Packages` – Bonus display pages  
- `p-Feature: Strategy Cost` – Cost estimation tool  
- `p-Feature: DRO Lookup` – Data lookup utility  
- `p-Feature: Admin Guide` – Admin documentation  

</details>

### Rules for creating labels for page

1. Don't use the word 'Page' in the label name (e.g. 'p-feature: About' instead of 'p-feature: About Page')
1. Capitalize the first letter of each page name (e.g.  'p-feature: Create Account' instead of 'p-feature: create account' or 'p-feature: Create account')
1. If a label name must include words other than the page name, do not capitalize those words (e.g. 'p-feature: Submissions and process' instead of 'p-feature: Submissions and Process')
1. In some cases, the label name will not match the URL (e.g. the label name for the /projects page is 'p-feature: My Projects' and the label name for the /roles page is 'p-feature: Security')
1. Use lowercase 'and' where needed (e.g. 'p-feature: Terms and Conditions' and not 'p-feature: Terms And Conditions')
1. Capitalize all letters if the label name is an acronym (e.g. 'p-feature: FAQ' instead of 'p-feature: faq')





---

## 🚦 The **Priority** Series

These labels indicate how important or time-sensitive a task is. They help prioritize work based on project goals and delivery timelines.

**Label format:** `Priority: [Level]`

<details>
<summary>Click to see Priority series label examples</summary>
<br>

- `Priority: Must Have` – Essential for MVP or release  
- `Priority: Should Have` – Highly recommended  
- `Priority: Could Have` – Optional, time-permitting  
- `Priority: Won’t Have This Time` – Postponed for this cycle  

</details>

---

## 🧠 The **Level** Series

These labels show how complex or difficult a task is, helping volunteers choose work of increasing difficulty (e.g., `Level: Good First Issue` when starting on the project, progressing to `Level: Medium`, and then `Level: Hard` as they gain experience).

**Label format:** `Level: [Difficulty]`

<details>
<summary>Click to see Level series label examples</summary>
<br>

- `Level: Good First Issue` – Suitable for onboarding  
- `Level: Easy` – Beginner-friendly  
- `Level: Medium` – Moderate difficulty  
- `Level: Hard` – Requires advanced knowledge  

</details>

---

## ⏳ The **Size** Series

These labels estimate how much time or effort a task will take, measured in points and hours. They help you plan your work, manage expectations, and help team leads estimate time to completion for features.

**Label format:** `Size: [Points]`

<details>
<summary>Click to see Size series label examples</summary>
<br>

- `Size: 0.25 pt` – 1.5 hours  
- `Size: 0.5 pt` – 2–3 hours  
- `Size: 1 pt` – 4–6 hours  
- `Size: 2 pt` – 7–12 hours  
- `Size: 3 pt` – 13–18 hours  
- `Size: 5 pt` – 19–30 hours  
- `Size: 8 pt` – 31–48 hours  
- `Size: 13+ pt` – Too large; must be split  

</details>

---

## 📚 The **Deck** Series

These labels show which slide deck or presentation an issue appears in, whether for internal review or stakeholder updates. They also indicate if an issue needs to be added to a deck or if its deck placement is yet to be decided.

**Label format:** `Deck: [Stage or Audience]`

<details>
<summary>Click to see Deck series label examples</summary>
<br>

- `Deck: Staging` – Prepared for internal review  
- `Deck: Add to Staging` – Needs to be added to staging  
- `Deck: Stakeholder Presentation` – Stakeholder-ready  
- `Deck: Staging Not for Stakeholders` – Internal only  

</details>

---

## 🎯 The **Missing** Series

These labels help issue creators by flagging when required labels from a particular series have not been added yet. They also notify team leads (design, research, dev, product), who, when the issue is in their area, are sometimes the only ones authorized to add certain labels (e.g., complexity or size).

**Label format:** `Missing: [Label]`

<details>
<summary>Click to see Missing series label examples</summary>
<br>

- `Missing: Role` – Role assignment not yet added  
- `Missing: Feature` – Feature label is missing from the issue  
- `Missing: Priority` – Importance of the issue is missing  
- `Missing: Level` – Complexity or difficulty level is missing  
- `Missing: Size` – Time estimate is missing  
- `Missing: Deck` – Deck label is missing from the issue  

</details>

---

## ✅ The **Ready For** Series

These labels indicate when an issue is ready for a particular team or role to take the next step. They can be added by anyone working on or reviewing the issue who believes another role needs to take action.

**Label format:** `Ready For: [Team or Role]`

<details>
<summary>Click to see Ready For series label examples</summary>
<br>

- `Ready For: Prioritization` – Ready to be added to the prioritized backlog  
- `Ready For: Product` – Ready for the product team  
- `Ready For: Dev Lead` – Ready for the development lead  
- `Ready For: Design Lead` – Ready for design assignment  
- `Ready For: Developer` – Ready for development  
- `Ready For: Content Lead` – Ready for content updates  
- `Ready For: Research Lead` – Ready for UX research  

</details>

---

## 🔗 The **Dependency** Label

Use this label when an issue is blocked by another unresolved issue.

**Label format:** `Dependency`

<details>
<summary>Click to see Dependency label details</summary>
<br>

- `Dependency` – Task cannot begin until a related issue is resolved  

</details>