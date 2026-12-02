## Update Your Account

If a user want to edit account details, the Update Account feature will allow them to update/modify it.

- Logged-in users can update their First Name, Last Name and email address in Update Your Account page.

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/updateaccount
- Prod URL: https://tdm.ladot.lacity.org/updateaccount
- GitHub location: 
- Figma Design: 
  - Wiki: [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Design Figma: [TDM Calculator Figma Pages and Structure, User-Facing Screens, Update Account](https://www.figma.com/design/nD9QK56Mzq7xNSaSUoeGx0/TDM-Calculator?node-id=33377-227732&t=D2FL7eD1jKhwDCca-0)
  - Handoff Figma: [TDM Calculator Handoff, User-Facing Screens, Update Account]

### User Access
- Requires sign in: TRUE
- Can access page directly from URL: FALSE
- User Profile Required for Update Account page: user/admin/security admin
   - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)

### Issue label
- Issue Label on Issue tab: [p-feature: Update Account](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Update%20Account%22).
- Issue label on Project Board: [p-feature: Update Account](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+Update+Account%22).

### Screen shots of page
<img width="960" alt="image" src="https://github.com/hackforla/tdm-calculator/assets/167944477/cdb285d3-3102-4369-9b71-069c7c61316b">


### Technical Details
This form is populated from the Account object of the logged-in user, since that contains the required information.
When submitted, it makes a Web API PUT request to `/api/accounts/updateaccount` to initiate the change process:
1. The corresponding Login table record is updated with the new First Name, Last Name and Email information, the emailConfirmed flag is reset to 0 (i.e. false) so the user cannot login with this account until the email is confirmed.
1. An email is then sent to the new email address with the subject line "Verify Your Account Updates". In this email the user is instructed to send an email to ladot@lacity.org if the recipient did not, in fact, request an update, or to click a provided link to verify the account update.  
1. If the user clicks on the link, then they are taken back to the application's `/confirm/<token>` page, which will verify the request and make a Web API call to `/api/accounts/confirmRegister` to confirm the change, which will set the emailConfirmed flag to 1, enabling the user to log in with the new email.
 
#### NOTE: (John D) This workflow probably needs to be re-thought, since there are problematic paths. For example: 
- If the user mis-types the new email address, they will be unable to verify the new email, and will not be able to recover the account with the old email address, since it is already changed in the login table.  
- They should not need to re-confirm their email if it hasn't changed
- The email address for them to contact should be a configuration variable based on the environment (dev, UAT, Production).
- There isn't any procedure a security admin could follow to resolve any problem that arises if the user attempts to change their email address.
