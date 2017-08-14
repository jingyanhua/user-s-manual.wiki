## Table of Contents
### [1. Optimize Helpdesk Survey ](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#1optimize-helpdesk-survey) 
#### [1.1 Operation Process of Optimize Helpdesk Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#11-operation-process-of-optimize-helpdesk-survey-1)
#### [1.2 java code of Optimize Helpdesk Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#12-java-code-of-optimize-helpdesk-survey-1)
### [2. Optimize iPass Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#2-optimize-ipass-survey-1)
#### [2.1 Operation Process of Optimize iPass Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#21-operation-process-of-optimize-ipass-survey-1)
#### [2.2 java code of Optimize iPass Survey]()
### [3. Optimize Lyft Survey]()
#### [3.1 Operation Process of Optimize Lyft Survey]()
#### [3.2 java code of Optimize Lyft Survey]()
### [4. Optimize Purchasing Survey]()
#### [4.1 Operation Process of Optimize Purchasing Survey]()]()
#### [4.2 java code of Optimize Purchasing Survey]()]()
### [5. Optimize Uber Survey]()
#### [5.1 Operation Process of Optimize Uber Survey]()
#### [5.2 java code of Optimize Uber Survey]()
### [6. Global Travel Services]()
#### [6.1 Operation Process of Global Travel Services]()
#### [6.2 java code of Global Travel Services]()


## 1.Optimize Helpdesk Survey
### 1.1 Operation Process of Optimize Helpdesk Survey
When close an issue within categories flagged as Sent survey in Issue Tracker Partition, Optimize Helpdesk Survey will be sent to the Created By of issue(MCK_ISSUETRACKER.MCK_IT_CREATEDBY). The refnumber of survey is ISSUETRACKER.MCK_IT_ID and surveyid of survey is 'ISSUETRACKER2'.

Following are the steps to trigger Optimize Helpdesk Survey:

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

## 2. Optimize iPass Survey
### 2.1 Operation Process of Optimize iPass Survey
Execute the Scheduled Tasks MCKSendIPassSurvey, if there are some data match with the query of MCKSendIPassSurvey, Optimize iPass Surveys will be sent to MCK_IPASS.USER_ID. The refnumber of survey is MCK_IPASS.SESSION_ID and surveyid of survey is 'IPASS001'.

Following are the steps to trigger Optimize iPass Survey:

Step 1. Login to Metridea, click left top corner of home page to open Metridea System Administrator Menu. Click the View & Run Scheduled Tasks hyperlink. 

Step 2. Click Run Now of MCKSendIPassSurvey task. If there are some data match with the query of MCKSendIPassSurvey, Optimize iPass Surveys will be sent.

![ipass job]()

MCKSendIPassSurveyQuery: SELECT USER_ID AS TARGET, SESSION_ID AS REFNUMBER, START_TIME AS START_TIME,SESSION_LENGTH AS SESSION_LENGTH, SSID AS SSID from MCK_IPASS WHERE LAST_RUN IS NULL and CONNECT_REASON='user' order by START_TIME desc

### 2.2 java code of Optimize iPass Survey

com.proformics.web.tasks.client.mck.MCKSendIPassSurvey.java

## 3. Optimize Lyft Survey
### 3.1 Operation Process of Optimize Lyft Survey
Execute the Scheduled Tasks MCKSendLyftSurvey 5 times, if there are some data match with the query of MCKSendLyftSurvey, Optimize Lyft Surveys will be sent to MCK_RECON_GROUND_PROCESS.EMAIL. The refnumber of survey is MCK_RECON_GROUND_PROCESS.REFERENCE_KEY and surveyid of survey is 'LYFT001'.

Following are the steps to trigger Optimize Lyft Survey:

Step 1. Login to Metridea, click left top corner of home page to open Metridea System Administrator Menu. Click the View & Run Scheduled Tasks hyperlink. 

Step 2. Click Run Now of MCKSendLyftSurvey task. 

Step 3. Repeat Step 2 4 times.If there are some data match with the query of MCKSendLyftSurvey, Optimize Lyft Surveys will be sent.

![Lyft job]()

MCKSendLyftSurveyQuery: Select EMPLOYEE_ID, EMAIL, SHORT_REFERENCE as REFERENCE_KEY, DROPOFF_ADDRESS, REQUEST_DATE_LOCAL, REQUEST_TIME_LOCAL from MCK_RECON_GROUND_PROCESS where TRANSACTION_TYPE='Trip' and Service like '%lyft%' AND REQUEST_DATE > '@lastRun'


### 3.2 java code of Optimize Lyft Survey

com.proformics.web.tasks.client.mck.MCKSendLyftSurvey.java

## 4. Optimize Purchasing Survey
### 4.1 Operation Process of Optimize Purchasing Survey
### 4.2 java code of Optimize Purchasing Survey
## 5. Optimize Uber Survey
### 5.1 Operation Process of Optimize Uber Survey
### 5.2 java code of Optimize Uber Survey
## 6. Global Travel Services
### 6.1 Operation Process of Global Travel Services
### 6.2 java code of Global Travel Services




 




