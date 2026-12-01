This is a record in the [Decision Records on Solutions Adopted](https://github.com/hackforla/tdm-calculator/wiki/Decision-Records-on-Solutions-Adopted).

#### Issue

[#3685 — Product: Which Submissions Should Be Included in Account Submission Counts](https://github.com/hackforla/tdm-calculator/issues/3685)

#### Problem Statement

Security users need to be able to identify which accounts are eligible for deletion based on the number of submissions associated with an account.

Although submissions associated with legitimate development projects must be preserved, submissions created for internal testing or as part of hacking attempts should not prevent an account from being deleted.

The Terminated status alone does not provide sufficient information to distinguish between these scenarios.

#### Potential Solution

Add a **Terminated Reason** field to the Edit Submission Status modal on the Manage Submissions page with the following options:

- Stopped Responding
- Testing account (internal use)
- Hack attempt
- Other TDM Plan termination (see notes)

Calculate the **# of Submissions** displayed on the Security and Archived Accounts pages according to the following rules:

| TDM Plan Status or Termination Reason | Included in Submission Count |
|---|---|
| Draft | No |
| Snapshot (not submitted) | No |
| Pending | Yes |
| Approved | Yes |
| Approved with Conditions | Yes |
| Denied | Yes |
| Withdrawn | Yes |
| Terminated — Stopped Responding | Yes |
| Terminated — Testing account (internal use) | No |
| Terminated — Hack attempt | No |
| Terminated — Other TDM Plan termination (see notes) | Yes |

Withdrawn submissions are included because withdrawal and resubmission are part of the normal development review process.

Only terminated submissions with a Terminated Reason of **Testing account (internal use)** or **Hack attempt** are excluded from the submission count.

Only accounts with a submission count of zero are eligible for deletion, provided they meet all other account deletion eligibility requirements.

#### Feasibility Determination

The solution can be implemented by adding a field to the database to store the termination reason, adding the field to the Edit Submission Status modal, and updating the submission counting logic.

The following development issues address these changes:

- [#3642 — Dev: Change the logic of the # of Submissions column on the Archived Accounts page](https://github.com/hackforla/tdm-calculator/issues/3642)
- [#3729 — Dev: Add a terminated reason field to the database](https://github.com/hackforla/tdm-calculator/issues/3729)
- [#3730 — Dev: Add Terminated Reason to the Manage Submissions page, Edit Submission Status modal](https://github.com/hackforla/tdm-calculator/issues/3730)

---
This page is part of the [Decision Record](https://github.com/hackforla/tdm-calculator/wiki/Decision-Records) section of the wiki