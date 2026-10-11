### Manage Submissions
- This is an admin-only page, where admins can find all the snapshots submitted by users to LADOT.
- Admins can view or update workflow details, and view the change log/history of each of the submitted snapshots.
- TDM Plans are created from the [[Create TDM Plans]] pages. Submissions are made from [[My TDM Plans]] and Page 5 of the [[Create TDM Plans]] wizard.


### Available Information
Submissions are visualized in a table with the following columns:
- **ID** — unique submission identifier  
- **TDM Plans Name** — clickable link to the related TDM Plan
- **Created By** — username of the user who submitted the snapshot
- **Level** — Development project level  
- **DRO** — district (e.g., Central, Valley, West LA) 
- **Submitted** — submission date
- **Assignee** — assigned LADOT staff   
- **Assigned** — date staff was assigned
- **Invoice Status** — billing status (e.g., Not Sent, Sent, Paid)
- **Invoice Paid** — date the invoice was paid (when applicable) 
- **On Hold** — indicates whether the submission is currently on hold 
- **Approval Status** — current approval state of the submission (e.g., Pending, Terminated, Withdrawn, Denied, Approved, Approved with Conditions)
- **Admin Notes** — any information the admin might want to retain (if available)
- **C of O** — certificate of Occupancy date (when applicable)



### Editable Workflow Details
The following fields are available for the admin to edit:
- DRO
- Staff Assigned
- Assigned On
- Invoice Status
- Invoice Paid Date
- On Hold
- Approval Status
- Certificate of Occupancy Date / CofO Date

### Features

#### Search and Filtering
- Users can search submissions by TDM Plan Name, Development Project Name, Created By, Assignee.
- Users can filter and sort submissions using table column filters.
- Filters and sorting can be cleared using **Reset Filters/Sort** button.

#### Navigation
- Clicking the TDM Plan Name opens the related TDM Plan to calculator, page 5 (TDM Plan summary).
- Pagination and items-per-page controls are available at the bottom of the table.
- Clicking the pencil icon at the leftmost position in a row opens up the "Edit Submission Status" modal, which contains editable fields for the process details and admin notes. _Note: Admin notes can also be accessed from the "Admin Notes" column._
- Clicking the bulleted list icon next to the pencil icon opens up the "Submission Log" modal, containing the change log for the respective line item.

### What Users (Admins) Can Do

- View and Edit all their submitted snapshots by users
- View change log for each submission
- Search, filter, and sort submissions
- View TDM Plan details (as appears in summary page 5)
- Add admin notes to any submission and edit process details by clicking the pencil icon

### What Users (Admins) Cannot Do

- Delete a submission
- Create a submission. To submit a new snapshot, users must navigate to [[My TDM Plans]] and submit from the three dot action menu Submit Snapshot workflow. 

Note: While Admins CAN create snapshots, they will not create TDM Plans for any purpose other than testing. 

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/managesubmissions
- Prod URL: https://tdm.ladot.lacity.org/managesubmissions
- GitHub location: Code Search Results for [repo:hackforla/tdm-calculator "manageSubmission"](https://github.com/search?q=repo%3Ahackforla%2Ftdm-calculator+manageSubmissions&type=code) and [repo:hackforla/tdm-calculator "manage submissions"](https://github.com/search?q=repo%3Ahackforla%2Ftdm-calculator+%22manage+submissions%22&type=code)
- Figma Design: 
  - WIKI [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Figma [TDM Calculator Figma Pages and Structure, Admin-Facing Screens, Manage Submissions](https://www.figma.com/design/nD9QK56Mzq7xNSaSUoeGx0/TDM-Calculator?node-id=26191-3902&t=uqbXV0qUQFuzXmmd-4)
  - Figma [TDM Calculator Handoff, Admin-Facing Screens](https://www.figma.com/design/cndwYJou6x5Sz0dGVVPgwT/TDM-Calculator-Handoff?node-id=101-3&p=f&t=zDgglIv3n5k2uCSA-0) (Note: This does not have the Manage Submissions frame yet)

### User Access
- Requires sign in: TRUE
- Can access page directly from URL: FALSE
- User Profile Required for Submissions page: Admin 
   - To see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)

### Issue label
- Issue Label on Issue tab: [p-feature: Manage Submissions](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Manage%20Submissions%22)
- Issue label on Project Board: [p-feature: Manage Submissions](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+Manage+Submissions%22)

### Screen shots of page

#### Manage Submissions Main Screen
##### With horizontal scroll
<img width="1920" alt="Image" src="https://github.com/user-attachments/assets/cf1d2c30-e2d5-45e8-bbb8-badd7032f8b5" />

##### All column view
<img width="1920" alt="Image" src="https://github.com/user-attachments/assets/2aad8547-9c5a-4b68-9a82-b5948bf88793" />

#### Edit Submission Modal
<img width="1300" alt="Image" src="https://github.com/user-attachments/assets/4c28fa5a-932a-4760-99aa-a8d37ae9c9ca" />

#### Change Log Modal
<img width="1920" alt="Image" src="https://github.com/user-attachments/assets/8b865925-49ac-4121-89ab-5df4778b0e60" />


### Technical Details

### Files that mention Checklist and how they interact
#### Core Files


#### Other files
