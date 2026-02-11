## WAVE Error guidance

Click to see the WAVE Tool's Reference material on Broken ARIA reference. These guidelines may not specifically address your problem, but they might provide context for getting started.

<details><summary>Click to see WAVE Tool Reference</summary>
<p>

### WAVE Category
Error

### WAVE Error
Broken ARIA reference

### What It Means
An aria-labelledby or aria-describedby reference exists, but the target for the reference does not exist.

### Why It Matters
ARIA labels and descriptions will not be presented if the element referenced does not exist in the page.

### What To Do
Ensure the element referenced in the aria-labelledby or aria-describedby attribute value is present within the page and presents a proper label or description.

### The Algorithm... in English
An element has an aria-labelledby or aria-describedby value that does not match the id attribute value of another element in the page.

### Standards and Guidelines
- [1.3.1 Info and Relationships (Level A)](https://webaim.org/standards/wcag/checklist#sc1.3.1)
- [4.1.2 Name, Role, Value (Level A)](https://webaim.org/standards/wcag/checklist#sc4.1.2)

</p>
</details> 

## Example of a DOM Snippet Generated From WAVE Tool

```html
<span aria-describedby="popup-1" style="cursor: pointer;">
  <a id="cy-login-menu-item" class="link-0-1-13 lastItem-0-1-18" href="/login">Login</a>
</span>
```
## TDM Error guidance

The following material covers how the TDM team has provided a solution to the Broken Aria reference WAVE error.

### TDM Calculator Page Details
- TDM Page name: ALL
- TDM Staging URL: N/A
- Required User Role: ALL
### TDM Calculator Issue and PR details
- Related GitHub Issue(s):
  - https://github.com/hackforla/tdm-calculator/issues/2531
- Related Pull Request(s):
  - https://github.com/hackforla/tdm-calculator/pull/2786
    - follow-up commit: https://github.com/hackforla/tdm-calculator/commit/16072c43a7aa7d18656d133c302190d5a1e53ee9
- React Component(s)
  - `client/src/components/Layout/NavBarLogin.jsx`

### TDM Solution

#### What is the specific problem that was occurring?
Dismissing the NavBarLogin's popup removes the Popup component from the DOM, but it does not also purge the `aria-describedby="popup-1"` attribute from NavBarLogin. At that point, a screen reader may attempt to process the DOM element with `id="popup-1", which will then lead to an unexpected or undesirable behavior.

Note: failure to remove `aria-describedby` is a bug in the `react-js-popup` open source project.
#### What is the proposed solution to this problem?
<!-- Author Instructions: Add a few sentences describing the fix. "Why the Fix Works" comes later (see below). If there are lots of instructions required to explain the solution, include them in Developer Resources below -->
[INSERT CONTENT]


#### Step-By-Step Guide
<!-- Author Instructions: Replace details dropdown with N/A if this does not apply -->

<details><summary>Click to see step-by-step guide</summary>
<p>

[TODO]

</p>
</details> 

#### Other Technical Details
<!-- Author Instructions: Write N/A if this does not apply -->

<details><summary>Click to see other technical details</summary>
<p>

Reference: https://github.com/hackforla/tdm-calculator/issues/2410#issuecomment-3561030939

</p>
</details> 


#### Code Snippet With Solution
<details><summary>Click to see code snippets...</summary>

Component: `NavBarLogin.jsx`

```jsx
const NavBarLogin = ({ ... }) => {
  const closeModal = () => { // 1. augment closeModal handler by removing `aria-describedby` attribute
    const loginLink = document.getElementById("login-link");
    loginLink.removeAttribute("aria-describedby");
    setTooltipOpen(false);
  };
  return (
    <Popup>
      <!-- ... -->
      onClose={closeModal}
      trigger={(
        <!-- 2. add a unique id, "login-link" to the span that will (eventually) receive the `aria-describedby` attribute
        <span id="login-link" style={{ cursor: "pointer" }}>
           {loginLink}
        </span>
      )}
    /> <!-- end Popup -->
  ) // end-return
```

</details>

#### Code Snippet

#### Why the Fix Works
By deleting the `aria-describedby` attribute when the modal is closed, AT will no longer associate NavBarLogin's login link with the non-existent popup, which will let screen readers read aloud the login link text as expected.

#### Where this solution is applicable 
- Pop-ups, Modals and things that get dismissed by users
- Anytime an HTML element gets removed from the DOM by a user interaction



#### Screenshots of WAVE Error

<details><summary>1.01 Login Popup</summary>
<p>

## 1.A Login Popup, Screenshot
> ![Image](https://github.com/user-attachments/assets/2b60b5a1-e88e-4558-a7af-7d02321d411b)

## 1.B Login Popup, Screenshot of WAVE Annotations
- this signifies that this HTML node contains an attribute, `role="tooltip"` (unrelated to the WAVE error in the Action Items)

> ![Image](https://github.com/user-attachments/assets/ed8ee92f-44f7-4507-9158-317032ed4f1b)

## 1.C Login Popup, Screenshot of HTML
- note the attribute, `id="popup-1"`

> ![Image](https://github.com/user-attachments/assets/67f6a6bb-21b4-41dc-8995-d88c5ce41908)

---

</p>
</details> 

<details><summary>2. Login Link</summary>
<p>

## 2.A Login Link, Screenshot

![Image](https://github.com/user-attachments/assets/dbf6a9ba-b8c4-4d31-a6e2-7c304cca48ea)

## 2.B Login Link, Screenshot of WAVE Annotations
- Styles were removed to adequately show the WAVE annotation for the Login link
- the WAVE Tool can disrupt styles in order to display the info sidebar, which effectively hid the Login link

![Image](https://github.com/user-attachments/assets/badefdca-387c-436a-b347-ec35c56bfe90)

## 2.C Login Link, Screenshot of HTML
- note the attribute, `aria-describedby="popup-1"`

![Image](https://github.com/user-attachments/assets/14472348-665a-4ec9-acb6-b25eb70ad98f)

</p>
</details> 

## Credits/Authors
All HfLA members who contributed to this wiki page and/or contributed to Pull Requests that provided solutions for this page.

- @ryanfchase 
- @Tony-Villa 
