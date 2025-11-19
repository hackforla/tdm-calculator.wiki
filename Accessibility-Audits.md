# Accessibility (WIP)

- Page Status: In Progress
- Current Author: RC
---
## Table of Contents
- [Motivation for Accessibility Compliance](https://github.com/hackforla/tdm-calculator/wiki/Accessibility-Audits#motivation-for-accessibility-compliance)
- [TDM WAVE Audits](https://github.com/hackforla/tdm-calculator/wiki/Accessibility-Audits#tdm-wave-audits)

## Motivation for Accessibility Compliance

As a site that will be managed by the city, we are committed to delivering a site that is compliant with modern accessibility standards. We will be using the WAVE browser extension to perform accessibility audits in order to ensure we meet WCAG2.2 standards.

### WCAG 2.2 Accessibility Standards

> The WCAG documents explain how to make web content more accessible to people with disabilities. Web “content” generally refers to the information in a web page or web application
- https://www.w3.org/WAI/standards-guidelines/wcag/

> The WCAG 2.2 has 13 guidelines. The guidelines are organized under [4 principles: perceivable, operable, understandable, and robust](https://www.w3.org/WAI/WCAG22/Understanding/intro#understanding-the-four-principles-of-accessibility).
 For each guideline, there are testable success criteria. The success criteria are at [three levels: A, AA, and AAA](https://www.w3.org/WAI/WCAG22/Understanding/conformance#levels).

- https://www.w3.org/WAI/standards-guidelines/wcag/glance/

The success criteria are what determine “conformance” to WCAG. That is, in order to meet WCAG, the content needs to meet the success criteria. Details are in the [Conformance section of WCAG](https://www.w3.org/TR/WCAG22/#conformance).

### WAVE Web Accessibility Evaluation Tools
> WAVE® is a suite of evaluation tools that helps authors make their web content more accessible to individuals with disabilities. WAVE can identify many accessibility and Web Content Accessibility Guideline (WCAG) errors, but also facilitates human evaluation of web content. Our philosophy is to focus on issues that we know impact end users, facilitate human evaluation, and to educate about web accessibility.
- https://wave.webaim.org/

> The WAVE Chrome, Firefox, and Edge extensions allows you to evaluate web content for accessibility issues directly within your browser. Because the extension runs entirely within your web browser, no information is sent to the WAVE server. This ensures 100% private and secure accessibility reporting.
- https://wave.webaim.org/extension/

## TDM WAVE Audits

### How to Perform WAVE Audits
1. [Download the WAVE extension for your browser](https://wave.webaim.org/extension/)
2. Navigate to the page you want to run the extension on
3. Run the WAVE browser extension
   - "To run a WAVE report, simply click on the WAVE icon to the right of your browser address bar, or select "WAVE this page" from the context menu."
4. See the results from the Summary page and Details pane
   - see screenshots below

### References

**Summary Pane**
<br/>
> <img height="670" alt="Summary pane" src="https://github.com/user-attachments/assets/e0eef2d2-6ae5-4c0f-87c9-7c6973398d86" />

<br/><br/>

**Details Pane**
<br/>
> <img height="670" alt="Details pane" src="https://github.com/user-attachments/assets/3681e541-6459-484a-9de2-d458991ad98a" />

---

### Custom Screen Reader Only Class

We have created an `sr-only` class that will hide an element from the display for users that are not using a screen reader.
This is the same solution that libraries like `Bootstrap`
- https://getbootstrap.com/docs/5.0/getting-started/accessibility/
- Also broken down here: https://kinaole.co/en/sr-only-just-a-class/

**Link to css in repo**
- https://github.com/hackforla/tdm-calculator/blob/40cfb727672fd749980c7ff65d9272ba4f579cc7/client/src/styles/App.scss#L221

**Examples of when to use this solution**
- When WAVE calls for a label but the design does not have one
  - https://github.com/hackforla/tdm-calculator/blob/40cfb727672fd749980c7ff65d9272ba4f579cc7/client/src/components/Projects/ProjectsPage.jsx#L1148
- There is a table header that's empty but the column still has functionality to convey
  - https://github.com/hackforla/tdm-calculator/blob/40cfb727672fd749980c7ff65d9272ba4f579cc7/client/src/components/Projects/ProjectsPage.jsx#L1046


## Custom Hooks Documentation

<details>
<summary>**Background of issue**</summary>

The reactjs-popup was causing an issue where it would add an aria-describedby attribute to the trigger but not to another element.

After a deeper dive onto this reactjs-popup aria-describedby issue. My findings that are causing headaches for us.

- reactjs-popup clones the trigger element and strips any attributes: https://github.com/yjose/reactjs-popup/blob/640f95a287051262297a5d0df3bb82b7ec8d826d/src/index.tsx#L238
- I believe this means not only can we not set our own aria-describedby but we can't even set a ref in order to try to change their id to our id on load.
- Using vanilla js and dom manipulation isn't reliable because there seem to be some race conditions (unsure what is happening here, can keep digging).
- The best solution would be to migrate away from a reactjs-popup to a better library that we can control, but obviously it might be late in the game to be doing something like that.
- I think the second best solution would be to figure out a way to just strip any aria-describedby after the trigger is drawn on the screen and set an aria-controls or something. We just have to figure out this race condition.
</details>

I have created a custom hook in order to keep us from having to rewrite code to strip the attribute added by reactjs-popup.

## **useRemovePopupAriaIssue Hook - Step-by-Step Usage Guide**

### **Overview**
This custom hook manages ARIA attributes for trigger elements that control popup menus. It automatically removes the incorrect `aria-describedby` attribute and optionally sets the correct `aria-controls` attribute.

### **Step-by-Step Instructions**

#### **Step 1: Import the Hook**
At the top of your component file, import the hook:
```javascript
import { useRemovePopupAriaIssue } from "hooks/useRemovePopupAriaIssue";
```

#### **Step 2: Add an ID to Your Trigger Element**
Add a unique `id` to the button/element that triggers the popup. This ID will be used by the hook to locate the element.

*Recommended:* Create a variable to hold your element ID—this prevents accidental mismatches:
```javascript
const elementId = `context-menu-button-${project.id}`;
```

Then use it on your trigger element:
```jsx
<button
  id={elementId}
  aria-label="context menu button"
>
  <MdMoreVert />
</button>
```

Or set the ID directly:
```jsx
<button
  id={`context-menu-button-${project.id}`}
  aria-label="context menu button"
>
  <MdMoreVert />
</button>
```

#### **Step 3: Call the Hook in Your Component**
Inside your component, call the hook with the required configuration. If you set `setControls` to `true`, the hook will return a `popupContentId` that you can use directly on your popup content:

```javascript
const { popupContentId } = useRemovePopupAriaIssue({
  elementId: `context-menu-button-${project.id}`,
  deps: [projectRules, project.id],
  setControls: true  // optional
});
```

#### **Step 4: Use the popupContentId on Your Popup Content (If Using setControls)**
If you used `setControls: true`, apply the returned `popupContentId` to the content inside your popup:

Example:
```jsx
<Popup
  trigger={...}
>
  <div id={popupContentId}>
    {/* popup content */}
  </div>
</Popup>
```

**Note:** No need to remember the naming pattern—the hook handles it for you!

### **Props Reference**

| Prop | Type | Required | Description |
| -------- | :------: | :------: | :------- |
| `elementId` | string | Yes | The id added to trigger element |
| `deps` | array | Yes | Dependency array to add to the internal useEffect |
| `setControls` | boolean | No | Whether you want to set an aria-controls attribute to the element |

### **Return Value**

| Return | Type | Description |
| -------- | :------: | :------- |
| `popupContentId` | string \| undefined | The ID to use on your popup content element. Only returned if `setControls` is true |

### **What the Hook Does**

1. **Removes `aria-describedby`** - Clears the incorrect ARIA attribute that may have been set by a popup library
2. **Sets `aria-controls` (optional)** - If `setControls` is true, sets the correct ARIA relationship between the trigger and the popup
3. **Returns `popupContentId` (optional)** - If `setControls` is true, returns the generated ID for you to use on your popup content, eliminating the need to remember the ID pattern

### **Complete Example**

```jsx
import { useRemovePopupAriaIssue } from "hooks/useRemovePopupAriaIssue";
import Popup from "reactjs-popup";

function MyComponent({ project }) {
  // Recommended: Create a variable for your element ID to prevent mismatches
  const elementId = `context-menu-button-${project.id}`;
  
  // Call the hook and get the popupContentId
  const { popupContentId } = useRemovePopupAriaIssue({
    elementId,
    deps: [project.id],
    setControls: true
  });

  return (
    <Popup
      trigger={
        <button
          id={elementId}
          aria-label="context menu button"
        >
          Menu
        </button>
      }
    >
      <div id={popupContentId}>
        {/* Menu items */}
      </div>
    </Popup>
  );
}
```

### **Dependency Array Tips**

The `deps` array should include any values that, when changed, would require re-running the ARIA attribute updates. Common examples:
- State that affects whether the popup is rendered
- IDs that change dynamically
- Any conditionals that affect the trigger element's presence

In the example above, the hook reruns whenever `project.id` changes, ensuring the ARIA attributes stay in sync.


