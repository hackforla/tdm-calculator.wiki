### My Projects (now called My TDM Plans)
- User will find all of their saved projects under My Projects tab.
- They have an ability to select one project and can export as CSV, print or create a Duplicate of the project to edit it. If you are admin, then user will be able to see all the projects created by you as well as other users but will not have permission to disable the visibility or delete the projects create by others users. If you are Security user or user, you will have access to view your projects but not other user projects.
- Users have the ability to search and filter by project type, status, visibility, project name, address, author, alternative number, created on date and modified on date parameters.
- User can customize projects on single page based on items per page selection at the bottom which has different selections i.e. 10,25,50,100 and All.

### Features

#### Table Display: My Projects are shown in a table with the following fields:
- Visibility
- Status
- ID
- Project Name
- Address
- Alt No.
- Created By
- Created On
- Last Saved (default sort)
- Submitted
- DRO
- Project Options
- No Saved Projects

#### Data Exports
- Printing of projects to PDF
- Exporting of projects to a .CSV

#### Other
- Duplication of projects
- Convert to Snapshot (to freeze a project, you convert it to a snapshot)
- Rename Snapshot
- Delete projects
- Restore Projects

#### Collaboration
- Share Snapshots (share with 3rd parties who will need to become users in order to see)
- Submit Snapshot (to LADOT)

#### Search and Filtering
- Users can search submissions by: [ADD WHAT YOU CAN SEARCH FOR IN THE SEARCH BOX]
- Users can filter and sort submissions using table column filters.
- Filters and sorting can be cleared using Reset Filters/Sort.
- Hiding Projects
- Pagination and Items per page
- View Deleted Projects (in design/dev)

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/projects
- Prod URL: https://tdm.ladot.lacity.org/projects
- GitHub location: 
- Figma Design: 
  - WIKI [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Figma [TDM Calculator Figma Pages and Structure, User-Facing Screens]
  - Figma [TDM Calculator Handoff, User-Facing Screens]

### User Access
- Requires sign in: TRUE
- Can access page directly from URL: FALSE
- User Profile Required for My Projects page: user/admin/security admin
   - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)


### Issue label
- Issue Label on Issue tab: [p-feature: My Projects](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20My%20Projects%22)
- Issue label on Project Board: [p-feature: My Projects](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+My+Projects%22)

### Screen shots of page
<img width="1796" alt="image" src="https://github.com/user-attachments/assets/d14a96dc-4c8c-4a7d-83ed-2faebcecce4e" />


### Technical Details
[Add details that any developer would need to know.  e.g., what end points does it use, how does it interact with scripts, etc.]