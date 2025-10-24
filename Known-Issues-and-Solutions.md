
# Known Issues and Solutions

This page assists the entire team in identifying issues someone else has already encountered and provides accepted solutions to similar problems.

---

## How to Use

- Add new issues when you come accross
- Clearly describe where, what, and why the issue occurs.
- Document the solution with details: code snippet, file, line number, and references when possible.

---

## Issue Template

### Issue

- **Where:** _(file, function, or area)_
- **What:** _(brief description of the problem)_
- **Why:** _(explanation of why it happens)_

```
Example:
Where: src/components/Calculator.js, handleSubmit function  
What: Form submits with empty required fields  
Why: Validation logic runs after form submission event
```

### Solution

- **Example Solution:** _(short description with code, if possible)_
- **Source File:** _(file/location)_
- **Source Line:** _(line number/range, if available)_

```
Example Solution:
Added input validation before submission event.

```javascript
// src/components/Calculator.js, lines 42-57
if (!formData.value) {
  setError("Value required");
  return;
}
```
```

---

## Examples

| **Issue**                        | **Solution**                                              |
|----------------------------------|-----------------------------------------------------------|
| Form submits with empty required fields | Input validation added before submit event in Calculator.js, line 42 |
| API call failing due to missing token | Ensure token is set before fetch call in Auth.js, line 10 |

---

## Best Practices

- Always include **file names** and **line numbers** for easy reference.
- Prefer **concrete code snippets**.
- If a solution requires additional context, link to the relevant discussion or GitHub Issue.
- Mark resolved items clearly, e.g. _Solved by PR #45_.

---

*Copy and customize this template for every new issue and solution you want to document!*
```

You can paste this directly into your GitHub Wiki editor.

[1](https://github.com/hackforla/tdm-calculator/wiki/_new)