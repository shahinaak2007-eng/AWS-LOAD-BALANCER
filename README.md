# AWS-LOAD-BALANCER
# EX 5 AWS LOAD BALANCER
# REG NUMBER: 212225220002
# NAME:Abinaya A P
## AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

## ALGORITHM
### Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

### Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

### Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

### Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.

### Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.

### Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

## OUTPUT

<img width="1920" height="1080" alt="Screenshot (229)" src="https://github.com/user-attachments/assets/70eb7762-eb55-4a59-8ea1-005ce77c15bc" />
<img width="1920" height="1080" alt="Screenshot (230)" src="https://github.com/user-attachments/assets/b8ecd224-a1a6-478c-b232-6e9a8fc84e89" />
<img width="1920" height="1080" alt="Screenshot (232)" src="https://github.com/user-attachments/assets/f2f3ef54-50c3-4576-947a-818c47e15d11" />
<img width="1920" height="1080" alt="Screenshot (236)" src="https://github.com/user-attachments/assets/ea080cec-2aa2-4596-bb2e-01d9f4fad9c7" />
<img width="1920" height="1080" alt="Screenshot (237)" src="https://github.com/user-attachments/assets/e7a1fb8f-bb34-4657-8243-ae19eaa055ff" />
<img width="1920" height="1080" alt="Screenshot (238)" src="https://github.com/user-attachments/assets/edcea778-b696-4681-90d3-aa09fcb79afc" />
<img width="1920" height="1080" alt="Screenshot (239)" src="https://github.com/user-attachments/assets/aac50b7d-1f90-444b-8e2b-683b73a12236" />
<img width="1920" height="1080" alt="Screenshot (240)" src="https://github.com/user-attachments/assets/b7e9bb54-7a30-48a7-a2e4-35025f40e455" />
<img width="1920" height="1080" alt="Screenshot (243)" src="https://github.com/user-attachments/assets/da5aaebb-e5f0-4f35-9a6e-c9bb63d02524" />
<img width="1920" height="1080" alt="Screenshot (244)" src="https://github.com/user-attachments/assets/860c60f8-8119-43f9-be28-3aae17f39602" />
<img width="1920" height="1080" alt="Screenshot (245)" src="https://github.com/user-attachments/assets/5ec0d01a-416f-4afd-bf10-4b620806d67e" />
<img width="1920" height="1080" alt="Screenshot (247)" src="https://github.com/user-attachments/assets/d429953c-1305-4d18-9e70-1d665855e771" />




## RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.
