### Security Role Form
- Security admin access user can access this tab.
- Security user will be able to grant or revoke admin and security admin access from all the list of users. 
- User can also archive particular listed user.
- Has links to other pages
   - View [Archived Accounts]

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/roles
- Prod URL: https://tdm.ladot.lacity.org/roles
- GitHub location: 
- Figma Design: 
  - Wiki: [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Design Figma: [TDM Calculator Figma Pages, Security Facing Screens, Security Page](https://www.figma.com/design/nD9QK56Mzq7xNSaSUoeGx0/TDM-Calculator?node-id=27790-1366&t=gJKIv4T9o3qA23vs-0)
  - Handoff Figma: 
    - [TDM Calculator Handoff, All Screens Overview, Security Page](https://www.figma.com/design/cndwYJou6x5Sz0dGVVPgwT/TDM-Calculator-Handoff?node-id=184-641&t=G1tv4A7Wbk9j9dbd-0)
    - [TDM Calculator Handoff, Security Facing Screens, Security Page](https://www.figma.com/design/cndwYJou6x5Sz0dGVVPgwT/TDM-Calculator-Handoff?node-id=184-1468&t=G6LNthtp6TvChjeS-0)

### User Access
- Requires sign in: TRUE
- Can access page directly from URL: FALSE
- User Profile Required for Security page: security admin
   - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)

### Issue label
- Issue Label on Issue tab: [p-feature: Security](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Security%22)
- Issue label on Project Board: [p-feature: Security](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+Security%22)

### Screen shots of page
<img width="955" alt="image" src="https://github.com/hackforla/tdm-calculator/assets/167944477/655341e5-929f-4284-83d3-9ab887b416e5">

### Technical Details
### Endpoints with Authentication Requirements

* `GET /api/accounts` (requires `isSecurityAdmin` role)
* `PUT /:id/unarchiveaccount` (requires `isSecurityAdmin` role)
* `GET /archivedaccounts` (requires `isSecurityAdmin` role)
* `DELETE /:id/deleteaccount` (requires `isSecurityAdmin` role)
* `PUT /:id/roles` (requires `isSecurityAdmin` role)
* `PUT /updateaccount` (requires user authentication)
* `POST /login` (requires user authentication)
* `GET /logout` (requires user authentication)

### Endpoints with Authorization Requirements

* `isSecurityAdmin` role:
	+ `GET /api/accounts`
	+ `PUT /:id/unarchiveaccount`
	+ `GET /archivedaccounts`
	+ `DELETE /:id/deleteaccount`
	+ `PUT /:id/roles`
* `isAdmin` role:
	+ None explicitly mentioned in the provided code snippets

### Endpoints with Potential Security Concerns

* `POST /register` (may be vulnerable to brute-force attacks or email enumeration attacks)
* `POST /forgotPassword` (may be vulnerable to brute-force attacks or email enumeration attacks)
* `POST /resetPassword` (may be vulnerable to brute-force attacks or password enumeration attacks)

### Additional Security Considerations

* The use of JWT tokens for authentication and authorization is a good practice, but it's essential to ensure that the tokens are properly validated and verified on each request.
* The `jwtSession.validateRoles` middleware function is used to validate roles, but its implementation is not provided in the code snippets. It's crucial to ensure that this function is correctly implemented to prevent unauthorized access.
* The `poolConnect` function is used to connect to a database, but its implementation is not provided in the code snippets. It's essential to ensure that this function is correctly implemented to prevent SQL injection attacks.

Please note that this analysis is based on the provided code snippets and may not be comprehensive. A more thorough review of the codebase would be necessary to provide a complete security assessment.