**Introduction**

Labels are the backbone of how we organize our massive project. Each label give a small piece of information that quickly summarizes the content of the issue before it is read. In most cases, it informs us on what to do regarding the issue without reading them, saving us tons of time and headaches. Therefore, learning about and understanding the purpose of each label is the job of everyone on the team. This guide is made to introduce you to labels, how to read them, and how to use them effectively!

The rest of this wiki will divide the labels into broad groups: labels for new members, labels for continuing members, and labels for team leads. We will also provide the following relevant information for each label:

Name: the name of a label
Description: The official description of the label
Default: Whether or not the label is pre-made by GitHub
Usage: Notes on how this label is used at HackForLA.

## The `Role` Series

At HackForLA, we have many roles, such as administrators, user researchers, and more. When looking for an issue to work on, besides looking in the [Prioritized backlog](https://github.com/hackforla/website/projects/7#column-7198257), you must also be able to differentiate between issues that are for a developer vs for other teams. Our role labels are used to mark the role that the issue is for. You will recognize these labels because they are prefixed with `role: [name of role]`, for example `role: design`. The following are the role labels we have.

* **Name**: `role: missing`
* **Description**: No role has been assigned
<p>&nbsp;</p>

* **Name**: `role: Dev Lead`
* **Description**: Tasks only for dev lead
<p>&nbsp;</p>

* **Name**: `role: UX/UI research`
* **Description**: Tasks related to UX/UI Research
<p>&nbsp;</p>

* **Name**: `role: back end/devOps`
* **Description**: Tasks for back-end developers
<p>&nbsp;</p>

* **Name**: `role: UX/UI design`
* **Description**: Tasks for designers
<p>&nbsp;</p>

* **Name**: `role: front end`
* **Description**: Tasks for front end developers
<p>&nbsp;</p>

* **Name**: `role: devops`
* **Description**: Tasks related to devops
<p>&nbsp;</p>

* **Name**: `role: security`
* **Description**: Tasks related to security
<p>&nbsp;</p>

* **Name**: `role: product management`
* **Description**: Tasks related to Product Management and Project Managers 
<p>&nbsp;</p>

* **Name**: `role: UX/UI Research lead`
* **Description**: Tasks only for UX/UI Research lead
<p>&nbsp;</p>

* **Name**: `role: database`
* **Description**: Tasks related to database deveplopment
<p>&nbsp;</p>

* **Name**: `role: ux content writing`
* **Description**: Tasks related to UX content writing
<p>&nbsp;</p>

* **Name**: `role: Org rep`
* **Description**: 
<p>&nbsp;</p>

## The Level Series
The Level series represents the overall difficulty of an issue.
This label mainly addressed by leads only as they know the difficulty of an issue

* **Name**: `Level: missiing`
* **Description**: No level has been assigned to the task/issue
<p>&nbsp;</p>

* **Name**: `level: easy`
* **Description**: Tasks can be easily done
<p>&nbsp;</p>

* **Name**: `level: medium`
* **Description**: Tasks is overall rated medium for difficulty
<p>&nbsp;</p>

* **Name**: `level: Hard`
* **Description**: Tasks is overall rated difficult due to its complexity and time commitment 
<p>&nbsp;</p>

## `Feature` Series

The `Feature` series and the `P-feature` series (see [below][#pfeature]), go hand in hand with one another. These labels indicates, broadly, what the issue involves. For example, an issue marked with `Feature: Accessibility` means that the issue relates to the accessibility of our website or our repository. The main difference between `Feature` and `P-feature` is that the `P-feature` series are reserved for the pages of our website that the issue concerns, while `Feature` involves activity outside of our website's pages. Normally, a new developer does not need to know about these labels at all. However, continuing members are expected to create issues, and these labels are required when creating a new issue. For more information on issue creation, visit [this page][#howtocreateissues].

* **Name**: `Feature: API`
* **Description**: Feature related to API
<p>&nbsp;</p>

* **Name**: `Feature: Wiki`
* **Description**: For issues involving our wiki. If you are reading this, you are at our wiki!
<p>&nbsp;</p>

* **Name**: `Feature: Demo`
* **Description**: Issue and tasks which are related to Demo.
<p>&nbsp;</p>

* **Name**: `Feature: Agenda`
* **Description**: When the feature is related to Agenda or want to include the particular feature in agenda
<p>&nbsp;</p>

* **Name**: `Feature: Devops`
* **Description**: Feature related to devops work
<p>&nbsp;</p>

* **Name**: `Feature: Spelling`
* **Description**: Issue and tasks related to spelling mistake and changes
<p>&nbsp;</p>

* **Name**: `Feature: Analytics`
* **Description**: For issues that involves analytics or something similar. Usually involves something data intensive
<p>&nbsp;</p>

* **Name**: `Feature: Exemption`
* **Description**: Issue and tasks which are exemption 
<p>&nbsp;</p>

* **Name**: `Feature: Recruiting`
* **Description**: whenever TDM is recruiting for a role
<p>&nbsp;</p>

* **Name**: `Feature: Style Guide`
* **Description**: Issue and tasks which are related to style guide
<p>&nbsp;</p>

* **Name**: `Feature: Transcript`
* **Description**: For issues involving Transcript
<p>&nbsp;</p>

* **Name**: `Feature: Code Clean Up`
* **Description**: For issues involving Code clean up only
<p>&nbsp;</p>

* **Name**: `Feature: User testing`
* **Description**: Issue and tasks which are related to User testing
<p>&nbsp;</p>

* **Name**: `Feature: Accessibility `
* **Description**: Related to Accessibility of the TDM Project
<p>&nbsp;</p>

* **Name**: `Feature: issue template`
* **Description**: Tasks related to issue template only
<p>&nbsp;</p>

* **Name**: `Feature: Testing Error`
* **Description**: when we are testing an error of a particular issue
<p>&nbsp;</p>

* **Name**: `Feature: Security testing`
* **Description**: stuff related to security testing
<p>&nbsp;</p>

* **Name**: `Feature: Marcomm Materials`
* **Description**: Related to Marking and communication Materials
<p>&nbsp;</p>

* **Name**: `Feature: Team Instructions`
* **Description**: Issue which involves any team instructions
<p>&nbsp;</p>

<br>
</details>

## `P-Feature` Series

The `P-Feature` series go together with the `Feature` series (see [above][#feature]). In general, each label of the `P-Feature` series involves either a page on our website, or a reusable component.

## Dependency

A dependency means that an issue requires some other work to be finished before this issue can start. For example, if we need to create a new component, but we are in the middle of reorganizing our CSS, it is not best to create a new component now. Therefore, we need to add a `Dependency` label to indicate that there is CSS work (the dependency) that needs to resolve before work can start. For more about dependencies, take a look at [our wiki on issues and issue creation][#howtocreateissues].

* **Name**: `Dependency`
* **Description**: An issue is blocking the completion or starting of another issue, meaning another issue needs to be resolved before work can begin.

## `Ready for Prioritization`

The `Ready for Prioritization` label is a label chiefly used to mark that an issue is of good quality and is ready to be approved for adding to the backlog. You can learn more about this label from [our wiki on issue creation][#howtocreateissues]. This gist of this label is that it is added to issues on the ["New Issue Approval" column][#issueapprovalcolumn] to signal to the product team that the issue has been created and edited by the other teams. Only team leads should ever put on this label as they are responsible for editing issues.

* **Name**: `Ready for Prioritization`
* **Description**: 
* **Default**: no
* **Usage**: Only to be used by a lead on issues in the Issue approval column. It is only used to indicate that an issue is fully-formed according to the standards of the team lead.
<p>&nbsp;</p>

[Return to top][#toc]
