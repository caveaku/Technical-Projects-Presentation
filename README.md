# Technical-Projects-Presentation
Project 1: Networking - Multi-Tier VPC with Public and Private Subnets
This project demonstrates a fundamental AWS networking skill: building a secure, multi-tier Virtual Private Cloud (VPC) from scratch. It shows you understand how to isolate resources and control traffic flow.

Topic: Networking

Objective: To create a custom VPC with public and private subnets across two Availability Zones (AZs), including the necessary routing and security to host a web application and a database.

GitHub Documentation: Include a network-diagram.png, a README.md with the architecture, and the code used (either AWS CLI commands or a CloudFormation template).

Step-by-Step Execution:

Create the VPC: From the AWS VPC Dashboard, launch the VPC wizard and select "VPC with Public and Private Subnets," or build it manually.

Create a VPC with a CIDR block, e.g., 10.0.0.0/16.

Enable DNS hostnames and DNS resolution for the VPC.

Create Subnets: Create two public and two private subnets in different AZs for high availability.

Public Subnet in AZ-a: 10.0.1.0/24

Public Subnet in AZ-b: 10.0.2.0/24

Private Subnet in AZ-a: 10.0.3.0/24

Private Subnet in AZ-b: 10.0.4.0/24 

Create and Attach an Internet Gateway (IGW):

Create an Internet Gateway and attach it to your new VPC to allow communication from the internet. 

Configure Route Tables:

Public Route Table: Create a route table for public subnets. Add a route for 0.0.0.0/0 pointing to the IGW. Explicitly associate both public subnets with this route table.

Private Route Table: Create a route table for private subnets. By default, it only has local routes. Do not add an IGW route. Associate both private subnets with this route table. 

Create NAT Gateways for Internet Access from Private Subnets:

For a highly available setup, create a NAT Gateway in each public subnet (one in AZ-a, one in AZ-b). This requires an Elastic IP.

Update the private route tables (one for each AZ) to route 0.0.0.0/0 to the NAT Gateway in their respective AZ. This allows instances in private subnets to download updates without being directly reachable from the internet.

Launch Resources and Test:

Launch a public-facing instance (like a simple web server) in the public subnet.

Launch a private instance (like a database) in the private subnet.

Verify that the public instance can be reached via the internet and can connect to the private instance. Verify the private instance cannot be reached directly from the internet. 

Project 2: Application Security - WAF with AWS Managed Rules
This project showcases your ability to protect web applications from common exploits like SQL injection and DDoS attacks using AWS Web Application Firewall (WAF).

Topic: Application Security

Objective: To deploy a Web Application Firewall (WAF) and associate it with an Application Load Balancer (ALB) to filter and monitor malicious traffic.

GitHub Documentation: Provide a README.md explaining the threat landscape (OWASP Top 10), the rules you configured, and screenshots of the WAF console showing blocked requests.

Step-by-Step Execution:

Deploy a Test Application (Optional but recommended): Use a CloudFormation template to launch a simple application behind an Application Load Balancer (ALB) to serve as a target. 

Create a Web ACL:

Navigate to the AWS WAF & Shield console and choose "Create web ACL."

Give it a name (e.g., MyApp-WebACL) and associate it with the AWS resource you want to protect (e.g., your ALB or CloudFront distribution). 

Add AWS Managed Rules:

In the "Add rules" section, choose "Add managed rule groups."

Add the Core rule set (CRS) managed rule group. This provides protection against exploitation of a wide range of vulnerabilities, including those in the OWASP Top 10. 

Add the SQL database managed rule group to protect against SQL injection attacks. 

Add the Known bad inputs managed rule group to block request patterns known to be associated with exploitation. 

Add a Rate-Based Rule:

Create a custom rule to protect against DDoS attacks and brute-force attempts.

Add a rate-based rule that blocks an IP address if it sends more than a certain number of requests (e.g., 2000) in a five-minute period. 

Configure Rule Priority and Default Action:

Set the default action for the web ACL to "Block" to deny any traffic that doesn't explicitly match an "Allow" rule.

Review the rule priority. Ensure more specific rules run before general ones. 

Enable Logging:

Enable logging for the web ACL and send the logs to an Amazon Kinesis Data Firehose stream which then delivers them to an S3 bucket or CloudWatch Logs. This allows you to analyze traffic and fine-tune your rules. 

Test the WAF:

Attempt to simulate an SQL injection attack by adding ' OR '1'='1 to a URL query string. The WAF should block the request and return a 403 Forbidden error.

Project 3: Database Migration - Lift-and-Shift to Amazon RDS
This project demonstrates a common real-world task: migrating a database from an on-premises or EC2 environment to a managed service like Amazon RDS. It highlights your understanding of database services and migration strategies.

Topic: Database Migration

Objective: To migrate a MySQL database running on an EC2 instance to Amazon RDS for MySQL with minimal downtime using AWS Database Migration Service (DMS).

GitHub Documentation: Document the pre-migration checklist, the configuration of DMS, and steps for post-migration validation. Include the schema of the source database.

Step-by-Step Execution:

Set Up the Environment:

Launch an EC2 instance (your simulated "source" server) and install a MySQL database on it. Load it with a sample database, such as the classicmodels sample database.

Create a target Amazon RDS for MySQL instance in the same VPC but in a private subnet. 

Prepare for Migration:

Note down the source database's private IP address, port, username, and password.

Ensure the source database's security group allows inbound MySQL traffic (port 3306) from the DMS replication instance.

Create a DMS Replication Instance:

In the AWS DMS console, create a replication instance. This is the server that performs the data migration. Choose a t3.medium or similar instance type and place it in your VPC. 

Create Source and Target Endpoints:

Source Endpoint: Create an endpoint for the source MySQL database on EC2. Provide the server name (private IP), port, and credentials. Test the connection using the replication instance. 

Target Endpoint: Create an endpoint for the target Amazon RDS instance. Select "Provide access information manually," choose mysql as the engine, and provide the RDS endpoint, port, and credentials. Test the connection. 

Create a Database Migration Task:

Create a new migration task. Give it a name and select your replication instance, source endpoint, and target endpoint.

Choose the migration type. For a simple lift-and-shift with no ongoing replication, select "Migrate existing data." For minimal downtime, you would choose "Migrate existing data and replicate ongoing changes." 

In the "Table mappings" section, specify which schemas and tables to migrate (e.g., include the classicmodels schema).

Run and Monitor the Task:

Start the migration task. Monitor its progress in the DMS console. Check the CloudWatch logs for any errors or warnings.

Validate the Migration:

Once the task is complete, connect to the target Amazon RDS instance using a MySQL client.

Run queries to verify that all tables and data were migrated successfully, e.g., SELECT COUNT(*) FROM classicmodels.customers;.

Project 4: Automation - Scheduled Auto Scaling for Cost Savings
This project is a powerful example of combining automation with cost optimization. It shows you can architect for both performance and financial efficiency by automating the scaling of resources based on a schedule.

Topic: Automation & Cost Optimization

Objective: To configure an Auto Scaling Group (ASG) with a scheduled scaling policy that reduces capacity during off-hours and increases it during business hours to save costs.

GitHub Documentation: Include your launch template configuration, the Auto Scaling group settings, and a graph or calculation showing the cost savings achieved.

Step-by-Step Execution:

Create a Launch Template:

Navigate to the EC2 console and create a Launch Template. This defines what your EC2 instances will look like (AMI, instance type, security group, key pair). For this project, use a t2.micro instance with a simple Amazon Linux 2 AMI. 

Create an Auto Scaling Group (ASG):

Create an ASG using your new Launch Template.

Choose your VPC and select both public and private subnets for high availability (or just public subnets for simplicity).

Configure the group size: set desired, minimum, and maximum capacity. Start with min=1, desired=1, max=4. 

Create a Scheduled Scaling Action (Scale Up):

In the ASG details, go to the "Automatic scaling" tab and choose "Create scheduled action."

Name: ScaleUp-BusinessHours

Recurrence: Set to "Cron" or "Rate" and define a schedule. For example, to scale up every weekday at 8 AM, use a cron expression like 0 8 * * 1-5.

Desired capacity: Set this to 2 or 3 to handle the business load.

Timezone: Choose your local timezone. 

Create a Scheduled Scaling Action (Scale Down):

Create a second scheduled action to scale down after hours.

Name: ScaleDown-Nightly

Recurrence: Set this to every weekday at 8 PM, e.g., 0 20 * * 1-5.

Desired capacity: Set this back to 1. 

Review and Validate:

Wait for the scheduled time, or manually adjust the time for testing.

Go to the "Activity" tab of your ASG. You should see history entries for the scheduled scaling actions.

Go to the CloudWatch console and view the GroupInServiceInstances metric for your ASG. You will see a graph that visually confirms the scaling events, proving the instances are running only when needed. 

Calculate Cost Savings:

Calculate how many instance-hours you saved per week compared to running a constant number of instances 24/7. For example, reducing from 3 to 1 instances for 12 hours a day saves 24 instance-hours per day.

Project 5: Cost Optimization - Infrastructure as Code with Lifecycle Management
This project demonstrates an advanced, programmatic approach to cost optimization. By using Infrastructure as Code (IaC) and automation, you can prevent "resource sprawl" and ensure non-production environments are only active when needed.

Topic: Cost Optimization & Automation

Objective: To deploy a temporary development environment using AWS CloudFormation and use an Amazon EventBridge scheduler with a Lambda function to automatically delete the stack during off-hours.

GitHub Documentation: Provide the full CloudFormation template, the Lambda function code (Python or Node.js), and the EventBridge rule configuration.

Step-by-Step Execution:

Write a CloudFormation Template:

Create a YAML or JSON template that defines a small development environment. Include:

An EC2 instance (e.g., t2.micro) with a Security Group.

An S3 bucket.

An IAM role for the instance. 

The template should use parameters (like InstanceType, Environment) to make it reusable.

Deploy the Stack:

Deploy the stack using the AWS CLI or Console, naming it DevEnv-<yourname>. This simulates a developer spinning up resources for the day. 

Create a Lambda Function for Cleanup:

Write a Lambda function (e.g., in Python) using the boto3 library.

The function's logic should:

Use cloudformation.describe_stacks() to find stacks with a specific tag or naming convention (e.g., Env: Dev, AutoDelete: True).

For each identified stack, call cloudformation.delete_stack(StackName='my-stack-name'). 

Ensure the Lambda function's execution role has permissions to cloudformation:DescribeStacks and cloudformation:DeleteStack.

Create an EventBridge Rule:

Go to the Amazon EventBridge console and create a new rule.

Schedule: Define a schedule, for example, every day at 7 PM (cron(0 19 * * ? *)). 

Target: Set the target of this rule to be your Lambda function. 

Test the End-to-End Automation:

Manually trigger the EventBridge rule or wait for the scheduled time.

Check the Lambda function's CloudWatch Logs for successful execution logs.

Verify in the CloudFormation console that the DevEnv-<yourname> stack is in the DELETE_IN_PROGRESS state and eventually disappears. 

Enhance with Stack Policies (Optional):

As an extension, add a stack policy to your CloudFormation template to protect specific resources (like a database) from accidental deletion by the automated script, demonstrating a more nuanced understanding of cost and risk management. 

