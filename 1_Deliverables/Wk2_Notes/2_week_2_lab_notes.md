Class 7 Week 2 Lab Notes - 9/20/2025


Create a Budget

Go the billing and cost mnagement section or search for budgets.

Go the the budgets subsection.

Click the create budget button. 

Select use a temple option.

Select the monthly cost budget option. 

Add a name in the budget name field.

Enter a budgeted amount.

Enter an email address in the email recipients field.

Click the create budget button. 


Create an EC2 Instance

Go to the EC2 overview page.

Create security group. Click on the security groups subsection. 

Click on the create security group button.

Add name and descriptions to those fields.

Select default VPC.

Select HTTP type for the first rule in inbound rules. 

Select Anywhere-IPv4 source.

Select SSH type for the second inbound rule. Its a secure way to remotely connect to an EC2 instance.

Do not touch the outbound rules.

Optional - Add tags, keys and values.

Click the create security group button.


EC2 Instance

Go the the instances subsection.

Click on the launch instances button.

Add an instance name to the name field.

Use default option (Amazon Linux) in Application and OS Images (Amazon Machine Image) section.

Use default instance type (t3.micro).

Create a key pair. Click on the create new key pair link. 

Name key pair and use the default type and file format.

Click on the create key pair button.

Do not click on the edit button in Network Settings.

Use default network and subnet. Enable auto-assign public IP.

Select existing security group in firewall section.

Select SG in dropdown menu.

Go to the user data field in the advanced details section.

Add a script from a repository to the user data field.

Click on the launch instance button.


See the Web Server

Copy public DNs on the instance summary page. 

Add http and paste the public DNS into an address bar. 


Connect to the EC2 Instance

Click the connect button the instance summary page.

Use the default (EC2 Instance Connect) section and settings.

Click on the connect button.


EC2 Instance Connect Page

Type ping 8.8.8.8 or ping -c 4 (any number) 8.8.8.8 at the command prompt to ping Google.

Ping c- num pings the number put in the command.

Type Ctrl + Z or C to stop ping.


Create a Launch Template

Select image and templates in actions dropdown menu.

Select create template from instance.

Name launch template.

Add template version description.

Use default AMI and instance type.

Use the key pair from the createdEC2 instance.

Use default subnet, availability zone and security group.

Optional - Add resource tags.

Use the included script in user data section.

Click on the created launch template button.

Click on view launch template button to see the template.


Create an EC2 Instance from a Launch Template

Click on the launch instance from template option in actions menu.

Click on the launch instance button.

Go to the instances section to see the new instance.


Modify Launch Template (Create New Version)

Click on the modifty template option in the actions menu.

Add a description. 

Optional - Change subnet and availibility zone.

Replace the script in user data field.

Create template version button.

Click on view launch template button to see the template.


Create EC2 Instance from Modified Launch Template

Select the modified template.

Select the launch instance from template option in the actions menu.

Change template version to 2. The description should be different.

Click on the launch instance button.



