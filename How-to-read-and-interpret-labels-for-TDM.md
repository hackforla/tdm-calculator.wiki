**Introduction**

Labels are the backbone of how we organize our massive project. Each label give a small piece of information that quickly summarizes the content of the issue before it is read. In most cases, it informs us on what to do regarding the issue without reading them, saving us tons of time and headaches. Therefore, learning about and understanding the purpose of each label is the job of everyone on the team. This guide is made to introduce you to labels, how to read them, and how to use them effectively!

The rest of this wiki will divide the labels into broad groups: labels for new members, labels for continuing members, and labels for team leads. We will also provide the following relevant information for each label:

Name: the name of a label
Description: The official description of the label
Default: Whether or not the label is pre-made by GitHub
Usage: Notes on how this label is used at HackForLA.

## The `Role` Series

At HackForLA, we have many roles, such as administrators, user researchers, and more. When looking for an issue to work on, besides looking in the [Prioritized backlog](https://github.com/hackforla/website/projects/7#column-7198257), you must also be able to differentiate between issues that are for a developer vs for other teams. Our role labels are used to mark the role that the issue is for. You will recognize these labels because they are prefixed with `role: [name of role]`, for example `role: design`. The following are the role labels we have.

<details>
<summary>Click to open</summary>
<br>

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

<details>
<summary>Click to open</summary>
<br> 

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

[Return to top][#toc]

<details>
<summary>Click to open</summary>
<br>

* **Name**: `Feature: Accessibility`
* **Description**: Issues that would broaden website accessibility
* **Default**: no
* **Usage**: This label is used for anything accessibility related, such as performing an audit of alt text throughout the website.
<p>&nbsp;</p>

* **Name**: `Feature: Administrative`
* **Description**: Administrative chores etc.
* **Default**: no
* **Usage**: A label that goes hand in hand with the `role: administrator` label. This means the issue involves altering something only accessible to admins, such as our repository settings.
<p>&nbsp;</p>

* **Name**: `Feature: Analytics`
* **Description**: google analytics
* **Default**: no
* **Usage**: For issues that involves Google analytics or something similar. Usually involves something data intensive.
<p>&nbsp;</p>

* **Name**: `Feature: Board/GitHub Maintenance`
* **Description**: Project board maintenance that we have to do repeatedly
* **Default**: no
* **Usage**: For issues involving organizing our GitHub repository, such as our [project board] [#projectboard]
<p>&nbsp;</p>

* **Name**: `Feature: Infrastructure`
* **Description**: For changes on site technical architecture
* **Default**: no
* **Usage**: For issues involving changing our site [architecture][#hflasitearchitecture].
<p>&nbsp;</p>

* **Name**: `Feature: Onboarding/Contributing.md`
* **Description**: 
* **Default**: no
* **Usage**: For issues involving our [CONTRIBUTING.md][#contributingmd]
<p>&nbsp;</p>

* **Name**: `Feature: Refactor CSS`
* **Description**: Page is working fine - CSS needs changes to become consistent with other pages
* **Default**: no
* **Usage**: For issues involving refactoring our CSS code.
<p>&nbsp;</p>

* **Name**: `Feature: Refactor GHA`
* **Description**: Refactoring GitHub actions to fit latest architectural norms
* **Default**: no
* **Usage**: For issues involving refactoring our [GitHub actions][#hflagha].
<p>&nbsp;</p>

* **Name**: `Feature: Refactor HTML`
* **Description**: 
* **Default**: no
* **Usage**: For issues involving refactoring our HTML.
<p>&nbsp;</p>

* **Name**: `Feature: Refactor JS / Liquid`
* **Description**: Page is working fine - JS / Liquid needs changes to become consistent with other pages
* **Default**: no
* **Usage**: For issues involving refactoring our JS code or liquid syntax.
<p>&nbsp;</p>

* **Name**: `Feature: Wiki`
* **Description**: 
* **Default**: no
* **Usage**: For issues involving our wiki. If you are reading this, you are at our wiki!
<p>&nbsp;</p>

<br>
</details>


