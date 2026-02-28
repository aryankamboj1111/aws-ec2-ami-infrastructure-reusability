# aws-ec2-ami-infrastructure-reusability
Demonstrates EC2 server replication using AMI and successfully redeploying a static website on the cloned instance.

This project demonstrates how to replicate an EC2 server using Amazon Machine Image (AMI) in AWS.
I launched an EC2 instance, hosted a static website on it, created an AMI from the running instance, and then launched a new EC2 instance using the same AMI. The new instance successfully replicated the complete server configuration and hosted the same website without any manual setup.
This project helped me understand infrastructure reusability and cloud automation in real-world environments.

🛠️ Services Used
Amazon EC2
Amazon Machine Image (AMI)
Security Groups
Amazon Linux
Nginx Web Server
SSH

⚙️ Step-by-Step Implementation
1️⃣ Launch EC2 Instance
Opened AWS Management Console
Navigated to EC2 service
Selected Amazon Linux AMI
Chose instance type
Created/selected key pair
Configured Security Group (allowed SSH)
Launched the instance
2️⃣ Deploy Static Website
Hosted a static website on the EC2 instance
Verified the website using the Public IP of the instance
3️⃣ Create an AMI (Create Image)
Selected the running EC2 instance
Clicked Actions → Image and Templates → Create Image
Waited for AMI creation to complete
4️⃣ Launch New EC2 Instance from AMI
Selected the created AMI
Clicked Launch Instance
Configured instance details
Allowed HTTP (Port 80) in Security Group
Launched the new instance
5️⃣ Verify Website on New Instance
Copied the Public IP of the new EC2 instance
Opened it in the browser
Confirmed that the same static website was running successfully

✅ Final Result
Successfully replicated the entire server using AMI
Demonstrated infrastructure cloning and reusability in AWS
The same website was live on the new instance

📚 Key Learnings
AMI captures complete server state (OS, software, configuration, data)
Infrastructure reusability improves scalability and faster deployment
Difference between Create Image (AMI) and Launch Template
Practical understanding of EC2 lifecycle and security group configuration

📝 Note
The static website was used for demonstration purposes.
The primary focus of this project is EC2 instance replication using AMI.

👨‍💻 Author
Aryan Kamboj
Cloud & DevOps Enthusiast
