### Navigation
This page documents which pages, features, and navigation items are visible to each user type and login state in the TDM Calculator.

It is intended to support QA, user support, security review, design, development, and product work by providing a role-based reference for navigation visibility and access.

This page includes:
- user types and login states
- navigation items visible to each user type
- shared navigation visible to all users
- role-based visibility and access differences
- relevant nuances or exceptions

User permissions are layered. So depending on user they see different top menu items:

- **Visitor** (not logged in): permissions they will/wont see the following:
   - will see: Create Project
   - will see: About
   - will see: FAQ
   - will see: Login
   - won't see: My Projects
   - won't see: Submissions
   - won't see: Manage Submissions
   - won't see: Security
   - won't see: Feedback
   - won't see: Hello, {User Name}
   - won't see: Logout
   
<details>
<summary>View screenshot – Visitor</summary>
<img width="2465" alt="Image" src="https://github.com/user-attachments/assets/b024e568-ae50-4d73-89c9-b87ca925d44d" />
</details>
<br>

- logged in **User**: permissions they will/wont see the following:
   - will see: My Projects
   - will see: Create Project
   - will see: Submissions
   - will see: About
   - will see: FAQ 
   - will see: Feedback
   - will see: Hello, {User Name}
   - will see: Logout
   - won't see: Manage Submissions
   - won't see: Security
   
<details>
<summary>View screenshot – User</summary>
<img width="2470" alt="Image" src="https://github.com/user-attachments/assets/c1b36ec0-0a04-4119-8dde-1abc31985188" />
</details>
<br>

- **Admin** user: permissions they will/wont see the following:
   - will see: My Projects
   - will see: Create Project
   - will see: Manage Submissions
   - will see: About
   - will see: FAQ
   - will see: Hello, {User Name}
   - will see: Logout
   - won't see: Submissions
   - won't see: Security
   - won't see: Feedback

<details>
<summary>View screenshot – Admin</summary>
<img width="2469" alt="Image" src="https://github.com/user-attachments/assets/a480d470-a244-493c-8248-a8aac4f6e4e1" />
</details>
<br>

- **Security** user permissions they will/wont see the following: 
  - will see: My Projects
  - will see: Create Project
  - will see: Security
  - will see: Submissions
  - will see: About
  - will see: FAQ
  - will see: Feedback
  - will see: Hello, {User Name}
  - will see: Logout
  - won't see: Manage Submissions

<details>
<summary>View screenshot – Security</summary>
<img width="2471" alt="Image" src="https://github.com/user-attachments/assets/0b8d5cf4-dfd3-4a1f-8037-2c733c2822e2" />
</details>
<br>

- if the user has both **Admin** and **Security** permissions, they will/won't see the following:
  - will see: My Projects
  - will see: Create Project
  - will see: Security
  - will see: Manage Submissions
  - will see: About
  - will see: FAQ
  - will see: Hello, {User Name}
  - will see: Logout
  - won't see: Submissions
  - won't see: Feedback
  
<details>
<summary>View screenshot – Admin+ Security</summary>
<img width="2472" alt="Image" src="https://github.com/user-attachments/assets/131640fc-7c00-44a3-b1c1-974c0f0fc77a" />
</details>
<br>

All users will see
- LA City nav bar, which includes the following:
   - [LA CITY LOGO] An Official Website of the City of Los Angeles
   - City Services (link)
   - City Directory (link)
   
 <details>
<summary>View screenshot – Nav bar</summary> 
<img width="2466" alt="Image" src="https://github.com/user-attachments/assets/de497f24-6b51-409a-8766-020a714fb35a" />
</details>
<br>

- Bottom nav, which includes the following links
   - Terms and Conditions
   - Privacy Policy
   - Glossary
   - Checklist
   
<details>
<summary>View screenshot – Bottom nav</summary>
<img width="2468" alt="Image" src="https://github.com/user-attachments/assets/a794d63e-e934-436b-bf86-617f307d9b31" />
</details>
<br>

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/
- Prod URL: https://tdm.ladot.lacity.org/
- GitHub location: [repo:hackforla/tdm-calculator "Archived Accounts"](https://github.com/search?q=repo%3Ahackforla%2Ftdm-calculator+Navigation&type=code)
- Figma Design: 
  - WIKI [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Figma [TDM Calculator Figma Pages and Structure, User-Facing Screens]
  - Figma [TDM Calculator Handoff, User-Facing Screens]

### Issue label
- [label:"p-feature: navigation" on Issue tab](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20navigation%22)
- [label:"p-feature: navigation" on Project Board](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+navigation%22)

### Screen shots of page

### Technical Details

### Files that mention Checklist and how they interact

#### Core Files

#### Other files