### Navigation

This page documents which navigation items are visible for each user role and login state in the TDM Calculator.

It is intended to support QA, user support, security review, design, development, and product work by providing a clear, role-based reference for navigation visibility and access.


### User Roles Covered:
_For detailed information about user roles and permissions, see the [[User Roles]] wiki page._

- Visitor (Not Logged In)
- User
- Admin
- Security
- Admin + Security


### Summary: Navigation by Role
_The navigation items listed below link to their corresponding pages. You can click on each item to explore more details._

<br>

| Navigation Item       | Visitor | User | Admin | Security | Admin + Security |
|----------------------|--------|------|-------|----------|------------------|
| [[Create TDM Plan]]       | ✅     | ✅   | ✅    | ✅       | ✅               |
| [[My TDM Plans]]          | ❌     | ✅   | ✅    | ✅       | ✅               |
| [[Submissions]]          | ❌     | ✅   | ❌    | ✅       | ❌               |
| [[Manage Submissions]]   | ❌     | ❌   | ✅    | ❌       | ✅               |
| [[Security]]             | ❌     | ❌   | ❌    | ✅       | ✅               |
| [[About]]                | ✅     | ✅   | ✅    | ✅       | ✅               |
| [[FAQ]]                  | ✅     | ✅   | ✅    | ✅       | ✅               |
| [[Feedback]]             | ❌     | ✅   | ❌    | ✅       | ❌               |
| User Profile         | ❌     | ✅   | ✅    | ✅       | ✅               |
| Logout              | ❌     | ✅   | ✅    | ✅       | ✅               |


<br>

### Shared Navigation (Visible to All Users)

#### Header (Top Navigation Bar)

- LA City logo → links to official City of Los Angeles website  
- City Services  
- City Directory  

<details>
<summary>View Screenshot (Header Navigation)</summary>

<img width="2466" alt="Image" src="https://github.com/user-attachments/assets/de497f24-6b51-409a-8766-020a714fb35a" />

</details>

<br>

#### Footer (Bottom Navigation)

- Terms and Conditions  
- Privacy Policy  
- Glossary  
- Checklist  

<details>
<summary>View Screenshot (Footer Navigation)</summary>

<img width="2468" alt="Image" src="https://github.com/user-attachments/assets/a794d63e-e934-436b-bf86-617f307d9b31" />

</details>

<br>

### Role: Visitor (Not Logged In)

Navigation visibility:

**Will see:**
- Create TDM Plan
- About  
- FAQ  
- Login  

**Will NOT see:**
- My TDM Plans  
- Submissions  
- Manage Submissions  
- Security  
- Feedback  
- User Profile  
- Logout  

<details>
<summary>View Screenshot (Visitor)</summary>

<img width="2465" alt="Image" src="https://github.com/user-attachments/assets/b024e568-ae50-4d73-89c9-b87ca925d44d" />

</details>

<br>

### Role: User

Navigation visibility:

**Will see:**
- My TDM Plans  
- Create TDM Plan
- Submissions  
- About  
- FAQ  
- Feedback  
- User Profile (Hello, {User Name})  
- Logout  

**Will NOT see:**
- Manage Submissions  
- Security  



<details>
<summary>View Screenshot (User)</summary>

<img width="2470" alt="Image" src="https://github.com/user-attachments/assets/c1b36ec0-0a04-4119-8dde-1abc31985188" />

</details>

<br>

### Role: Admin

Navigation visibility:

**Will see:**
- My TDM Plans 
- Create TDM Plan  
- Manage Submissions  
- About  
- FAQ  
- User Profile (Hello, {User Name})  
- Logout  

**Will NOT see:**
- Submissions  
- Security  
- Feedback  

<details>
<summary>View Screenshot (Admin)</summary>

<img width="2469" alt="Image" src="https://github.com/user-attachments/assets/a480d470-a244-493c-8248-a8aac4f6e4e1" />

</details>

<br>

### Role: Security

Navigation visibility:

**Will see:**
- My TDM Plans  
- Create TDM Plan
- Security  
- Submissions  
- About  
- FAQ  
- Feedback  
- User Profile (Hello, {User Name})  
- Logout  

**Will NOT see:**
- Manage Submissions  

<details>
<summary>View Screenshot (Security)</summary>

<img width="2471" alt="Image" src="https://github.com/user-attachments/assets/0b8d5cf4-dfd3-4a1f-8037-2c733c2822e2" />

</details>

<br>

### Role: Admin + Security

Navigation visibility:

**Will see:**
- My TDM Plans 
- Create TDM Plan
- Security  
- Manage Submissions  
- About  
- FAQ  
- User Profile (Hello, {User Name})  
- Logout  

**Will NOT see:**
- Submissions  
- Feedback  

<details>
<summary>View Screenshot (Admin + Security)</summary>

<img width="2472" alt="Image" src="https://github.com/user-attachments/assets/131640fc-7c00-44a3-b1c1-974c0f0fc77a" />

</details>

<br>


### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/
- Prod URL: https://tdm.ladot.lacity.org/
- GitHub location: Code Search Results for [repo:hackforla/tdm-calculator "header"](https://github.com/search?q=repo%3Ahackforla%2Ftdm-calculator+header&type=code) and [repo:hackforla/tdm-calculator "footer"](https://github.com/search?q=repo%3Ahackforla%2Ftdm-calculator+footer&type=code) - both of these will show things with similar names (e.g., columnheader and PDFfooter)
- Figma Design: 
  - WIKI [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Figma [TDM Calculator Figma Pages and Structure, Full Design System, Navigation] 
  - Figma [TDM Calculator Figma Pages and Structure, User-Facing Screens, Navigation] 
  - Figma [TDM Calculator Figma Pages and Structure, Admin-Facing Screens, Navigation]
  - Figma [TDM Calculator Figma Pages and Structure, Security-Facing Screens, Navigation]
  - Figma [TDM Calculator Handoff, Admin-Facing Screens

### Issue label
- [label:"p-feature: navigation" on Issue tab](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20navigation%22)
- [label:"p-feature: navigation" on Project Board](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+navigation%22)

### Screen shots of page

### Technical Details

### Files that mention Checklist and how they interact

#### Core Files

#### Other files