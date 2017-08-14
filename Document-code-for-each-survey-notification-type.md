## Table of Contents
### [1. Optimize Helpdesk Survey ]() 
#### [1.1 Operation Process of Optimize Helpdesk Survey]()
#### [1.2 java code of Optimize Helpdesk Survey]()
### [2. Optimize iPass Survey]()
#### [2.1 Operation Process]()
#### [2.2 java code]()
### [3. Optimize Lyft Survey]()
#### [3.1 Operation Process]()
#### [3.2 java code]()
### [4. Optimize Purchasing Survey]()
#### [4.1 Operation Process]()
#### [4.2 java code]()
### [5. Optimize Uber Survey]()
#### [5.1 Operation Process]()
#### [5.2 java code]()
### [6. Global Travel Services]()
#### [6.1 Operation Process]()
#### [6.2 java code]()


## 1.Optimize Helpdesk Survey
### 1.1 Operation Process of Optimize Helpdesk Survey
When close an issue which related categories was configed as Sent survey in Issue Tracker Partition, Optimize Helpdesk Survey will be sent.

Following are the steps to trigger Optimize Helpdesk Survey.

Step 1. Login to Metridea, select Issue Tracker option in dropdown list to open Metridea Issue Tracker page. Then click the Tracker Partitions hyperlink. Click New button to open the Issue Tracker Partitions page. Create a new Issue Tracker Partition, set the Survey HTML Filename field of Categories to Simplifying_Survey_Form\Issue_PurchasingHelpdesk_survey.htm, and Survey HTML Email Filename field to Simplifying_Surveys_Email\Standard_SurveyEmail_Template.htm. Check the Send Surveys checkbox of Categories. Click the Save and Exit button.

![Partitions]()

Step 2. Back to the Metridea Issue Tracker page. Click New button in My Issues tab. For Partition, select the Issue Tracker Partition which was created in step 1.  Click the Save and Exit button.

![issue]()

Step 3. Select the All Issues tab, click the issue which was created in step 2. For status, change to Closed. Click the Save and Exit button.

![close issue]()

Step 4. Select the Closed Issues tab, verify the data in Survey column is Sent, it means the survey email is sent.

![sent]()

### 1.2 java code of Optimize Helpdesk Survey

com.proformics.web.action.IssueTrackerCommitAction.java




 




