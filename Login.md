### Login
- Users log into the application
- Once user is logged in it will allow user to work on and save TDM Plans.
- Has links to other pages
   - [Forgot Password](https://github.com/hackforla/tdm-calculator/wiki/Forgot-Password)
   - [Create Account](https://github.com/hackforla/tdm-calculator/wiki/Registration)

### URLs
- Dev URL: https://tdm-dev.azurewebsites.net/login
- Prod URL: https://tdm.ladot.lacity.org/login
- Figma Design: 
  - Wiki: [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Design Figma: 
    - [TDM Calculator Figma Pages, User-Facing Screens, Login/Continue](https://www.figma.com/design/nD9QK56Mzq7xNSaSUoeGx0/TDM-Calculator?node-id=18598-1781&t=PLKm6nfllWJ0Gn8o-1)
  - Handoff Figma: 
    - [TDM Calculator Handoff, All Pages Overview, Login/Continue](https://www.figma.com/design/cndwYJou6x5Sz0dGVVPgwT/TDM-Calculator-Handoff?node-id=114-2002&t=dl9mbIZeiartKbnd-1)
    - [TDM Calculator Handoff, User Facing Screens, Login/Continue](https://www.figma.com/design/cndwYJou6x5Sz0dGVVPgwT/TDM-Calculator-Handoff?node-id=184-1441&t=gWE1FMDOXoJsIBQT-0)

### User Access
- Requires sign in: FALSE
- Can access page directly from URL: TRUE
- User Profile Required for Login page: visitor (not logged in)
   - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)

### Issue label
- Issue Label on Issue tab: [p-feature: Login](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Login%22)
- Issue label on Project Board: [p-feature: Login](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+Login%22)

### Screen shots of page
<img width="957" alt="image" src="https://github.com/hackforla/tdm-calculator/assets/167944477/58ecdd43-8c6a-4f89-a1ba-57a6f766d2b5">

### Technical Details

#### Application Structure

- The overall Application, controls routing
[App.js](https://github.com/hackforla/tdm-calculator/blob/74f2f4bc75b1dee77d4d52f4ae68121c4eb23911/client/src/App.js#L26)

- In [index.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/index.jsx#L13) loginEvent is a placeholder, intended to be triggered later in the application's code to track successful or attempted logins.

- In [roles.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Roles.jsx#L120) if the user isn't logged in (gets a "not authorized" error), they are sent to the login page.

#### Authorization
- This is Login form component [Login.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Authorization/Login.jsx).
This provides a login form for users to access the application.

- In [confirmemail.jsx - L36](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Authorization/ConfirmEmail.jsx#L36)
[confirmemail.jsx - L45](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Authorization/ConfirmEmail.jsx#L45)  after a user confirms their email via a link, it automatically redirects them to the login page, pre-filling their email address.

- [logout.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Authorization/Logout.jsx#L10) redirects to the "/login" page after the logout

- [register.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Authorization/Register.jsx#L237) refers to a link that, when clicked, will navigate the user to the “/login” route, allowing them to access the login form.

- [resetpassword.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Authorization/ResetPassword.jsx#L123)
 redirects to the login page

#### Login in Layout
- [NavBar.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Layout/NavBar.jsx)
imports NavBarLogin, It refers to the functionality and display elements handled by the separate NavBarLogin component, which is included in this navigation bar.

- [NavBarLogin.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Layout/NavBarLogin.jsx)
 handles user login status in the navigation bar by showing a "Login" link for logged-out users (with a tooltip on the calculation page) and a greeting with a "Logout" link for logged-in users.

#### LoginId

- [ProjectsDropdown.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Dropdown/ProjectsDropdown.jsx#L44) loginId refers to the unique identifier of the user who created or is associated with a specific TDM Plan.

- [ProjectList.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Feedback/ProjectList.jsx#L135)
loginId represents the unique identifier of the user associated with each listed TDM Plan

- [PdfFooter.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/PdfPrint/PdfFooter.jsx#L54)
refers to the unique identifier of the user who is associated with the specific TDM Plan being displayed in the PDF footer.

- [MultiProjectToolbarMenu.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Projects/MultiProjectToolbarMenu.jsx#L88)
loginId refers to the unique identifier of the user who created a specific TDM Plan, used to determine if the currently logged-in user is the owner of that TDM Plan.

- [ProjectContextMenu.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/Projects/ProjectContextMenu.jsx#L71)
loginId refers to the unique identifier of the user who created the specific TDM Plan, used to determine if the currently logged-in user (account?.id) is the owner of that TDM Plan and therefore has permission to perform certain actions (like renaming or deleting the snapshot).

- [SubmitSnapshotPage.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/SubmitSnapshot/SubmitSnapshotPage.jsx#L67)
"Login" here is used to retrieve the logged-in user's email for error handling and to filter the displayed TDM Plan to only those associated with that user's loginId.

#### ProjectWizard(mainly uses loginId)
- [TdmCalculationContainer.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/ProjectWizard/TdmCalculationContainer.jsx#L87)
when User's session has expired, to let React know they are logged out and redirect to the login page
This code redirects the user to the login page if it tries to fetch a TDM Plan and gets a "not found" error, suggesting they might not be logged in or authorized.

- [TdmCalculationWizard.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/ProjectWizard/TdmCalculationWizard.jsx)
If a user tries to access a specific TDM Plan without being logged in, this code sends them to the login page first.

- [WizardFooter.jsx](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/ProjectWizard/WizardFooter.jsx#L150)
"Login" here provides the ID of the currently logged-in user to determine how to display the TDM Plan's snapshot status.

- ProjectSummary.jsx but it does not exist in this path on github.
On my local machine code ”Login" refers to loginId, which is the identification number of the user who created this TDM Plan, used as a property passed to this summary component.

#### Hooks

- [useCheckedProjectsStatusData.js](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/hooks/useCheckedProjectsStatusData.js)
“login" refers to retrieving and checking if the loginId (the ID of the user who created the TDM Plan) is the same across all the currently selected TDM Plans.

- [useErrorHandler.js](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/hooks/useErrorHandler.js#L15)
If your session has expired, log in again.

#### Client Services

- [account.service.js](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/services/account.service.js#L57)
"login" refers to the function that makes an HTTP POST request to the /api/accounts/login endpoint on the server, sending the user's email and password to authenticate them and receive a response containing their login status and user information.

- [project.service.js](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/services/project.service.js#L71)
"login" refers to loginId, which is sent as part of the request body when updating a TDM Plan's DRO ID.

#### Documentation

- [local-database.md](https://github.com/hackforla/tdm-calculator/blob/develop/docs/old/local-database.md) documentation file
To connect with Azure Data Studio mentions Authentication Type: SQL Login

#### Reports
- [report.html](https://github.com/hackforla/tdm-calculator/blob/develop/server/report.html)
"logins" is part of the description "sample TDM Plan and logins", indicating that the associated SQL script manages data related to both a sample TDM Plan and user logins.

- [report.json](https://github.com/hackforla/tdm-calculator/blob/develop/server/report.json)
"logins" is part of the string value "sample TDM Plan and logins" assigned to the "description" key, indicating that the described database migration (version 0002) pertains to both a sample TDM Plan and user logins.

#### Tests

- [email.test.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/__tests__/email.test.js#L131)
(LoginId) Even though this is a test about sending emails, the loginId is included with the feedback data to identify which logged-in user sent the feedback, so the system knows who to attribute it to.

- [account.test.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/__tests__/account.test.js#L62)
"login" functionality is crucial for simulating user authentication against the application's /api/accounts/login endpoint. These tests verify both successful logins (for regular users and security admins) and unsuccessful attempts due to incorrect credentials or non-existent accounts, ensuring the login mechanism functions as expected.

Login acts similar in project.text.js and faqCategory.test.js:
- [faqCategory.test.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/__tests__/faqCategory.test.js#L48)
"login" in this test file refers to the action of authenticating users (regular user, admin, and security admin) to obtain JWT tokens which are then used to authorize subsequent API requests made during the tests.

- [project.test.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/__tests__/project.test.js#L51)
the `.post("/api/accounts/login").send({...})` calls simulate the process of a user or admin providing their email and password to gain access. If the credentials are correct, the server responds with a token that acts as proof of their logged-in status, allowing them to perform actions that require authentication.

#### App Controllers, Routes, Schemas

- [account.controller.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/app/controllers/account.controller.js#L114)
The login function handles user authentication by receiving credentials, verifying them with the accountService, and then either passing the authenticated user to the next stage or returning an error. This process is a crucial entry point, securing the application by ensuring only verified users can proceed to access protected resources and functionality.

- [project.controller.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/app/controllers/project.controller.js)
(LoginId)The login process authenticates users externally and makes their data available; this code uses that data from req.user to authorize TDM Plan access. It ensures that users can only view or modify TDM Plans they are permitted to, maintaining data security and access control.

- [account.routes.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/app/routes/account.routes.js)
Essentially, accountController.login checks who the user is, and jwtSession.login establishes how the user will be authenticated for future requests.

- [project.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/app/schemas/project.js)
(LoginId)it represents the ID of the user who is associated with a particular entity (in this case, an object with properties like name, address, etc.). It's used to link this data to a specific user in the system.

#### Server Services

- [account.service.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/app/services/account.service.js)
This code manages the storage of user data necessary for login, specifically retrieving user information by email and storing newly registered user details (including a hashed password). Functions like selectByEmail fetch data needed for authentication, while register prepares and stores that data.

- [feedback.service.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/app/services/feedback.service.js)
(LoginId)loginId is used to link the submitted feedback to the user who provided it, although the database insert doesn't directly use it.

- [project.service.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/app/services/project.service.js)
(LoginId)loginId is primarily used to control data access and enforce user permissions when querying or modifying TDM Plan data, ensuring that users only interact with TDM Plans related to them.

- [sendgrid-service.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/app/services/sendgrid-service.js#L81)
(LoginId)The loginId is used to figure out which TDM Plan the person sending feedback was working on, so that information can be included in the email that gets sent.

#### JWT
- [jwt-session.js](https://github.com/hackforla/tdm-calculator/blob/develop/server/middleware/jwt-session.js)
The login function is responsible for creating a user session upon successful authentication. It takes the user's information (email, ID, roles) from the request, generates a JSON Web Token (JWT) containing that information, and then sends that token back to the client as both a cookie and a JSON response.

#### Other

- privacypolicy.jsx, unauthorized.jsx, updateaccount.jsx, tdmauthprovider.jsx, app.scss, forgot-password.md, and register.md mention login information in their text/comments.

#### Here are the SQL files related to Login:
- [V0001__setup_db_baseline.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V0001__setup_db_baseline.sql)
- [V0002__sample_project_and_logins.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V0002__sample_project_and_logins.sql)
- [V20230909.2141__archives_and_deletes_users_and_projects.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20230909.2141__archives_and_deletes_users_and_projects.sql)
- [V20231102.0946__modify_project_snpshot_sproc_1437.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20231102.0946__modify_project_snpshot_sproc_1437.sql)
- [V20240104.1705__add-project-rename-sproc.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20240104.1705__add-project-rename-sproc.sql)
- [V20240626.1243__add_datesubmitted_col_to_project_select_sprocs_1759.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20240626.1243__add_datesubmitted_col_to_project_select_sprocs_1759.sql)
- [V20240822.1446__add_project_submit-sproc.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20240822.1446__add_project_submit-sproc.sql)
- [V20240922.1421__update_project_selectall.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20240922.1421__update_project_selectall.sql)
- [V20240922.1422__update_project_select_by_id.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20240922.1422__update_project_select_by_id.sql)
- [V20240922.1423__update_droId_and_dateModifiedAdmin_in_project.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20240922.1423__update_droId_and_dateModifiedAdmin_in_project.sql)
- [V20240922.1424__update_admin_notes_and_dateModifiedAdmin_in_project.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20240922.1424__update_admin_notes_and_dateModifiedAdmin_in_project.sql)
- [V20241107.1155__add_cols_to_project_table.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20241107.1155__add_cols_to_project_table.sql)
- [V20241107.1631__fix_project_submit-sproc.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20241107.1631__fix_project_submit-sproc.sql)
- [V20241112.1450__add_project_select_by_id_with_shared_email.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20241112.1450__add_project_select_by_id_with_shared_email.sql)
- [V20250330.1839__allow_users_to_see_shared_snapshots_on_myprojects_2257.sql](https://github.com/hackforla/tdm-calculator/blob/develop/server/db/migration/V20250330.1839__allow_users_to_see_shared_snapshots_on_myprojects_2257.sql)