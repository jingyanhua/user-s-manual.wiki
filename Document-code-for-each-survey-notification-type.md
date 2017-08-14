## Table of Contents
### [1. Optimize Helpdesk Survey ](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#1optimize-helpdesk-survey) 
#### [1.1 Operation Process of Optimize Helpdesk Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#11-operation-process-of-optimize-helpdesk-survey-1)
#### [1.2 java code of Optimize Helpdesk Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#12-java-code-of-optimize-helpdesk-survey-1)
### [2. Optimize iPass Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#2-optimize-ipass-survey-1)
#### [2.1 Operation Process of Optimize iPass Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#21-operation-process-of-optimize-ipass-survey-1)
#### [2.2 java code of Optimize iPass Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#22-java-code-of-optimize-ipass-survey-1)
### [3. Optimize Lyft Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#3-optimize-lyft-survey-1)
#### [3.1 Operation Process of Optimize Lyft Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#31-operation-process-of-optimize-lyft-survey-1)
#### [3.2 java code of Optimize Lyft Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#32-java-code-of-optimize-lyft-survey-1)
### [4. Optimize Purchasing Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#4-optimize-purchasing-survey-1)
#### [4.1 Operation Process of Optimize Purchasing Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#41-operation-process-of-optimize-purchasing-survey-1)
#### [4.2 java code of Optimize Purchasing Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#42-java-code-of-optimize-purchasing-survey-1)
### [5. Optimize Uber Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#5-optimize-uber-survey-1)
#### [5.1 Operation Process of Optimize Uber Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#51-operation-process-of-optimize-uber-survey-1)
#### [5.2 java code of Optimize Uber Survey](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#52-java-code-of-optimize-uber-survey-1)
### [6. Global Travel Services](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#6-global-travel-services-1)
#### [6.1 Operation Process of Global Travel Services](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#61-operation-process-of-global-travel-services-1)
#### [6.2 java code of Global Travel Services](https://github.com/jingyanhua/user-s-manual/wiki/Document-code-for-each-survey-notification-type#62-java-code-of-global-travel-services-1)


## 1.Optimize Helpdesk Survey
### 1.1 Operation Process of Optimize Helpdesk Survey
When close an issue within categories flagged as Sent survey in Issue Tracker Partition, Optimize Helpdesk Survey will be sent to the Created By of issue(MCK_ISSUETRACKER.MCK_IT_CREATEDBY). The refnumber of survey is ISSUETRACKER.MCK_IT_ID and surveyid of survey is 'ISSUETRACKER2'.

Following are the steps to trigger Optimize Helpdesk Survey:

Step 1. Login to Metridea, select Issue Tracker option in dropdown list to open Metridea Issue Tracker page. Then click the Tracker Partitions hyperlink. Click New button to open the Issue Tracker Partitions page. Create a new Issue Tracker Partition, set the Survey HTML Filename field of Categories to Simplifying_Survey_Form\Issue_PurchasingHelpdesk_survey.htm, and Survey HTML Email Filename field to Simplifying_Surveys_Email\Standard_SurveyEmail_Template.htm. Check the Send Surveys checkbox of Categories. Click the Save and Exit button.

![Partitions](https://github.com/jingyanhua/user-s-manual/blob/master/partitions.png)

Step 2. Back to the Metridea Issue Tracker page. Click New button in My Issues tab. For Partition, select the Issue Tracker Partition which was created in step 1.  Click the Save and Exit button.

![issue](https://github.com/jingyanhua/user-s-manual/blob/master/issue.png)

Step 3. Select the All Issues tab, click the issue which was created in step 2. For status, change to Closed. Click the Save and Exit button.

![close issue](https://github.com/jingyanhua/user-s-manual/blob/master/close%20issue.png)

Step 4. Select the Closed Issues tab, verify the data in Survey column is Sent, it means the survey email is sent.

![sent](https://github.com/jingyanhua/user-s-manual/blob/master/sent.png)

### 1.2 java code of Optimize Helpdesk Survey

com.proformics.web.action.IssueTrackerCommitAction.java

## 2. Optimize iPass Survey
### 2.1 Operation Process of Optimize iPass Survey
Execute the Scheduled Tasks MCKSendIPassSurvey, if there are some data match with the query of MCKSendIPassSurvey, Optimize iPass Surveys will be sent to MCK_IPASS.USER_ID. The refnumber of survey is MCK_IPASS.SESSION_ID and surveyid of survey is 'IPASS001'.

Following are the steps to trigger Optimize iPass Survey:

Step 1. Login to Metridea, click left top corner of home page to open Metridea System Administrator Menu. Click the View & Run Scheduled Tasks hyperlink. 

Step 2. Click Run Now of MCKSendIPassSurvey task. If there are some data match with the query of MCKSendIPassSurvey, Optimize iPass Surveys will be sent.

![ipass job](https://github.com/jingyanhua/user-s-manual/blob/master/ipass%20job.png)

MCKSendIPassSurveyQuery: SELECT USER_ID AS TARGET, SESSION_ID AS REFNUMBER, START_TIME AS START_TIME,SESSION_LENGTH AS SESSION_LENGTH, SSID AS SSID from MCK_IPASS WHERE LAST_RUN IS NULL and CONNECT_REASON='user' order by START_TIME desc

### 2.2 java code of Optimize iPass Survey

com.proformics.web.tasks.client.mck.MCKSendIPassSurvey.java

## 3. Optimize Lyft Survey
### 3.1 Operation Process of Optimize Lyft Survey
Execute the Scheduled Tasks MCKSendLyftSurvey, if there are some data match with the query of MCKSendLyftSurvey, Optimize Lyft Surveys will be sent to MCK_RECON_GROUND_PROCESS.EMAIL. The refnumber of survey is MCK_RECON_GROUND_PROCESS.REFERENCE_KEY and surveyid of survey is 'LYFT001'.It should be noted that after the first survey for a recipient is sent, every 5 data for the same recipient only trigger one survey. For example, recipient A had not received any Lyft survey, and there is only one data match the query for A, after the first time to execute MCKSendLyftSurvey, survey email will be triggered. If recipient A had received Lyft survey,  and there is only one data match the query for A, then need execute MCKSendLyftSurvey 5 times. Another important point is the Lyft survey only be triggered one time for same recipient in 7 days.

Following are the steps to trigger Optimize Lyft Survey:

Step 1. Login to Metridea, click left top corner of home page to open Metridea System Administrator Menu. Click the View & Run Scheduled Tasks hyperlink. 

Step 2. Click Run Now of MCKSendLyftSurvey task. 

Step 3. Repeat Step 2 more 4 times.If there are some data match with the query of MCKSendLyftSurvey, Optimize Lyft Surveys will be sent.

![Lyft job](https://github.com/jingyanhua/user-s-manual/blob/master/Lyft%20job.png)

MCKSendLyftSurveyQuery: Select EMPLOYEE_ID, EMAIL, SHORT_REFERENCE as REFERENCE_KEY, DROPOFF_ADDRESS, REQUEST_DATE_LOCAL, REQUEST_TIME_LOCAL from MCK_RECON_GROUND_PROCESS where TRANSACTION_TYPE='Trip' and Service like '%lyft%' AND REQUEST_DATE > '@lastRun'


### 3.2 java code of Optimize Lyft Survey

com.proformics.web.tasks.client.mck.MCKSendLyftSurvey.java

## 4. Optimize Purchasing Survey
### 4.1 Operation Process of Optimize Purchasing Survey
Execute the Scheduled Tasks MCKSendPurchasingSurvey, if there are some data match with the query of MCKSendPurchasingSurvey, Optimize purchasing Surveys will be sent to 
XXMCK_PROCURE.PCM_REQUISITIONS_D_V@MCK_PROCURE.REQUESTED_BY_EMAIL. The refnumber of survey is XXMCK_PROCURE.PCM_REQUISITIONS_D_V@MCK_PROCURE.SRC_REQUISITION_ID and surveyid of survey is 'GPS002'.

Following are the steps to trigger Optimize Purchasing Survey:

Step 1. Login to Metridea, click left top corner of home page to open Metridea System Administrator Menu. Click the View & Run Scheduled Tasks hyperlink. 

Step 2. Click Run Now of MCKSendPurchasingSurvey task. If there are some data match with the query of MCKSendPurchasingSurvey, Optimize Purchasing Surveys will be sent.

![purchasing job](https://github.com/jingyanhua/user-s-manual/blob/master/purchasing%20job.png)

MCKSendPurchasingSurveyQuery: select REQUESTED_BY_EMAIL as TARGET,'Test Items' as PURCHASE, SRC_CREATED_BY_LOGIN as FMNO,'COUPA' as VIA, 'Test Line Desc' as LINE_DESC, SRC_REQUISITION_ID as REQUISITION_ID, FDW_REQUISITION_ID,SUBMITTED_DATE from XXMCK_PROCURE.PCM_REQUISITIONS_D_V@MCK_PROCURE R where R.STATUS='received' AND R.UPDATE_DATE > '@lastRun'

### 4.2 java code of Optimize Purchasing Survey

com.proformics.web.tasks.client.mck.MCKSendPurchasingSurvey.java

## 5. Optimize Uber Survey
### 5.1 Operation Process of Optimize Uber Survey
Execute the Scheduled Tasks MCKSendUberSurvey, if there are some data match with the query of MCKSendUberSurvey, Optimize Uber Surveys will be sent to MCK_RECON_GROUND_PROCESS.EMAIL. The refnumber of survey is MCK_RECON_GROUND_PROCESS.REFERENCE_KEY and surveyid of survey is 'UBER001'. It should be noted that after the first survey for a recipient is sent, every 5 data for the same recipient only trigger one survey. For example, recipient A had not received any Uber survey, and there is only one data match the query for A, after the first time to execute MCKSendUberSurvey, survey email will be triggered. If recipient A had received Uber survey,  and there is only one data match the query for A, then need execute MCKSendUberSurvey 5 times.

Following are the steps to trigger Optimize Uber Survey:

Step 1. Login to Metridea, click left top corner of home page to open Metridea System Administrator Menu. Click the View & Run Scheduled Tasks hyperlink. 

Step 2. Click Run Now of MCKSendUberSurvey task. 

Step 3. Repeat Step 2 more 4 times.If there are some data match with the query of MCKSendUberSurvey, Optimize Uber Surveys will be sent.

![Uber job](https://github.com/jingyanhua/user-s-manual/blob/master/Uber%20job.png)

MCKSendUberSurveyQuery: Select EMPLOYEE_ID, EMAIL, SHORT_REFERENCE as REFERENCE_KEY, DROPOFF_ADDRESS, REQUEST_DATE_LOCAL, REQUEST_TIME_LOCAL from MCK_RECON_GROUND_PROCESS where TRANSACTION_TYPE='Trip' and Service like '%uber%' AND REQUEST_DATE > '@lastRun'

### 5.2 java code of Optimize Uber Survey

com.proformics.web.tasks.client.mck.MCKSendUberSurvey.java

## 6. Global Travel Services
### 6.1 Operation Process of Global Travel Services
Global Travel Services have 4 different type: Online, Offline, ETS and global event desk.Execute the Scheduled Tasks GlobalTravelerSurvey1, if there are some data match with the query of GlobalTravelerSurvey1, Global Travel Services Surveys will be sent to MCKBTA_PRET_ALL.MCKBTA_PRET_TRAVFMNO@mckinsey.com. The refnumber of survey is MCKBTA_PRET_ALL. MCKBTA_PRET_PNR+“|”+MCKBTA_PRET_ALL.MCKBTA_PRET_TICKETNUM and surveyid of survey is 'GTS003_Online' or 'GTS003_Offline' or 'GTS003_ETS' or 'GTS003_GED'. It should be noted that only 25% of the global event desk is randomly selected to sent survey email and only 10% of Online, Offline, ETS is randomly selected to sent survey email. For example, there are 100 records of Online, Offline, ETS in total, 10 records of them are randomly selected to sent survey email.

Following are the steps to trigger Global Travel Services Survey:

Step 1. Login to Metridea, click left top corner of home page to open Metridea System Administrator Menu. Click the View & Run Scheduled Tasks hyperlink. 

Step 2. Click Run Now of GlobalTravelerSurvey1 task. If there are some data match with the query of GlobalTravelerSurvey1, Global Travel Services Surveys will be sent.

![Global Travel job](https://github.com/jingyanhua/user-s-manual/blob/master/GlobalTraveler%20job.png)

GlobalTravelerSurvey1SurveyQuery: select MCKBTA_PRET_TRAVFMNO,MCKBTA_PRET_LASTNAME,MCKBTA_PRET_FIRSTNAME,NULL,0,'N','N',MCKBTA_PRET_DDATE,MCKBTA_PRET_ROUTE,'',pticket,'','',bookedtype from
(select  MCKBTA_PRET_TRAVFMNO,MCKBTA_PRET_LASTNAME,MCKBTA_PRET_FIRSTNAME,MCKBTA_PRET_DDATE,MCKBTA_PRET_ROUTE,MCKBTA_PRET_PNR||'|'|| MCKBTA_PRET_TICKETNUM AS PTICKET,
ROW_NUMBER() OVER (PARTITION BY MCKBTA_PRET_TRAVFMNO ORDER BY MCKBTA_PRET_TRAVFMNO) RN, CASE WHEN TO_CHAR(MCKBTA_PRET_BOOKDATE,'HH24:MI:SS') NOT BETWEEN WM.START_TIME AND WM.END_TIME THEN 'ETS' ELSE (CASE INTERACTIVE WHEN 'True' then 'Online' when 'False' then 'OFFline' else 'NOTYPE' END) END AS bookedtype from MCKBTA_PRET_all
left join MCK_MARKET_WORKTIME_MAP WM ON MCKBTA_PRET_ALL.MCKBTA_PRET_CUST = WM.CUST_ID AND to_char(MCKBTA_PRET_ALL.mckbta_pret_bookdate,'D') = wm.week
 where regexp_like(MCKBTA_PRET_TRAVFMNO,'[0-9][0-9][0-9][0-9][0-9][0-9]') AND NOT MCKBTA_PRET_TRAVFMNO IN 
 ( SELECT MCK_BTA_TRAVFMNO FROM MCK_BTA_SURVEY_QUEUE WHERE MONTHS_BETWEEN(sysdate,MCK_BTA_SENT_DATE) <= 2 OR MCK_BTA_SENT_DATE IS NULL) 
 AND NOT mckbta_PRET_TRAVFMNO IS NULL AND NOT mckbta_PRET_DDATE IS NULL AND TRIM(mckbta_PRET_LOADDATE)= TRIM(SYSDATE - 1) AND NOT UNIQUEID IN 
 (  SELECT UNIQUEID FROM mckbta_PRET_ALL PA LEFT JOIN mck_bta_flight BF on PA.MCKBTA_PRET_PNR = BF.PNR_LOCATOR
 AND PA.mckbta_PRET_TICKETNUM = BF.TICKETNUM WHERE BF.PCC_BOOKING = 'H25L'))
 WHERE RN = 1 AND ROWNUM <=(SELECT ROUND(COUNT(*)/10) 
 FROM mckbta_PRET_ALL WHERE TRIM(mckbta_PRET_LOADDATE) = TRIM(SYSDATE - 1)
  AND NOT UNIQUEID IN (
  SELECT UNIQUEID FROM mckbta_PRET_ALL PA LEFT JOIN 
  mck_bta_flight bf on PA.mckbta_PRET_pnr=bf.PNR_LOCATOR and PA.mckbta_PRET_TICKETNUM=bf.ticketnum where bf.PCC_BOOKING = 'H25L'))

### 6.2 java code of Global Travel Services

com.proformics.web.tasks.client.mck.MCKSendGlobalTravelSurvey.java


 




