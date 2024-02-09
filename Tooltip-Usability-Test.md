The UXR Team learned during previous rounds of testing (RP001 and RP002) that users didn't notice tooltips and were confused about TDM calculator content. The UXR and design teams attempted to create solutions to this issue between RP001 and RP002 rounds of testing; however, users still struggled with identifying tooltips. Therefore, the UXR team determined that more focused testing on tooltip discoverability was needed to determine why this issue had not been resolved in the previous two rounds of testing.

# Contents
1. [Prerequisites](#1---Prerequisites)
   1. [Test Plan](#i---Test-Plan)
2. [Preparation](#2---Preparation)
   1. [Website Overview Page](#i---Website-Overview-Page)
   2. [Target Users](#ii---Target-Users)
   3. [Sample Project Landing Pages](#iii---Sample-Project-Landing-Pages)
3. [Recruitment](#3---Recruitment)
   1. [End Users](#i---End-Users)
   2. [Volunteer UXRs](#ii---Volunteer-UXRs)
4. [Interview Logistics](#4---Interview-Logistics)
   1. [Interview Materials](#i---Interview-Materials)
   2. [Tool Setup](#ii---Tool-Setup)
5. [Results](#5---Results)
   1. [Interview Records](#i---Interview-Records)
   2. [Data Analysis](#ii---Data-Analysis)
   3. [Identified Issues](#iii---Identified-Issues)
   4. [Journey Map](#iv---Journey-Map)
6. [Additional Resources](#6---Additional-Resources)
   1. [Guide to Usability Testing](#i---Guide-to-Usability-Testing**)
   2. [Referenced Resources](#ii---Referenced-Resources)
   3. [Contact Us](#iii---Contact-Us)





## 1 - Prerequisites

### i - Test Plan
- Created a test plan that was tailored to the product end users
  - Referenced [prior usability testing 2](https://github.com/hackforla/tdm-calculator/wiki/Usability-Testing-Round-2#i---test-plan)
    - [RP003: DR: Issue #1179](https://docs.google.com/document/d/1mLtlvxemQXj4zUqm5E3OIK88tQq3C0KMAwR6-Gu1t0M/edit) - Link to Decision Record
  - Discussed Recruitment with Stakeholder
  - [TDM: RP003 Tooltip Discoverability Research Plan](https://docs.google.com/document/d/1VTJnYr4C--v2zKEHkSww_-oc07JTg4P0VkiV1jTauGQ/edit) - need to retro-actively create
    - [Study Plan - TDM](https://docs.google.com/document/d/1PpW7Kd_gpwmUaVTAcOjnWhpjQSD_ND5-J5qlEqlG7IA/edit) [Brainstorming Phase - can use for next round of testing]
  - ~[Test Plan (depreciated) ](https://docs.google.com/document/d/1r8gj_tc7MYF1_qLgiappCu2WP9cQTe3ho5ohwaVltdY/edit)~ - team never created but the research was done anyway
  - [De-Identified Participant Tracker](https://docs.google.com/spreadsheets/d/19rDSssSnMhhTlVTxorZIAIjYiKtG5la7-P1nK2pVyIs/edit#gid=1710408819)
    - Full participant tracker stored in the PII drive. Contact research lead for access if needed. 
    - [Participant Tracker Template](https://docs.google.com/spreadsheets/d/1Ye7jOaZ7_nDwAhX-P8H3NVzVdfJ7OOqB__dquHj6ikw/edit#gid=1710408819)


## 2 - Preparation
### i - Website Overview Page
- Reused the [overview webpage](https://govcalc.org/) [webpage needs update], which presents the TDM Calculator project 
  - Serves as a current landing page for user interviews in usability testing
  - Introduces LA TDM Calculator Project detailing about:
    - TDM and TDM Calculator
    - TDM Program Update
    - Current status of TDM Calculator
    - Resources from LADOT 


### ii - Target Users
- Utilized HfLA community to represent users for usability testing
  - [RP003: DR: Issue #1219](https://docs.google.com/document/d/1i85k9M-iFr3F5iSUoHs4liNDbs--unJ6p-I628V0uas/edit) - link to Decision Record on how user group was chosen 

### iii - Sample Project Landing Pages
- Created landing page assets
  - Referenced landing page content from [previous research](https://drive.google.com/drive/folders/1Aa8L2AxzEqspSzzrEGmSeYObgKpEaF6W) **- may need to create blank landing page to link to, current link leads to non- de-identified instruction pages for RP002**
  - Referenced [sample test cases](https://docs.google.com/document/d/1yqLG-cOgrRUifaIPCbPXZwPpYpoW9W9OL44HBcFgCi4/edit) to determine sample project information
  - Created landing page assets to use during user interviews. Text in both landing pages is the same, however the Green Boxes with the  “LA TDM Calculator Website” text on each page go to different versions of the calculator (UAT & Dev). Purpose of the two environments was to test the before and after with the same user, to see if the users from both groups had the same experience or if the changes led to easier discovery of the tooltips. 
    - [Landing Page - UAT](https://sites.google.com/d/18Ry16WLqigrN3VRB6gAqx8HXV6bHYgzA/p/1gh2Zl9qjHfqEKBZsOjScYlGeVLVAko9s/edit?pli=1)
      - [Landing Page Images: Before RP003 Testing](https://docs.google.com/presentation/d/1zJ120noXpV3qZSYhgPJzqqZP5A1oSUmEfNN4GwvydGA/edit#slide=id.p)
    - [Landing Page - Dev](https://sites.google.com/d/196Mp-VdLmwGNEdDVKPfZMQ-Ryxe4iDVw/p/12JYley9IKpTg59PcEIvz9qIqJArGbIcR/edit) 
      - Get image of create project page from [[3-18-23] Tooltip Discoverability - Presentation Fina](https://docs.google.com/presentation/d/1frCKnFvf-q5EioQ8-8vdH1cbwpidTLf3I7jrTbeMaxU/edit#slide=id.g1f02d9ebf7e_0_9)l to show the After changes were made version
  - ~[Instruction Landing Pages](https://drive.google.com/drive/folders/1Aa8L2AxzEqspSzzrEGmSeYObgKpEaF6W) created for individual user tests~ - these are from Research #2


## 3 - Recruitment
### i - End Users 
- Sent out [Slack messages](https://docs.google.com/document/d/1ScKC7WQkcdHAzSoMhA9p-7cajN0HafgL9xfyluhYHGA/edit#heading=h.m5cw4xjzmoaa) with a [recruitment form](https://docs.google.com/forms/d/17mLo83jXTKCyhdCeszglErYMD1ZUGw1QMGOj6UCKBEo/edit#responses) on HfLA Slack channels for internal usability testing and received 11 responses from the HfLA community 
- Contacted participants directly on Slack to schedule and confirm testing session time
- Organized scheduling and testing information on a [TDM Tooltip Discoverability Participant Tracker De-Identified ](https://docs.google.com/spreadsheets/d/19rDSssSnMhhTlVTxorZIAIjYiKtG5la7-P1nK2pVyIs/edit#gid=1710408819)
  - Full participant tracker in the PII drive contains information about each participant’s name and email, interviewer, testing date and time, and confirmation status


## 4 - Interview Logistics
### i - Interview Materials
- Referenced RP002 - Usability Testing 2
- [Script template for interviews](https://docs.google.com/spreadsheets/d/1PkavzNwvh6435Vz6Imj5P-8Rh3yp5JazMc-LGelUk0M/edit#gid=613097829)
  - Interview script and template for 1:1 interviews include intro, site testing, and closing questions, which helps UXR to follow the same procedures for all interview sessions and make notes accordingly as interviews proceed. A copy of this template is created for each interview and the link placed into the Usability Testing Session Table. 
- [Background image for interviews](https://drive.google.com/drive/u/0/folders/1jUAOmxZxp_tBkiBFd1SIerIKlMtr1pWZ?ths=true) - zoom background image for UXR interview sessions

### ii - Tool Setup
- Used HfLA Slack channels for recruitment
- Used the TDM-UX@Hackforla.org email address to set up the following tools:
  - Zoom: used to conduct interviews by UXRs
  - Google Calendar: used to send out calendar invites to participants

### iii - UXRs Training 
- No training was conducted specific to this round because training was smaller in scale, internal, and there were no new UXR volunteers.
- UXRs reviewed [prior usability testing documentation](https://docs.google.com/document/d/1t1Ok_9YqswkwyXpvr6WkS2IkBHZlektKnTEIzBjqoDs/edit#heading=h.bdzd77cny9cz) to ensure consistency between previous testing and the tooltip usability testing.


## 5 - Results
### i - Interview Records
- [Interview Records](https://drive.google.com/drive/u/0/folders/1m0X7ONBl0GdKDY8Ebzdi6107VtDg-N6u?ths=true) - interview recordings are in the PII drive
### ii - Data Analysis
- [Data Management Cleaning and Analysis](https://docs.google.com/spreadsheets/d/17LQ3DE9B6MUcHY5Jgg999Yx7DLn-ktACucb0tOa4-7g/edit#gid=1190479513)
- [Finding Report](https://docs.google.com/presentation/d/1frCKnFvf-q5EioQ8-8vdH1cbwpidTLf3I7jrTbeMaxU/edit#slide=id.p) - link to stakeholder report
### iii - Identified Issues
- [Identified Issues](https://docs.google.com/spreadsheets/d/1zFDBqbskpOWHk3dhgYP0TiLp0Yy5wyuxfJeGQBdUjs8/edit#gid=898344401) - link to Issue Tracker
  - [Proposed solution](https://drive.google.com/drive/u/0/folders/18ImpGbdf3Kko5BtLPzVedffbnuE2IWOc) - link to design presentation


## 6 - Additional Resources
### i - Guide to Usability Testing
- [Guide to Usability Testing](https://maze.co/guides/usability-testing/) - Beginner’s Guide to Usability Testing by Maze
### ii - Referenced Resources
- [Dogfooding GitHub Issue](https://github.com/hackforla/tdm-calculator/issues/1219) - link to GitHub
- [Previous Research](https://github.com/hackforla/tdm-calculator/wiki/Usability-Testing-Overview) - link to GitHub Wiki page
- [Miro Board ](https://miro.com/app/board/uXjVO_hT9d0=/)- link to Miro Board
- Technology Guidelines 
### iii - Contact Us
- [Our Slack channel: #tdm-ux](https://hackforla.slack.com/archives/C01S4B9QC2G)

**Return to [Contents](#contents)**
<br><br>