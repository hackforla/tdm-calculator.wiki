## How to offboard departing team members

### Step 1: Acknowledge Departure
- When a team member notifies you of their departure (via Slack or otherwise), thank them publicly in the #tdm-calculator channel for their contributions, so the rest of the team is informed and can also say goodbye.
- Direct message them to confirm:
  - Their expected final day of involvement.
  - If they are available for any knowledge transfer or documentation wrap-up.

### Step 2: Remove Access and Permissions
#### 1Password
- Post in #admin Slack channel:
  - Request that the departing team member be removed from the TDM 1Password vault.
  - Include their Slack handle and email address.

#### Slack
- Confirm the member is removed from:
  - #tdm-calculator
  - Any private TDM-related Slack channels (e.g., #tdm-dev, #tdm-product if applicable).
- Optional: Use the “Deactivate” option in Slack workspace if they were only involved via this project.

#### Google Calendar
- Sign in to the tdm@hackforla.org account via 1Password.
- Go to Google Calendar and remove the person from recurring invites for:
  - All TDM project meetings
  - TDM: All Team meetings

#### GitHub
- Remove the member from:
  - tdm-calculator-read
  - tdm-calculator-write
  - Any other TDM-specific teams
- Go to the Hack for LA > Teams page, locate both teams, and click the "..." next to their name to remove.

#### Google Drive
- Go to Shared drives > TDM Calculator
- Click “Manage members”
- Locate and remove the person from the shared drive

#### Figma
- Go to the TDM Figma folder
- Click on "Share" at the top right
- Locate their email in the list and click the dropdown next to it
- Select “Remove” or “Remove from this file”

### Step 3: Update Documentation
#### Team Roster
- In the TDM-Calculator Team Roster sheet, update their row:
  - Change Status to Inactive
  - Clear or note the date of departure
  - Remove any Dashboard “L” or “M” status if necessary
  - Update notes if they transitioned knowledge to someone else

#### Assigned Issues
- Reassign any GitHub issues they were working on.
- Check for PRs in progress; close or reassign as needed.
- Mention their departure in issue comments for context.

### Step 4: Knowledge Transfer (Optional but Encouraged)
- Ask the team member if they can:
  - Write a short handoff note or checklist for their current responsibilities
  - Update documentation in the TDM Wiki or relevant project files
  - Spend a few minutes in a final meeting or Slack thread to hand off tasks

### Step 5: Final Communication
- Send a direct message:
  - Thank them again for their time and contributions
  - Let them know they're welcome to return anytime or stay in touch via Hack for LA
  - Ask them to let you know if they’d like to remove themselves from future email communications or channels