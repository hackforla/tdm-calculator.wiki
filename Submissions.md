### Submissions
- Users will find all the snapshots they submitted under the Submissions tab.
- This page provides a read-only view of snapshots that have already been submitted to LADOT.
- Submissions are created from the [[My TDM Plans]] or [[Create TDM Plans]] pages, not from this page.
- Users can track the status and review progress of each submitted snapshot.


### Available Information
Submissions are visualized in a table with the following columns:
- **ID** — unique submission identifier  
- **TDM Plans Name** — clickable link to the related TDM Plans 
- **Address** — Development Project address  
- **Date Submitted** — submission date  
- **Status Updated** — last update to the submission status  
- **Level** — TDM Plans level  
-  **DRO** — district (e.g., Central, Valley, West LA)    
- **Staff Assigned** — assigned LADOT staff (when applicable)  
- **Assigned Date** — date staff was assigned (when applicable) 
- **Invoice Status** — billing status (e.g., Not Sent, Sent, Paid)
- **Invoice Paid Date** — date the invoice was paid (when applicable) 
- **On Hold** — indicates whether the submission is currently on hold 
- **Approval Status** — current approval state of the submission (e.g., Pending, Terminated, Withdrawn, Denied, Approved, Approved with Conditions)
- **CofO Date** — certificate of Occupancy date (when applicable)

### Features

#### Search and Filtering
- Users can search submissions by Name, Address, Owner Name, or Assignee Name.
- Users can filter and sort submissions using table column filters.
- Filters and sorting can be cleared using **Reset Filters/Sort**.

#### Navigation
- Clicking the TDM Plans Name opens the related TDM Plans to calculator, page 5 (TDM Plans summary).
- Pagination and items-per-page controls are available at the bottom of the table.

### What Users Can Do

- View all their submitted snapshots
- Track submission and review status
- Search, filter, and sort submissions
- Open related TDM Plans for more details

### What Users Cannot Do

- Create a new submission
- Edit or delete a submission

To submit a new snapshot, users must navigate to [[My TDM Plans]] and submit from the three dot action menu from the end of that TDM Plan's row.

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/submissions
- Prod URL: https://tdm.ladot.lacity.org/submissions
- GitHub location: [Code Search Results for repo:hackforla/tdm-calculator submission](https://github.com/search?q=repo%3Ahackforla%2Ftdm-calculator+submission&type=code)
- Figma Design: 
  - Wiki: [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Design Figma: [TDM Calculator Figma Pages, User Facing Screens, Submissions](https://www.figma.com/design/nD9QK56Mzq7xNSaSUoeGx0/TDM-Calculator?node-id=18598-3101&t=bNUx1DxjkoxG5a8U-0)
  - Handoff Figma: [TDM Calculator Handoff, User Facing Screens, Submissions](https://www.figma.com/design/cndwYJou6x5Sz0dGVVPgwT/TDM-Calculator-Handoff?node-id=184-1464&t=1bML4cexVH91N3FS-0)

### User Access
- Requires sign in: TRUE
- Can access page directly from URL: FALSE
- User Profile Required for Submissions page: user/security admin
   - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)

### Issue label
- Issue Label on Issue tab: [p-feature: Submissions and process](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Submissions%20and%20process%22)
- Issue label on Project Board: [p-feature: Submissions and process](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+Submissions+and+process%22)

### Screen shots of page

<img width="2468" alt="Screenshot 2026-01-26 162406" src="https://github.com/user-attachments/assets/767d3892-22f5-4f2e-8dd6-dde744f1a3a9" />

### Technical Details

### Files that mention Checklist and how they interact
#### Core Files


#### Other files
