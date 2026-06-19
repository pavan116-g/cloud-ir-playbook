I started this course by selecting Defender.
Now in the Defender Track , 

I got a scenario based situation where I got AWS Account granted named "Security"

The credentials details provided for the security account are shown below.
![Security credentials page](../Images/Creds.png)

The Environment is very clear 
We have to go to the Target account , as the role of security.

This diagram shows the relationship between target and security accounts.
![Target and security accounts environment diagram](../Images/Env.png)

We have to have this setup. For this I installed AWS CLI which is quick and easy to switch.

Here is the installer setup window for the AWS CLI.
![AWS CLI installer interface](../Images/aws-cli.png)

I quickly checked my aws version to see whether my aws cli is working properly or not.

We run a command to verify the installed CLI version.
![CLI version verification output](../Images/cli-version.png)

Objective 1
I've setup my flaws2 account, now we are going to download the logs from s3 bucket 

Command : 
s3 sync s3://flaws2-logs .
The sync command successfully downloads all security logs from S3.
![Command output syncing logs from S3](../Images/logs-from-s3.png)

Downloaded to a Folder 
The downloaded files are saved into a local logs folder.
![List of downloaded log files in directory](../Images/logs-folde.png)

Objective 2 : Access the Target account

Now we have to access the Target Account.
Now, we'll add a profile for the target to that file:

We configure the profile details for the target victim account.
![Profile configuration details in credentials file](../Images/second-account-profile.png)

This screen shows the completed credentials configuration for both profiles.
![Second profile credentials saved in the configuration](../Images/second-account-profile-2.png)

Now we have both , Security account and the other profile of victim account
We verify access to the target victim account via command line.
![Command output confirming active victim profile](../Images/victim-account.png)

Objective 3: Use jq
I've downloaded Jquery and doing the rest process in Git Bash.

We use jq in Git Bash to filter our log data.
![Initial log parsing using jq query syntax](../Images/jq-1.png)

This query narrows down the events to target specific logs.
![Refined jq search command filtering event sources](../Images/jq-2.png)

The console displays the parsed fields from the log events.
![Extracted log fields printed in the console](../Images/jq-3.png)


A quick recall : 

GetObject        → download a specific file from S3 bucket
ListObjects      → list all files inside a bucket
ListBuckets      → list all buckets in the account
PutObject        → upload a file to S3
DeleteObject     → delete a file from S3
GetBucketAcl     → check who has access to the bucket
PutBucketPolicy  → change bucket permissions


ListImages              → list all container images in a repo
BatchGetImage           → download the actual container image
GetDownloadUrlForLayer  → get URL to download image layers
DescribeImages          → get metadata about images



Objective 4: Identify credential theft
Let's work our way backward through the hack by first focusing in on the ListBuckets call which can be found by using the jq query:


This jq search identifies the unauthorized ListBuckets API call.
![Jq query results showing the ListBuckets event](../Images/jq-4.png)


Here the Source IP is  104.102.221.250 (AKAMAI) and 
This call came from the role level3, so let's look at that

The policy documents the permissions assigned to the level3 role.
![IAM trust policy document for level3 role](../Images/role-3-policy.png)


According to the policy : 

We got to know that the Role Level 3 is Assumed Role and it is allowed to perform the ecs-tasks.

So what is an Assumed Role : In AWS, AssumeRole is a security feature that allows an entity (like a user, application, or AWS service) to obtain temporary security credentials to perform specific actions on AWS resources.

We run a query to verify the active assumed role.
![CLI output showing details of the assumed role](../Images/assumed-role.png)

This IP clearly did not come from the AWS IP space which it was supposed to be from.

Objective 5: Identify the public resource

Looking at the earlier events in excel 

The spreadsheet logs help chronologically trace the attacker's path.
![Timeline of log events tracked in Excel spreadsheet](../Images/excel-events.png)


L1 is performing a few actions like : ListImages, BatchGetImage, and GetDownloadUrlForLayer

Let us see what image does the listimage contain..

We check the image repository to see the stored images.
![ECR repository query output listing available images](../Images/list-image.png)

Observed Level 2 Repo.

Now we are checking level 2 Policy
 
Let's check the repository permissions config for level 2.
![ECR repository policy document enabling public pull permissions](../Images/level-2-policy.png)

Principal is "*" which means these actions are public to the world to perform, which means this ECR is public. 



These include assuming roles in other accounts, reading IAM and resource policies, querying json logs with jq 


