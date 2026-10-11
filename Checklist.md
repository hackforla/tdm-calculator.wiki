### Checklist Dialog box
- Checklist Dialog box will list all the documents that user may need while working on creating TDM Plans.
- It pops up when you visit the site the first time, and can be accessed from the footer.

### URLS
- Dev URL: http://tdm-dev.azurewebsites.net/ (shows up when you first visit the site, but not after you dismiss it)
- Dev URL: https://tdm-dev.azurewebsites.net/checklist
- Prod URL: https://tdm.ladot.lacity.org/
- GitHub location: [Code Search Results for repo:hackforla/tdm-calculator checklist ](https://github.com/search?q=repo%3Ahackforla%2Ftdm-calculator+checklist&type=code) - see Technical Details below for more information
- Figma Design: 
  - WIKI [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Figma [TDM Calculator Figma Pages and Structure, User-Facing Screens, Checklist]
  - Figma [TDM Calculator Handoff, User-Facing Screens, Checklist]
  
### User Access
- Requires sign in: FALSE
- Can access page directly from URL: TRUE
- User Profile Required for Checklist page: visitor (not logged in)
   - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)

### Issue label
- [label:"p-feature: Checklist" on Issue tab](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Checklist%22) 
- [label:"p-feature: Checklist" on Project Board](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Checklist%22)

### Screen shots of page
<img width="1266" alt="image" src="https://github.com/user-attachments/assets/17c192e8-70c2-46ef-9069-ad3c6bdde526" />



### Technical Details
This is [static JSX content](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Checklist/ChecklistContent.jsx).

The user accesses this content via a [modal dialog](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Checklist/ChecklistModal.jsx) from the "Checklist" link in the application footer.

The same content can also be accessed as a stand-alone page from the path `/checklist`, using the [ChecklistPage component](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Checklist/ChecklistPage.jsx). This is not currently accessible from any sort of menu in the application, but is used by the FAQ page in the answer to the question "What do I need to prepare to get started?".

### Files that mention Checklist and how they interact
#### Core Files
- Checklist Modal Controls
  - https://github.com/hackforla/tdm-calculator/blob/main/client/src/components/Checklist/ChecklistModal.jsx
- Checklist Modal Content
  - https://github.com/hackforla/tdm-calculator/blob/main/client/src/components/Checklist/ChecklistContent.jsx
- Checklist Modal Styling
   - https://github.com/hackforla/tdm-calculator/blob/main/client/src/components/Checklist/ChecklistModal.css
- When the user arrives at the site, and the view is assembled (based on prior actions, like previously viewing the checklist, it makes sure the Checklist is included or not included
  - [https://github.com/hackforla/tdm-calculator/blob/main/client/src/components/Layout/ClientAreaLayout.jsx](https://github.com/hackforla/tdm-calculator/blob/9a99cfedd30779dce83987dce9eb8603b28d3598/client/src/components/Layout/ClientAreaLayout.jsx#L31)
- The overall Application, controls routing
   - [https://github.com/hackforla/tdm-calculator/blob/main/client/src/App.js](https://github.com/hackforla/tdm-calculator/blob/74f2f4bc75b1dee77d4d52f4ae68121c4eb23911/client/src/App.js#L21)

#### Other files
- Landing pages (no longer in use, saving in case we need to bring back)
   - [https://github.com/hackforla/tdm-calculator/blob/main/client/src/components/LandingPage/LandingPageSectionIntroducing.jsx](https://github.com/hackforla/tdm-calculator/blob/9a99cfedd30779dce83987dce9eb8603b28d3598/client/src/components/LandingPage/LandingPageSectionIntroducing.jsx#L4)
   - [https://github.com/hackforla/tdm-calculator/blob/main/client/src/components/LandingPage/LandingPageSectionMockUp.jsx](https://github.com/hackforla/tdm-calculator/blob/9a99cfedd30779dce83987dce9eb8603b28d3598/client/src/components/LandingPage/LandingPageSectionMockUp.jsx#L5)
  - Checklist Icon (only referenced in the Landing page files above)
     - https://github.com/hackforla/tdm-calculator/blob/main/client/src/images/checklist.svg?plain=1

- Populating FAQ (these files are not needed once the migration happens and can be deleted)
   - [https://github.com/hackforla/tdm-calculator/blob/main/server/db/migration/V20221127.2030__populate_initial_faqs_1280.sql](https://github.com/hackforla/tdm-calculator/blob/9a99cfedd30779dce83987dce9eb8603b28d3598/server/db/migration/V20221127.2030__populate_initial_faqs_1280.sql#L40)
  - [https://github.com/hackforla/tdm-calculator/blob/main/server/db/migration/V20221201.1517__populate_initional_faqs_take2_1280.sql](https://github.com/hackforla/tdm-calculator/blob/9a99cfedd30779dce83987dce9eb8603b28d3598/server/db/migration/V20221201.1517__populate_initional_faqs_take2_1280.sql#L31)
  - [https://github.com/hackforla/tdm-calculator/blob/main/server/db/migration/V20230121.1505__populate_initional_faqs_take3_1280.sql](https://github.com/hackforla/tdm-calculator/blob/9a99cfedd30779dce83987dce9eb8603b28d3598/server/db/migration/V20230121.1505__populate_initional_faqs_take3_1280.sql#L30)
  - [https://github.com/hackforla/tdm-calculator/blob/main/server/db/migration/V20240204.2230__repopulate_faqcategory_table_1280.sql](https://github.com/hackforla/tdm-calculator/blob/9a99cfedd30779dce83987dce9eb8603b28d3598/server/db/migration/V20240204.2230__repopulate_faqcategory_table_1280.sql#L8)


