### Feedback Form
- Feedback page will allow a user without admin rights to log any issues/concerns or questions they have and our team will get back to you as soon as possible.
- To access feedback page, you need to be a registered non admin user.  The user should also be able to select one or more of their TDM Plans that they have concerns with.

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/feedback
- Prod URL: https://tdm.ladot.lacity.org/feedback
- GitHub location: 
- Figma Design: 
  - Wiki: [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Design Figma: [TDM Calculator Figma Pages, User Facing Screens, Feedback](https://www.figma.com/design/nD9QK56Mzq7xNSaSUoeGx0/TDM-Calculator?node-id=18598-1551&t=us56L27sVS6jUSJw-0)
  - Handoff Figma: 
    - [TDM Calculator Handoff, All Pages Overview, Feedback](https://www.figma.com/design/cndwYJou6x5Sz0dGVVPgwT/TDM-Calculator-Handoff?node-id=184-636&t=G1tv4A7Wbk9j9dbd-0)
    - [TDM Calculator Handoff, User Facing Screens, Feedback](https://www.figma.com/design/cndwYJou6x5Sz0dGVVPgwT/TDM-Calculator-Handoff?node-id=116-1486&t=CeL5eSd6VZOw5dYZ-1)

### User Access
- Requires sign in: TRUE
- Can access page directly from URL: TRUE
- User Profile Required for Feedback page: user
   - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)

### Issue label
- Issue Label on Issue tab: [p-feature: Feedback](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Feedback%22)
- Issue label on Project Board: [p-feature: Feedback](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+Feedback%22)

### Screen shots of page
<img width="955" alt="image" src="https://github.com/hackforla/tdm-calculator/assets/167944477/a9d40a19-b198-4ebe-90a3-f508c463e1b2">

### Technical Details

The main React component is [here.](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Feedback/FeedbackPage.jsx)

The Feedback main menu item will only show if the user is not logged in as an admin user.
If the user is logged in as a non-admin user, the page will execute the Web API GET request to /projects to get all the TDM Plans belonging to the user and display their TDM Plans in the grid on the page.  The user may select one or more of these TDM Plans to tie their feedback to specific TDM Plan(s), if appropriate.

If the user fills out the form and presses the Submit button, a POST request will be sent to the Web API server url /api/feedbacks. This will
* Insert a record in the Feedback table, 
* Send an email to the email address specified in the configuration variable `EMAIL_PUBLIC_COMMENT_LA_CITY`,.
* If the checkbox labeled `Would you like your comment to also be delivered to the website team?` is checked, also send an email to the email address specified in the configuration variable `EMAIL_PUBLIC_COMMENT_WEB_TEAM`.

