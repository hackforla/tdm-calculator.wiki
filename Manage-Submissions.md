### Manage Submissions
- This is an admin-only page, where admins can find all the snapshots submitted by users or other admins to LADOT.
- Admins can view or edit the details, and view the change log/history of each of the submitted snapshots.
- Submissions are created from the [[My Projects]] or [[Create Projects]] pages.


### Available Information
Submissions are visualized in a table with the following columns:
- **ID** — unique submission identifier  
- **Project Name** — clickable link to the related project  
- **Created By** — username of the user who submitted the snapshot
- **Level** — project level  
- **DRO** — district (e.g., Central, Valley, West LA) 
- **Assignee** — assigned LADOT staff   
- **Assigned** — date staff was assigned
- **Invoice Status** — billing status (e.g., Not Sent, Sent, Paid)
- **Invoice Paid Date** — date the invoice was paid (when applicable) 
- **On Hold** — indicates whether the submission is currently on hold 
- **Approval Status** — current approval state of the submission (e.g., Pending, Terminated, Withdrawn, Denied, Approved, Approved with Conditions)
- **Admin Notes** — any information the admin might want to retain (if available)
- **CofO Date** — certificate of Occupancy date (when applicable)

- **Date Submitted** — submission date (to be added in issue [#2965](https://github.com/hackforla/tdm-calculator/issues/2965))


### Features

#### Search and Filtering
- Users can search submissions by Project Name, Created By, Assignee. (to be addressed in issue [#3034](https://github.com/hackforla/tdm-calculator/issues/3034))
- Users can filter and sort submissions using table column filters.
- Filters and sorting can be cleared using **Reset Filters/Sort**.

#### Navigation
- Clicking the Project Name opens the related project to calculator, page 5 (project summary).
- Pagination and items-per-page controls are available at the bottom of the table.

### What Users Can Do

- View and Edit all their submitted snapshots by themselves and all users
- View change log for each submission
- Search, filter, and sort submissions
- Open related projects for more details
- Add admin notes to any submission

### What Users Cannot Do

- Create a new submission
- Delete a submission

To submit a new snapshot, users must navigate to [[My Projects]] and submit from the project workflow. 

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/managesubmissions
- Prod URL: https://tdm.ladot.lacity.org/managesubmissions
- GitHub location: [Code Search Results for repo:hackforla/tdm-calculator manage submission](https://github.com/search?q=repo%3Ahackforla%2Ftdm-calculator+submission&type=code)
- Figma Design: 
  - WIKI [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Figma [TDM Calculator Figma Pages and Structure, User-Facing Screens, Submissions](https://www.figma.com/design/nD9QK56Mzq7xNSaSUoeGx0/TDM-Calculator?node-id=18598-3101&t=bkFVWLosYmjvwBdS-0)
  - Figma [TDM Calculator Handoff, User-Facing Screens](https://www.figma.com/design/cndwYJou6x5Sz0dGVVPgwT/TDM-Calculator-Handoff?node-id=184-1464&t=BP3opYtKElgmHxR7-0)

### User Access
- Requires sign in: TRUE
- Can access page directly from URL: FALSE
- User Profile Required for Submissions page: Admin
   - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)

### Issue label
- Issue Label on Issue tab: [p-feature: Manage Submissions](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Manage%20Submissions%22)
- Issue label on Project Board: [p-feature: Manage Submissions](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+Submissions+and+process%22)

### Screen shots of page

<img width="1920" height="873" alt="image" src="https://github.com/user-attachments/assets/e734108a-eeba-4467-bb4e-f515907c9597" />

### Technical Details

### Files that mention Checklist and how they interact
#### Core Files


#### Other files
