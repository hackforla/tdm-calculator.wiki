Wiki in progress.

[Figma: Designer and Developer Workflows](https://www.figma.com/design/nD9QK56Mzq7xNSaSUoeGx0/TDM-Calculator?node-id=18525-25) (In Progress)

Design Lead
- Create a new issue.

PM
- Prioritize the issue.
- Create a slide for the issue on the [Staging Deck](https://docs.google.com/presentation/d/1crZ3IxqA4hAu3qzD7ns93Ieuqjwh6wyEtuX_46cP-fg).
- Remove the “deck: add to staging” label.
- Add the “deck: staging” or “deck: not for stakeholders” label as appropriate.

Designer
- Select an issue based on priority.
- Move the issue from the Prioritized Backlog column to In Progress column.
- In Figma, move a blank page to the Design section.
- Change the Figma page's title to be "#Issue Number | Title | Assignee Name".
- Copy contents from the Template page to the template.
- Use the template format to organize potential design solutions to the GitHub issue.
- Every week, add a comment to the GitHub issue with updates in the prescribed format.
- Once the issue is ready for review, move the issue in GitHub from the In Progress column to the Visual Review column.

Design Lead
- Review the issue before the Design Meeting.
- At the Design Meeting, give feedback along with the rest of the design team. If the designer is not present, leave feedback in the form of a comment in the issue.

Designer
- At the Design Meeting:
  - Take notes on the feedback from the design lead and other designers.
    - Post the feedback as a comment in the GitHub issue.
  - If the issue is not approved:
    - Move the issue from Visual Review back to In Progress on the GitHub board.
    - Implement the feedback given during the Design Meeting during the following week(s).
    - Present the updated design at the next Design Meeting.
  - If the issue is approved, present it to the product, development, and research teams at the Team Meeting.
- At the Team Meeting:
  - If the issue is not approved:
    - Move the issue from Visual Review back to In Progress on the GitHub board.
    - Implement the feedback given during the Team Meeting during the following week(s).
    - Present the updated design at the next Design Meeting.
  - If the issue is approved:
    - Add the "Waiting on Stakeholder" label to the GitHub issue.
    - Update the associated slide on the Staging Deck with design mockup(s).
    - Move the slide to that week's Stakeholder Deck.

Design Lead
- Present the issue's design at the next Stakeholder Meeting.
- If stakeholders need time to generate input, feedback, or make a decision:
  - Make a note of what is needed from stakeholders on the slide.
  - Ensure that the slide is copied over to the next Stakeholder Deck.
- If the issue is not approved:
  - Remove the "Waiting on Stakeholder" label from the GitHub issue.
  - Move the issue from Visual Review back to In Progress on the GitHub board.
  - Ask the designer to implement the feedback given during the following week(s) and then present their updated design at the next Design Meeting.
- If the issue is approved:
  - Remove the "Waiting on Stakeholder" label from the GitHub issue.
  - Ask the designer to complete their action items before closing the issue.

Designer
- Update the Figma design system with changes resulting from the issue's design, if applicable.
- Update the [Style Guide Presentation](https://docs.google.com/presentation/d/1I4q35NL2WW2RpksIyawhHCd8qJnrjme1ZDNIBxu24hQ/edit#slide=id.g2a6d1bfeb46_0_103), if applicable.
- Create a development handoff issue in GitHub.
- Move the issue's Figma page to the Development section.
- Add the development issue's number in parentheses at the beginning of the title of the Figma page.
- Include the development issue number at the bottom of the design issue's description.
- Reassign any previous assignees to the GitHub issue.
- Close the issue.

GitHub
- Automatically moves the design issue to the On Dev column on the project board.

PM
- Move the design issue from On Dev to Done on the GitHub project board.
- Move the development issue from the New Issue Approval column to the Prioritized Backlog column on the GitHub project board.

Developer
- Moves the development issue from the Prioritized Backlog column to the In Progress column on the GitHub project board.
- Uses the associated Figma page's Final Design section as a visual reference.
- If a PR (Peer Review task) is created for the development issue, move the issue to On Dev.
- If the development issue instead gets closed manually and does not have a PR, move the issue to "Done-no PR required".

Slack
- A GitHub bot notifies the Design team that the issue has been implemented on the TDM Dev site.

Designer
- Tests the TDM Dev site to ensure that their design has been correctly implemented.
- Enters any bugs they uncover.
- Lets the development lead know that they have finished their review.

Development Lead
- Once a build with the associated development issue gets released to the production site, move the issue to the Released column.

Developer
- Moves their Figma page from the Development section to the Completed section.