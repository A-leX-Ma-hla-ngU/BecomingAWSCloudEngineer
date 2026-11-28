# Working with AWS Lambda

## Lab journey

This document described the step‑by‑step journey taken while completing the "Working with AWS Lambda" lab. The narrative was written in past tense to reflect the sequence of actions and decisions during the lab. The lab deployed and configured a serverless solution where a Lambda function generated a daily sales analysis report by pulling data from a MySQL database on an EC2 LAMP instance and emailing the results via Amazon SNS.

---

## Overview

I deployed a Lambda‑based serverless solution that generated a sales analysis report each day. The solution used:

- AWS Lambda (two functions: a report generator and a data extractor)
- AWS Systems Manager Parameter Store (to store DB connection information)
- Amazon EC2 (LAMP instance hosting the cafe database)
- Amazon SNS (to send the report by email)
- Amazon EventBridge / CloudWatch Events (to schedule the report)

Architecture diagram: (insert screenshot or diagram)

Screenshot placeholder: 
<img width="846" height="468" alt="Screenshot 2026-11-28 at 19 27 45" src="https://github.com/user-attachments/assets/aa13b706-6856-4e68-92ab-272cb9385e40" />
---

## Objectives accomplished

I completed the following objectives during the lab:

- I identified the required IAM permissions for Lambda functions that accessed other AWS services.
- I created a Lambda layer to satisfy external (PyMySQL) dependencies.
- I created two Lambda functions: one to extract data and another to orchestrate the report and send notifications.
- I deployed and tested a scheduled Lambda function that invoked another function.
- I used CloudWatch Logs to troubleshoot and resolve a timeout/network issue.

---

## Duration

The lab required approximately 60 minutes to complete.

---

## Walkthrough (journey)

This section narrated the lab steps I followed, grouped into tasks. For each important step I left room for one or more screenshots.

### Task 1 — Observing IAM role settings

I inspected IAM roles before creating functions so I understood which permissions would be needed.

- I opened the IAM console and viewed Roles.
- I searched for roles containing `sales` and examined `salesAnalysisReportRole`.
  - I confirmed that `lambda.amazonaws.com` was a trusted entity under Trust relationships.
  - I reviewed the attached policies: `AmazonSNSFullAccess`, `AmazonSSMReadOnlyAccess`, `AWSLambdaBasicRunRole`, and `AWSLambdaRole`.

Screenshot placeholder: 

<img width="540" height="316" alt="Screenshot 2026-07-05 at 22 36 52" src="https://github.com/user-attachments/assets/0c4c10de-7817-4832-92fe-aa5393b1de55" />
<img width="542" height="733" alt="Screenshot 2026-07-05 at 22 37 15" src="https://github.com/user-attachments/assets/e91fe686-e82b-46c1-8f66-bbe2c6ff41c5" />
<img width="523" height="416" alt="Screenshot 2026-07-05 at 22 37 31" src="https://github.com/user-attachments/assets/e0f400e5-5fd9-45a2-a931-50f6cce42e4e" />
<img width="503" height="576" alt="Screenshot 2026-07-05 at 22 40 56" src="https://github.com/user-attachments/assets/d7f18332-c5dc-46bb-8f70-ea5d7e16f549" />


- I then inspected `salesAnalysisReportDERole` and confirmed it had `AWSLambdaBasicRunRole` and `AWSLambdaVPCAccessRunRole` attached so the function could write logs and attach to a VPC.

Screenshot placeholder: 

<img width="554" height="348" alt="Screenshot 2026-07-05 at 22 42 27" src="https://github.com/user-attachments/assets/88fd421e-ecf4-445e-8260-67adf2c794e4" />
<img width="548" height="670" alt="Screenshot 2026-07-05 at 22 43 03" src="https://github.com/user-attachments/assets/09ef9d1a-031c-426d-938b-65471f8c5062" />
<img width="553" height="742" alt="Screenshot 2026-07-05 at 22 44 33" src="https://github.com/user-attachments/assets/2a0de15a-72ca-4aca-b492-c227ec173dd8" />

---

### Task 2 — Creating a Lambda layer and data extractor function

I prepared and uploaded the library and the data extractor function.

- I downloaded the two provided zip files: `pymysql-v3.zip` and `salesAnalysisReportDataExtractor-v3.zip`.

- I created a Lambda layer named `pymysqlLibrary` and uploaded `pymysql-v3.zip` as version 1, selecting Python 3.9 as the compatible runtime.

Screenshot placeholder: 

<img width="310" height="447" alt="Screenshot 2026-07-05 at 22 51 38" src="https://github.com/user-attachments/assets/af22cd59-a0f0-4b3c-8c03-be9abd7d7599" />
<img width="819" height="361" alt="Screenshot 2026-07-05 at 22 52 07" src="https://github.com/user-attachments/assets/43e56d95-e8b5-427f-a7cc-b5bd31eab48a" />
<img width="819" height="673" alt="Screenshot 2026-07-05 at 22 57 40" src="https://github.com/user-attachments/assets/278e503a-64b5-4373-a258-99df328a3977" />
<img width="821" height="201" alt="Screenshot 2026-07-05 at 22 58 06" src="https://github.com/user-attachments/assets/bcb3625a-5c2c-4b80-829e-138a1afc85de" />



- I created the `salesAnalysisReportDataExtractor` function (author from scratch, Python 3.9) and assigned the existing role `salesAnalysisReportDERole`.

Screenshot placeholder: 

<img width="816" height="460" alt="Screenshot 2026-07-05 at 23 01 07" src="https://github.com/user-attachments/assets/c8636f29-03f8-466e-9747-dc9d336d29d3" />
<img width="834" height="735" alt="Screenshot 2026-07-05 at 23 03 32" src="https://github.com/user-attachments/assets/026269d9-5e26-47a2-822c-82d6a3a4bcb5" />
<img width="796" height="538" alt="Screenshot 2026-07-05 at 23 06 34" src="https://github.com/user-attachments/assets/62ea912e-0573-40ba-9f71-af4695468bfb" />
<img width="827" height="403" alt="Screenshot 2026-07-05 at 23 10 05" src="https://github.com/user-attachments/assets/3650fcdf-e68e-4aa9-90f7-caeea2bfd4de" />
<img width="838" height="724" alt="Screenshot 2026-07-05 at 23 10 36" src="https://github.com/user-attachments/assets/2f4005cb-752e-4165-b607-261403b89456" />


- I added the `pymysqlLibrary` layer (version 1) to the function so it could import PyMySQL without bundling it in the deployment package.

Screenshot placeholder: `screenshots/add_layer_to_function.png` — (Layers panel showing the layer attached)

- I uploaded the `salesAnalysisReportDataExtractor-v3.zip` package, set the handler to `salesAnalysisReportDataExtractor.lambda_handler`, and reviewed the Python code in the console editor. The code expected the database connection info (dbURL, dbName, dbUser, dbPassword) in the event payload.

Screenshot placeholder: 

<img width="317" height="193" alt="Screenshot 2026-07-05 at 23 11 04" src="https://github.com/user-attachments/assets/50b10f52-9f4a-4996-b4b7-aeeb4878c996" />
<img width="839" height="744" alt="Screenshot 2026-07-05 at 23 15 54" src="https://github.com/user-attachments/assets/1d5e64cd-d80e-4aeb-b241-ddd2e333677c" />
<img width="806" height="830" alt="Screenshot 2026-07-05 at 23 16 34" src="https://github.com/user-attachments/assets/2237a2d2-451f-4226-968e-9d2e7d05c8c3" />
<img width="1081" height="424" alt="Screenshot 2026-07-05 at 23 17 56" src="https://github.com/user-attachments/assets/356f5fd4-96d1-402a-bcfd-324dfd944a46" />
<img width="1680" height="1050" alt="Screenshot 2026-07-05 at 23 18 34" src="https://github.com/user-attachments/assets/509386ed-22a5-4dd5-9024-e51ce7ca9261" />
<img width="747" height="216" alt="Screenshot 2026-07-05 at 23 19 06" src="https://github.com/user-attachments/assets/73b6f06e-f03b-42ec-ae96-df407c09757c" />

<img width="793" height="533" alt="Screenshot 2026-07-05 at 23 20 07" src="https://github.com/user-attachments/assets/640ca180-6340-453b-b209-682e1ae579f9" />
<img width="772" height="138" alt="Screenshot 2026-07-05 at 23 22 01" src="https://github.com/user-attachments/assets/84ac047f-40d7-447d-a8e4-01fc066dac3d" />
<img width="805" height="457" alt="Screenshot 2026-07-05 at 23 23 47" src="https://github.com/user-attachments/assets/e62acffc-79cd-4538-9fa6-6587ffcb5943" />

<img width="1680" height="1050" alt="Screenshot 2026-07-05 at 23 28 24" src="https://github.com/user-attachments/assets/9adc0b67-a8a1-47cc-b1ba-befedc75f5e3" />



- I configured VPC settings for the function to allow it to reach the EC2 database. I selected the VPC named `Cafe VPC`, the `Cafe Public Subnet 1`, and the `CafeSecurityGroup` security group.

Screenshot placeholder: 

<img width="502" height="534" alt="Screenshot 2026-07-05 at 23 32 04" src="https://github.com/user-attachments/assets/3f4ca891-8a35-4f04-9bdb-b3f91493dcec" />
<img width="802" height="634" alt="Screenshot 2026-07-05 at 23 32 27" src="https://github.com/user-attachments/assets/09894cb8-09d5-4d0d-b0b4-4c33a527d732" />
<img width="1013" height="544" alt="Screenshot 2026-07-05 at 23 33 47" src="https://github.com/user-attachments/assets/cc070158-b7fb-4f92-b5c5-9133e4cad396" />

<img width="584" height="38" alt="Screenshot 2026-07-05 at 23 34 30" src="https://github.com/user-attachments/assets/e1a0a322-aa5d-4bda-9260-44fd23f66802" />

<img width="771" height="120" alt="Screenshot 2026-07-05 at 23 53 02" src="https://github.com/user-attachments/assets/b331dcb8-75d8-41ea-b1d4-5aa9b3d48ad5" />

<img width="769" height="150" alt="Screenshot 2026-07-05 at 23 53 46" src="https://github.com/user-attachments/assets/ee55074d-6e8c-4cb7-8f90-c2fc19390c04" />

<img width="761" height="328" alt="Screenshot 2026-07-05 at 23 54 10" src="https://github.com/user-attachments/assets/6c9672ad-9345-4c67-84cf-f76ed3241aa4" />


---

### Task 3 — Testing and troubleshooting the data extractor

I tested the data extractor and resolved an initial timeout.

- I opened Systems Manager Parameter Store and copied the four parameters that stored the DB connection information: `/cafe/dbUrl`, `/cafe/dbName`, `/cafe/dbUser`, `/cafe/dbPassword`.

Screenshot placeholder: 

<img width="270" height="155" alt="Screenshot 2026-07-05 at 23 59 50" src="https://github.com/user-attachments/assets/dc066c20-f17d-4cf7-ad0f-2b927d4a115f" />
<img width="801" height="653" alt="Screenshot 2026-07-06 at 00 00 48" src="https://github.com/user-attachments/assets/dfadcfc2-4355-4890-a139-e725f9bf3305" />
<img width="345" height="52" alt="Screenshot 2026-07-06 at 00 02 06" src="https://github.com/user-attachments/assets/e8386465-b8c7-4e78-99be-1ed3f1762b6f" />
<img width="288" height="46" alt="Screenshot 2026-07-06 at 00 02 18" src="https://github.com/user-attachments/assets/1fd18c27-048e-44e8-ba2f-d2da13caa44a" />
<img width="302" height="56" alt="Screenshot 2026-07-06 at 00 02 29" src="https://github.com/user-attachments/assets/dbf4538b-b653-40e6-88d4-427e506861d0" />
<img width="306" height="70" alt="Screenshot 2026-07-06 at 00 02 34" src="https://github.com/user-attachments/assets/a1e1201b-e250-48ba-8b68-48b8e518920b" />


<img width="646" height="171" alt="Screenshot 2026-07-06 at 00 06 04" src="https://github.com/user-attachments/assets/68fe93b8-37a2-4a34-ba4d-b7de64e358ca" />


- I configured a Lambda test event (`SARDETestEvent`) and supplied the DB parameters in the JSON event body.

Screenshot placeholder:

<img width="834" height="636" alt="Screenshot 2026-07-06 at 00 06 44" src="https://github.com/user-attachments/assets/75659203-ae84-4a87-8675-fd004d61376f" />
<img width="735" height="563" alt="Screenshot 2026-07-06 at 00 08 31" src="https://github.com/user-attachments/assets/05732028-dfbe-40ba-b581-8d1aa6e668d8" />

<img width="805" height="386" alt="Screenshot 2026-07-06 at 00 09 10" src="https://github.com/user-attachments/assets/bed69d4b-ed46-4f38-93d3-b52bd0431f7b" />

<img width="764" height="353" alt="Screenshot 2026-07-06 at 00 13 01" src="https://github.com/user-attachments/assets/d1720cb2-d4b0-4122-a968-66ed06434838" />

<img width="1671" height="197" alt="Screenshot 2026-07-06 at 00 13 37" src="https://github.com/user-attachments/assets/3140ec4d-f926-499a-ac15-35ad2ce83747" />



- The first test produced a timeout error: "Task timed out after 3.00 seconds." I inspected the Execution result and CloudWatch log output to gather details.

Screenshot placeholder: 

<img width="1656" height="218" alt="Screenshot 2026-07-06 at 00 13 52" src="https://github.com/user-attachments/assets/86411dce-5d59-4329-af29-274b0fe36cef" />

<img width="755" height="652" alt="Screenshot 2026-07-06 at 00 16 28" src="https://github.com/user-attachments/assets/9543fb1a-cde0-4268-b4de-c616b313590f" />

<img width="738" height="298" alt="Screenshot 2026-07-06 at 00 17 21" src="https://github.com/user-attachments/assets/daf22901-0323-463f-8beb-1bc6843628d3" />


- I analyzed the cause and found the function was unable to connect to the MySQL server on port 3306 because the EC2 instance security group did not allow inbound traffic on 3306 from the Lambda's security group or subnet.

- I updated the EC2 instance security group inbound rule to allow MySQL (TCP 3306) from the Lambda's security group (or the appropriate subnet range). After saving the change I tested the function again.

Screenshot placeholder: 

<img width="748" height="288" alt="Screenshot 2026-07-06 at 00 19 22" src="https://github.com/user-attachments/assets/e0929672-2b00-46ce-be6e-35f0030ffa9a" />
<img width="249" height="356" alt="Screenshot 2026-07-06 at 00 20 05" src="https://github.com/user-attachments/assets/50197e28-30bb-47c6-ae21-614fb646a1cc" />
<img width="792" height="653" alt="Screenshot 2026-07-06 at 00 20 34" src="https://github.com/user-attachments/assets/49ad6e8f-d169-49b5-8931-36b1d1608aa7" />

<img width="760" height="434" alt="Screenshot 2026-07-06 at 00 23 08" src="https://github.com/user-attachments/assets/d53e82a8-90ea-4059-9019-20446e4ecae7" />

<img width="828" height="660" alt="Screenshot 2026-07-06 at 00 26 04" src="https://github.com/user-attachments/assets/b66928a8-efbe-4847-9cce-599eaf79b044" />

<img width="838" height="356" alt="Screenshot 2026-07-06 at 00 30 40" src="https://github.com/user-attachments/assets/59fbc38d-0a97-4d2a-b917-adea9e518118" />




- After the security group update the test succeeded. The Lambda returned statusCode 200 and an empty body (because there were no orders yet).

Screenshot placeholder: 

<img width="804" height="230" alt="Screenshot 2026-07-06 at 00 31 26" src="https://github.com/user-attachments/assets/d5c8d427-d964-455e-887b-c2e8daa97739" />

<img width="768" height="213" alt="Screenshot 2026-07-06 at 00 31 42" src="https://github.com/user-attachments/assets/11e5133f-43dc-4a1f-b41a-c0f7c2b9ffbc" />

<img width="803" height="656" alt="Screenshot 2026-07-06 at 01 04 03" src="https://github.com/user-attachments/assets/344a3189-f796-49c4-a7f0-fa0a673d8dce" />



---

### Task 3.4 — Populating the database and re-testing

I populated the database by placing sample orders on the café website.

- I located the public IP of the EC2 instance running the café app (`CafeInstance`) and opened the site at `http://<publicIP>/cafe`.

Screenshot placeholder: 

<img width="860" height="901" alt="Screenshot 2026-07-06 at 01 04 38" src="https://github.com/user-attachments/assets/911d6f28-6412-4bb1-83dc-b99c756c6284" />


- I placed several orders from the website Menu to create order rows in the `cafe_db` database.

Screenshot placeholder: 

<img width="856" height="679" alt="Screenshot 2026-07-06 at 01 05 22" src="https://github.com/user-attachments/assets/dd216056-ef4c-448d-9ccf-302a18d3b42b" />

- I re-ran the `salesAnalysisReportDataExtractor` test and confirmed the returned JSON body included product quantity details.

Screenshot placeholder: 

<img width="742" height="320" alt="Screenshot 2026-07-06 at 01 05 54" src="https://github.com/user-attachments/assets/0e4ce407-cab6-4ea7-9d6a-cfa984832c8b" />
<img width="748" height="461" alt="Screenshot 2026-07-06 at 01 06 19" src="https://github.com/user-attachments/assets/407c0cab-7ea9-448b-a660-b354f19bf4ba" />

---

### Task 4 — Configuring notifications (SNS)

I created an SNS topic and subscribed an email endpoint.

- I created a Standard SNS topic named `salesAnalysisReportTopic` with display name `SARTopic` and saved the ARN for later.

Screenshot placeholder: 

<img width="827" height="383" alt="Screenshot 2026-07-06 at 01 08 37" src="https://github.com/user-attachments/assets/6c0492a2-b46a-4111-aed9-f109458b94cf" />
<img width="800" height="620" alt="Screenshot 2026-07-06 at 01 09 35" src="https://github.com/user-attachments/assets/d04bd7f3-a858-4d94-9ea4-d0ed73094641" />
<img width="1426" height="449" alt="Screenshot 2026-07-06 at 01 10 02" src="https://github.com/user-attachments/assets/7cf7604b-93ff-4a97-b426-6699bf452b3d" />



- I created an Email subscription for my inbox and confirmed the subscription from the email link.

Screenshot placeholder: 
<img width="1263" height="260" alt="Screenshot 2026-07-06 at 01 10 45" src="https://github.com/user-attachments/assets/c5a58895-5935-49bc-af99-d7c33fa050e5" />
<img width="829" height="187" alt="Screenshot 2026-07-06 at 01 11 21" src="https://github.com/user-attachments/assets/867bbaa6-90f1-46e1-a0da-e9302bd3440f" />
<img width="792" height="533" alt="Screenshot 2026-07-06 at 01 11 59" src="https://github.com/user-attachments/assets/bd2da630-2e43-42dc-b489-9e447f27e0d9" />
<img width="1307" height="504" alt="Screenshot 2026-07-06 at 01 12 45" src="https://github.com/user-attachments/assets/7cc43763-dad5-4cc6-84d7-1428ac5d61e6" />



---

### Task 5 — Creating the salesAnalysisReport Lambda function

I created and configured the orchestrator function that retrieved the DB parameters, invoked the extractor, formatted results, and published to SNS.

- I connected to the CLI Host EC2 instance using EC2 Instance Connect and ran `aws configure` to supply the access key, secret, region `us-west-2`, and output format `json`.

Screenshot placeholder:
<img width="506" height="164" alt="Screenshot 2026-07-06 at 01 20 46" src="https://github.com/user-attachments/assets/1048a3b8-8e0d-4887-94a5-6eda961d4856" />
<img width="1680" height="1050" alt="Screenshot 2026-07-06 at 01 21 08" src="https://github.com/user-attachments/assets/8436a824-618a-4056-8c54-786f70fee0d5" />
<img width="809" height="379" alt="Screenshot 2026-07-06 at 01 22 10" src="https://github.com/user-attachments/assets/de5a9f88-6fb5-475f-93bd-26851004a9e3" />


- From the activity-files directory on the CLI Host I confirmed `salesAnalysisReport-v2.zip` was present, retrieved the `salesAnalysisReportRole` ARN from IAM, and ran the `aws lambda create-function` command to create the function with Python 3.9 and handler `salesAnalysisReport.lambda_handler`.

Screenshot placeholder: 

<img width="349" height="62" alt="Screenshot 2026-07-06 at 01 22 25" src="https://github.com/user-attachments/assets/8977fd80-4447-48df-8e1b-8de0cf8c9e52" />
<img width="561" height="97" alt="Screenshot 2026-07-06 at 01 24 43" src="https://github.com/user-attachments/assets/411acf0a-ccfc-49ef-8bf6-2714f7c3e92a" />


<img width="542" height="241" alt="Screenshot 2026-07-06 at 01 27 22" src="https://github.com/user-attachments/assets/f8dc9223-fc70-4ab8-b2c1-2d88f9e8adc5" />

<img width="835" height="166" alt="Screenshot 2026-07-06 at 01 38 10" src="https://github.com/user-attachments/assets/e276b892-bd89-4a33-abe9-3b2dc16ac0ae" />

<img width="840" height="194" alt="Screenshot 2026-07-29 at 17 17 30" src="https://github.com/user-attachments/assets/6a3f3c92-33b9-4c50-aa84-bb856760a5a9" />



- I opened the function in the Lambda console, added an environment variable `topicARN` with the SNS ARN, and saved the configuration.

Screenshot placeholder: 

`screenshots/environment_variable_topicARN.png` — (Environment variables panel showing topicARN)

- I created a test event (`SARTestEvent`) and invoked the function. The first run succeeded (or, if it timed out due to cold start, I re-ran after increasing timeout). The function returned statusCode 200 and a body noting the report was sent.

Screenshot placeholder: 

<img width="924" height="317" alt="Screenshot 2026-07-30 at 16 01 53" src="https://github.com/user-attachments/assets/74ddd8ca-548e-4b1d-a6d2-ec4e86921bbb" />
<img width="677" height="319" alt="Screenshot 2026-07-30 at 16 02 07" src="https://github.com/user-attachments/assets/925bbb78-9cee-49fb-8900-8afb9fac6c35" />



---

### Task 5.6 — Scheduling the report (CloudWatch Events / EventBridge)

I added an EventBridge rule as a trigger to run the `salesAnalysisReport` function Monday through Saturday at the scheduled UTC time.

- I added a trigger on the function using EventBridge and created a rule named `salesAnalysisReportDailyTrigger` with a cron schedule expression such as `cron(0 20 ? * MON-SAT *)` (adjusted for UTC to match 8 PM local target time as required).

Screenshot placeholder: 
<img width="832" height="702" alt="Screenshot 2026-07-30 at 16 40 52" src="https://github.com/user-attachments/assets/afed9191-1c0d-4d7a-b523-ac240bdbc4e8" />
<img width="791" height="430" alt="Screenshot 2026-07-30 at 16 46 59" src="https://github.com/user-attachments/assets/00db3b32-4013-4a51-ae60-7b07e8838da5" />
<img width="790" height="409" alt="Screenshot 2026-07-30 at 16 49 02" src="https://github.com/user-attachments/assets/9842e83a-18d2-4a9a-bc90-15ae75ad45b8" />



- I verified that an email arrived after the scheduled invocation.

Screenshot placeholder:

<img width="913" height="321" alt="Screenshot 2026-07-30 at 17 10 07" src="https://github.com/user-attachments/assets/c04b1fe9-7f1e-40d1-895d-7b65799c6eda" />

<img width="1653" height="784" alt="Screenshot 2026-07-30 at 17 17 59" src="https://github.com/user-attachments/assets/3bd44dfd-6ca9-41f6-850b-d032dd7ee4fd" />



---

## Troubleshooting notes

- The most common failure during this lab was a Lambda timeout caused by inability to reach the database. I resolved it by verifying VPC configuration and security group inbound rules (MySQL TCP 3306).
- CloudWatch Logs were essential for diagnosing the timeout. I confirmed that `AWSLambdaBasicRunRole` had been attached to functions so logs were writable.

Screenshot placeholder: 

<img width="1308" height="799" alt="Screenshot 2026-07-30 at 17 27 43" src="https://github.com/user-attachments/assets/0293e07d-3813-42f1-b009-9273b89edf32" />


---

## Conclusion

I had successfully deployed a small serverless pipeline that:

- Used a Lambda layer to share PyMySQL across functions.
- Used Parameter Store for secure database credentials.
- Ran a scheduled report that invoked a second function to extract data and published results via SNS.
- Used CloudWatch Logs and IAM role inspection to troubleshoot and fix connectivity/timeouts.


---

## Further reading

- AWS Lambda Developer Guide
- AWS Systems Manager Parameter Store documentation
- Amazon SNS User Guide
- Amazon EventBridge schedule expressions

---

*File created in the Labs/Compute Services directory as requested.*
