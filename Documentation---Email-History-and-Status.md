## Table of Contents
### [1. What is SMTP Mail Queue Sender job](https://github.com/jingyanhua/user-s-manual/wiki/Documentation---Email-History-and-Status#1-what-is-smtp-mail-queue-sender-job-1)
### [2. How to use SMTP Mail Queue Sender job](https://github.com/jingyanhua/user-s-manual/wiki/Documentation---Email-History-and-Status#2-how-to-use-smtp-mail-queue-sender-job-1)

## 1. What is SMTP Mail Queue Sender job
When any email was triggered or send by Metridea Contracts, the email not sent out directly. The email will be stored in QTC_EMAIL_QUEUE table. After executing the SMTP Mail Queue Sender job, the emails in QTC_EMAIL_QUEUE table will be sent out.

## 2. How to use SMTP Mail Queue Sender job
Use an ipass survey email as the example to explain how to use the SMTP Mail Queue Sender job in following steps.

Step 1: Trigger the ipass survey email by executing the MCKSendIPassSurvey job. A record for the ipass survey email is inserted in QTC_EMAIL_QUEUE table.

![database](https://github.com/jingyanhua/user-s-manual/blob/master/database.png)

Step 2: Execute the SMTP Mail Queue Sender job by clicking Run Now.

![job](https://github.com/jingyanhua/user-s-manual/blob/master/job.png)



