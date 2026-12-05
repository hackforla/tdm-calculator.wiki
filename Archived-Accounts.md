#   Archived Accounts

## Temporary note
⚠️ The Archived accounts page in the application is being redsigned in this issue: https://github.com/hackforla/tdm-calculator/issues/2374.  This wiki page will need to be revised after it, and the dev issue are completed.

###  Overview
This page describes how Security Admins manage archived user accounts.


###  What Archiving an Account Means (vs Deleting)
- Archiving disables login and access while preserving the account and related records.
- Permanent deletion removes the account entirely and cannot be undone.


###  Permissions
- Only users with the Security Admin role can view, archive, restore, or permanently delete archived accounts.


### Access and Data Implications
- Archived users cannot log in or access account, TDM Plans, or submission data. 
- Only a LADOT/LACP Security Admin can restore access by unarchiving the account.
- All account data is retained while archived.
- Archived accounts do not appear in the [[Security]] Roles page until restored.
- Accounts with shared snapshots can be archived but not deleted.


###  Step-by-Step: Viewing and Managing Archived Accounts
1. Log in with a Security Admin role
2. Navigate to the Security section
3. Select "View Archived Accounts"
4. Search for a user by name or email
5. Use the options menu (⋮) to manage the account


###  Available Actions on Archived Accounts
####  Restore Account
- Reactivates the account.
- Allows the user to log in.
- Restores previous permissions and roles.
- Returns the account to the [[Security]] Roles page.


####  Permanently Delete Account
- Permanently deletes the user account.
- This action cannot be undone.


###  Navigation Between Related Pages
- Return to Active Accounts → [[Security]] Roles page
- See All Archived TDM Plans → [[Archived TDM Plans]] page


### Relationship Between Accounts and TDM Plans
- Only user accounts can be archived.
- Associated TDM Plans are archived automatically.
- Access is restored when the account is restored.

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/archivedaccounts
- Prod URL: https://tdm.ladot.lacity.org/archivedaccounts
- GitHub location: [repo:hackforla/tdm-calculator "Archived Accounts"](https://github.com/search?q=repo%3Ahackforla%2Ftdm-calculator+%22Archived+Accounts%22&type=code)
- Figma Design: 
  - Wiki: [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Design Figma: [TDM Calculator Figma Pages, Security Facing Screens, Archived Accounts](https://www.figma.com/design/nD9QK56Mzq7xNSaSUoeGx0/TDM-Calculator?node-id=37189-1813&t=Kmd5zsMHFbJmG5tb-0)
  - Handoff Figma:

### User Access
- Requires sign in: TRUE
- Can access page directly from URL: FALSE
- User Profile Required for Archive Accounts page: security admin
   - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)

### Issue label
- [label:"p-feature: Archived Accounts" on Issue tab](https://github.com/hackforla/tdm-calculator/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20Archived%20Accounts%22)
- [label:"p-feature: Archived Accounts" on Project Board](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+Archived+Accounts%22)

### Screen shots of page
<img width="2468" alt="Screenshot 2026-02-03 172948" src="https://github.com/user-attachments/assets/f6c0f9b1-0383-44dd-a23e-4ba162105b28" />

### Technical Details

### Files that mention Checklist and how they interact

#### Core Files

#### Other files