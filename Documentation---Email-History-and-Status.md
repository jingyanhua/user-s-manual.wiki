## Table of Contents
### [1. What is SMTP Mail Queue Sender job](https://github.com/jingyanhua/user-s-manual/wiki/Documentation---Email-History-and-Status#1-what-is-smtp-mail-queue-sender-job-1)
### [2. How to use SMTP Mail Queue Sender job](https://github.com/jingyanhua/user-s-manual/wiki/Documentation---Email-History-and-Status#2-how-to-use-smtp-mail-queue-sender-job-1)
### [3. Fields in QTC_EMAIL_QUEUE table](https://github.com/jingyanhua/user-s-manual/wiki/Documentation---Email-History-and-Status#3-fields-in-qtc_email_queue-table-1)

## 1. What is SMTP Mail Queue Sender job
When any email was triggered or send by Metridea Contracts, the email not sent out directly. The email will be stored in QTC_EMAIL_QUEUE table. After executing the SMTP Mail Queue Sender job, the emails in QTC_EMAIL_QUEUE table will be sent out.

## 2. How to use SMTP Mail Queue Sender job
Use an ipass survey email as the example to explain how to use the SMTP Mail Queue Sender job in following steps.

Step 1: Trigger the ipass survey email by executing the MCKSendIPassSurvey job. A record for the ipass survey email is inserted in QTC_EMAIL_QUEUE table.

![database](https://github.com/jingyanhua/user-s-manual/blob/master/database.png)

Step 2: Execute the SMTP Mail Queue Sender job by clicking Run Now.

![job](https://github.com/jingyanhua/user-s-manual/blob/master/job.png)

## 3. Fields in QTC_EMAIL_QUEUE table

UNIQUEID: Unique id to mark the record

parentid

sequence

QTC_EMAIL_TO: Recipient of email

QTC_EMAIL_CC: CC of email

QTC_EMAIL_FROM: Sender of email

QTC_EMAIL_SUBJECT: Subject of email

QTC_EMAIL_MESSAGE: Content of email

QTC_EMAIL_SENTBY

QTC_EMAIL_QUEUPDATE：Update date of record

QTC_EMAIL_SENTDATE: Sentdate of email

QTC_EMAIL_STATUS: Not Sent/Sent/Error to mark the status of record

QTC_EMAIL_ERROR: Exception when send email


