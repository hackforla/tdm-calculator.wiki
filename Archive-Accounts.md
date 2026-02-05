###   Archived Accounts

###  Overview
The Archived Accounts page allows Security Admin users to view and manage user accounts that have been archived.
Archived users no longer have access to project or submission data, but their accounts can be restored if access is needed.
When an archived account is restored, the user’s previous permissions and roles are automatically reinstated.



###  What Archiving an Account Means (vs Deleting)
Archiving an account removes the user’s ability to log in and access data while preserving the account and its related records.
Permanently deleting an account removes the account entirely and cannot be undone.


###  Who Can Archive or Manage Accounts
Only users with the Security Admin role can view, archive, restore, or permanently delete archived accounts.


### Access and Data Implications
- Archived users cannot log in or access their account; only a LADOT/LACP Security Admin can restore access by unarchiving the account
- Archived users do not have access to project or submission data
- Account data is retained while archived
- Archived accounts do not appear in the [[Security]] Roles page until restored


###  Step-by-Step: Viewing and Managing Archived Accounts
1. Log in with a Security Admin role
2. Navigate to the Security section
3. Select "View Archived Accounts"
4. Search for a user by name or email
5. Use the options menu (⋮) to manage the account


###  Available Actions on Archived Accounts
From the options menu (⋮), Security Admins can perform the following actions:

####  Restore Account
- Restores the account to active status
- Allows the user to log in again
- Returns the account to the [[Security]] Roles page
- Restores the user’s previous permissions

####  Permanently Delete Account
- Permanently deletes the user account
- This action cannot be undone
- Deleted accounts cannot be restored


###  Navigation Between Related Pages
- "Return to Active Accounts" navigates to the [[Security]] Roles page
- "See All Archived Projects" navigates to the [[Archived Projects]] page


###  Relationship Between Accounts and Projects
User accounts and projects are separate entities.
Accounts control authentication and permissions, while projects represent user-created data.
Archived accounts may have associated archived projects, which are listed separately.

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/archivedaccounts
- Prod URL: https://tdm.ladot.lacity.org/archivedaccounts
- GitHub location: [repo:hackforla/tdm-calculator "Archived Accounts"](https://github.com/search?q=repo%3Ahackforla%2Ftdm-calculator+%22Archived+Accounts%22&type=code)
- Figma Design: 
  - WIKI [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Figma [TDM Calculator Figma Pages and Structure, User-Facing Screens]
  - Figma [TDM Calculator Handoff, User-Facing Screens]

### Issue label
- [label:"p-feature: Archived Accounts" on Issue tab](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Archived%20Accounts%22)
- [label:"p-feature: Archived Accounts" on Project Board](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+Archived+Accounts%22)

### Screen shots of page
<img width="2468" alt="Screenshot 2026-02-03 172948" src="https://github.com/user-attachments/assets/f6c0f9b1-0383-44dd-a23e-4ba162105b28" />
ots of page

### Technical Details

### Files that mention Checklist and how they interact

#### Core Files

#### Other files