## Issue Template Management
This wiki explains why and how to create an issue template and how to propose changes to existing ones in our repository

## Why
Creating a structured issue ensures that all documentation follows a consistent workflow with proper approvals and tracking. This process maintains quality control and keeps all cross-functional teams informed about content changes

## Table of Contents
- [How to Create a New Issue Template](https://github.com/hackforla/tdm-calculator/wiki/Issue-Templates/#how-to-create-a-new-issue-template)
- [Proposing Changes to Existing Templates](https://github.com/hackforla/tdm-calculator/wiki/Issue-Templates/#proposing-changes-to-existing-templates)
- Key Points
- Examples of Template Issues
---

## How to Create a New Issue Template
### Create a new issue
 - You will write the draft of your template in a comment on the issue.
#### 1. Title your issue clearly
- “Subject: [NAME OF ITEM]"
#### 2. Create the Overview Section
- Create statement that includes “[Replace with NAME OF ITEM]" 
#### 3. Create the Details Section
- Add the following text
   ```
   [Replace with INFORMATION OR OTHER DETAILS THAT WILL HELP WRITE DRAFT]
   ```
#### 4. Include all Action Items from the template without modification
- Create Checkboxes for All Action Items
#### 5. Add all Relevant Resources
- Add the following section at the bottom of the template
   ```
   ### Resources
   ```
- Add any Google Drive folder paths that seem necessary
- Add appropriate Figma file(s)
- Add the following at the bottom of the issue, if the template is likely to end up in the Stakeholder Release Deck
   ```
   #### Staging and Release decks
   - [Staging Deck](https://docs.google.com/presentation/d/1crZ3IxqA4hAu3qzD7ns93Ieuqjwh6wyEtuX_46cP-fg/)
      - [Staging slide, ISSUE NUMBER]
   - Release Deck
      - [2025-MM-DD Release deck, slide ISSUE NUMBER]
   ```


#### 6. Labeling
- Identify appropriate labels that include (but are not limited to) role, feature, bug, dependency, level, deck, and size 
- Add `missing milestone` label

#### 7. Get approval on your issue template draft
#### 8. Submit a Pull Request
Submit a Pull Request
Submit a pull request (PR) that adds the new template file

- Reference the associated issue number in your PR description
- Engage in discussion and respond to feedback during the review process

## Proposing Changes to Existing Templates
### 1. Open an Issue for Discussion
Any proposed change to an existing template must start with an issue
- Describe the change, its objective, and any alternatives considered
- Copy a draft of the existing template into a comment
- Copy that draft again, and then edit it with the new changes
- Get signoff by senior PM
- This ensures transparency and provides direction for the PR

### 2. Edit the Template
Make the necessary changes to the template file(s)

### 3. Submit a Pull Request
All edits to existing templates require a PR
- Link the PR to the issue you opened
- Provide a clear summary of the changes and respond to reviewer feedback

## Example Template Issues
- See all current issue templates here:https://github.com/hackforla/tdm-calculator/issues/new/choose

## Key Points
- All edits to existing templates require a pull request
- Every pull request must have an associated issue to provide direction, context and approval


