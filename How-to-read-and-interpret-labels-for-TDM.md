## **Introduction**

Labels are key to keeping our project organized.
Each label provides a small piece of information that quickly summarizes the content of an issue before it’s even read.
In most cases, it helps us determine what action to take—saving time and reducing confusion. Labels provide everyone a quick overview of what an issue is about and help streamline our workflow.
Understanding the purpose of each label is a responsibility shared by the entire team.
This guide introduces our labeling system, explains how to read labels, and shows how to use them effectively.

Information about each label can be found below :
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
- **Level Series** – Technical difficulty  
- **Size Series** – Estimated effort (in hours or points)   
- **Deck Series** – Presentation or staging location  
- **Missing Series** – All Missing label
- **Ready For Series** – Whether an issue is ready for a team lead and/or for an action 
- **Dependency** – Whether another issue must be completed first  

</details>

---

## 🎭 The `Role` Series

These labels specify which role is responsible for the issue. Useful when assigning, triaging, or searching issues by team.

**Label Format:** `Role: [Team or Responsibility]`

<details>
<summary>Click to See Role Series Label Examples</summary>
<br>

- **Role: Dev Lead** – Development lead tasks  
- **Role: UX/UI Research** – User research  
- **Role: UX/UI Design** – Interface design  
- **Role: Backend/DevOps** – Backend or DevOps engineering  
- **Role: Frontend** – Frontend development  
- **Role: Product Management** – Product or project management  
- **Role: UX Content Writing** – UX writing  
- **Role: UX/UI Research Lead** – UX research leadership  
- **Role: Missing** – Role assignment not yet added  

</details>

---

## ⚙️ The `Feature` Series

These labels indicates, broadly, what the issue involves. These labels identify cross-functional or global project-level issues and describe their high-level purpose

**Label Format:** `Feature: [System or Topic]`

<details>
<summary>Click to See Feature Series Label Examples</summary>
<br>

- **Feature: Accessibility** – Accessibility improvements  
- **Feature: DevOps** – Infrastructure and CI/CD  
- **Feature: Wiki** – Documentation updates  
- **Feature: Recruiting** – Hiring and outreach  
- **Feature: Analytics** – Metrics and tracking  
- **Feature: Style Guide** – Visual design standards  
- **Feature: Code Clean Up** – Refactoring or linting  
- **Feature: Security Testing** – Vulnerability assessments  
- **Feature: Team Instructions** – Team workflow guidance  
- **Feature: Spelling** – Minor typo fixes  

</details>

---

## 🧩 The `P-Feature` Series

These labels refer to specific UI screens or components of the TDM Calculator. In general, each label of the P-Feature series involves either a page on our website, or a reusable component.

**Label Format:** `P-Feature: [Page or Component]`

<details>
<summary>Click to See P-Feature Series Label Examples</summary>
<br>

- **P-Feature: Header** – Global navigation header  
- **P-Feature: Footer** – Universal footer  
- **P-Feature: FAQ Screen** – FAQ page  
- **P-Feature: My Account** – User profile section  
- **P-Feature: Registration Page** – Sign-up UI  
- **P-Feature: Bonus Packages** – Bonus display pages  
- **P-Feature: Strategy Cost** – Cost estimation tool  
- **P-Feature: DRO Lookup** – Data lookup utility  
- **P-Feature: Admin Guide** – Admin documentation  

</details>

---

## 🚦 The `Priority` Series

These labels indicate the importance or urgency of a task in relation to project goals.

**Label Format:** `Priority: [Level]`

<details>
<summary>Click to See Priority Series Label Examples</summary>
<br>

- **Priority: Must Have** – Essential for MVP or release  
- **Priority: Should Have** – Highly recommended  
- **Priority: Could Have** – Optional, time-permitting  
- **Priority: Won’t Have This Time** – Postponed for this cycle   

</details>

---

## 🧠 The `Level` Series

These labels represent the complexity or difficulty level of a task.

**Label Format:** `Level: [Difficulty]`

<details>
<summary>Click to See Level Series Label Examples</summary>
<br>

- **Level: Good First Issue** – Suitable for onboarding 
- **Level: Easy** – Beginner-friendly  
- **Level: Medium** – Moderate difficulty  
- **Level: Hard** – Requires advanced knowledge     

</details>

---

## ⏳ The `Size` Series

These labels estimate the time or effort needed to complete a task, often measured in story points.

**Label Format:** `Size: [Points]`

<details>
<summary>Click to See Size Series Label Examples</summary>
<br>

- **Size: 0.25 pt** – 1.5 hours  
- **Size: 0.5 pt** – 2–3 hours  
- **Size: 1 pt** – 4–6 hours  
- **Size: 2 pt** – 7–12 hours  
- **Size: 3 pt** – 13–18 hours  
- **Size: 5 pt** – 19–30 hours  
- **Size: 8 pt** – 31–48 hours  
- **Size: 13+ pt** – Too large; must be split  

</details>

---

## 📚 The `Deck` Series

These labels indicate where the issue appears in terms of internal presentation or stakeholder-facing decks.

**Label Format:** `Deck: [Stage or Audience]`

<details>
<summary>Click to See Deck Series Label Examples</summary>
<br>

- **Deck: Staging** – Prepared for internal review
- **Deck: Add to Staging** – Deck needs to be added to staging 
- **Deck: Stakeholder Presentation** – Stakeholder-ready  
- **Deck: Staging Not for Stakeholders** – Internal only  

</details>

---

## Note : 
All the issues definitely get above listed labels 'Role', 'Feature', 'P-Feature', 'Priority', 'Level', 'Size', 'Deck' and only some issues get 'dependency' and 'ready for' label (both of these are only used when needed)

---
## 🎯 The `Missing` Series

Missing labels are important to know for issue creators. These missing labels indicate that a label of a certain series is missing from the issue

**Label Format:** `Missing: [Status]`

<details>
<summary>Click to See Missing Series Label Example</summary>
<br>

- **Missing: Role** – Role assignment not yet added
- **Missing: Feature** - Feature label is missing from the issue
- **Missing: P-Feature** – P-Feature label is missing from the issue
- **Missing: Priority** - Importance of this issue is missing
- **Missing: Level** – the complexity or difficulty level of the issue is missing 
- **Missing: Size** - time evaluation is missing for this label
- **Missing: Deck** – Deck label is missing from the issue

</details>

---

## ✅ The `Ready For` Series

These labels indicate when an issue is ready for a specific team or role to take action. Applied by leads after quality and requirements are verified.

**Label Format:** `Ready For: [Team or Role]`

<details>
<summary>Click to See Ready For Series Label Examples</summary>
<br>

- **Ready For: Prioritization** – Ready to be put in the prioritized backlog 
- **Ready For: Product** – Ready for product team  
- **Ready For: Dev Lead** – Ready for development lead  
- **Ready For: Design Lead** – Ready for design assignment  
- **Ready For: Developer** – Ready for coding  
- **Ready For: Content Lead** – Ready for content updates  
- **Ready For: Research Lead** – Ready for UX research  

</details>

---

## 🔗 The `Dependency` Label

Use this label when an issue is blocked by another unresolved issue.

<details>
<summary>Click to See Dependency Label</summary>
<br>

- **Dependency** – Task cannot begin until a related issue is resolved  

</details>
