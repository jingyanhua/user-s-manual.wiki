## Revision Sheet
| Release No.   | Date       | Description                            |
| :------------ | :--------- | :-------------------------------       |
| Rev 1.0       | 2018-04-03 | Initial version                        |

## Table of Contents
### [1. Tables]() 
#### [1.1 MCK_BTA_SURVEY_QUEUE]()
#### [1.2 MCK_GPS_SURVEY_RESULTS]()
#### [1.3 MCK_SURVEY_LYFT_QUE]()
#### [1.4 MCK_SURVEY_MYDRIVER_QUE]()
#### [1.5 MCK_SURVEY_PCAT_CATEGORY]()
#### [1.6 MCK_UBER_QUE]()
#### [1.7 MCK_SURVEY_PURCHADING_QUE]()
#### [1.8 MCK_SURVEY_QUE]()
#### [1.9 MCK_SURVEY_QUEUE]()
#### [1.10 MCK_SURVEY_RESULTS]()
#### [1.11 MCK_SURVEY_RESULTS_KEY]()
#### [1.12 QT_SP_SURVEY_FIELDS]()
#### [1.13 QT_SP_SURVEY_RESULTS]()
#### [1.14 TEST_SURVEY_QUEUE]()
### [2. Views]() 
#### [2.1 PURCHASING_SURVEY_RESULT_VW]()
#### [2.2 SURVEY_CATEGORY_VW]()
#### [2.3 SURVEY_RESULT_VW]()
#### [2.4 TRAVEL_RESULT_VW]()
#### [2.5 TRAVWL_SURVEY_VW]()

## 1. Tables
### 1.1 MCK_BTA_SURVEY_QUEUE
### 1.2 MCK_GPS_SURVEY_RESULTS
### 1.3 MCK_SURVEY_LYFT_QUE
#### 1.3.1 Fields in MCK_SURVEY_LYFT_QUE

**EMAIL** - The recipient's email of LYFT survey.

**RIDE_TIMES** - The number of data with same recipient is processed since last send date.

**IS_FIRST_TIME** - Mark whether recipient's first processed data or not.

**LAST_SEND_DATE** - Mark the last send date of LYFT survey for the recipient.

#### 1.3.2 Purpose and example

**Purpose:**
MCK_SURVEY_LYFT_QUE table is used to determine whether a LYFT survey should sent to the recipient when data is processed by Send LYFT Surveys task, for only one LYFT survey send to a recipient in a week and only one survey triggered every 5 data, besides the first time processed data of one recipient.

**Example:**




### 1.4 MCK_SURVEY_MYDRIVER_QUE
### 1.5 MCK_SURVEY_PCAT_CATEGORY
### 1.6 MCK_UBER_QUE
### 1.7 MCK_SURVEY_PURCHADING_QUE
### 1.8 MCK_SURVEY_QUE
### 1.9 MCK_SURVEY_QUEUE
### 1.10 MCK_SURVEY_RESULTS
### 1.11 MCK_SURVEY_RESULTS_KEY
### 1.12 QT_SP_SURVEY_FIELDS
### 1.13 QT_SP_SURVEY_RESULTS
### 1.14 TEST_SURVEY_QUEUE
## 2. Views
### 2.1 PURCHASING_SURVEY_RESULT_VW
### 2.2 SURVEY_CATEGORY_VW
### 2.3 SURVEY_RESULT_VW
### 2.4 TRAVEL_RESULT_VW
### 2.5 TRAVWL_SURVEY_VW