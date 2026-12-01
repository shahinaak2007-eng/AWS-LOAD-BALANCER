# AWS-LOAD-BALANCER
# EX 5 AWS LOAD BALANCER
# REG NUMBER: 212225040396
# NAME:shahina.A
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

<img width="1033" height="513" alt="image" src="https://github.com/user-attachments/assets/2a4a331d-d66d-4cca-8889-30994638ce84" />

<img width="1017" height="450" alt="image" src="https://github.com/user-attachments/assets/6eccce4c-12b7-42b6-815e-55cd667fe21d" />
<img width="1041" height="518" alt="image" src="https://github.com/user-attachments/assets/85892f7d-8c22-4447-ab52-8f5f23fd9a32" />

<img width="1032" height="526" alt="image" src="https://github.com/user-attachments/assets/8e4306fc-dfab-4be7-a23f-afcb0b951a45" />
<img width="1037" height="512" alt="image" src="https://github.com/user-attachments/assets/bdc18309-ffa2-4853-8f52-6b6558b677b8" />

<img width="1036" height="492" alt="image" src="https://github.com/user-attachments/assets/84ea53bf-f8b6-4f4b-9dd5-af2a7d5f0bea" />

<img width="1038" height="508" alt="image" src="https://github.com/user-attachments/assets/1608c40b-0097-4db7-a237-19424e25a1f5" />

<img width="1037" height="526" alt="image" src="https://github.com/user-attachments/assets/650cd2dc-47e8-45c9-a541-efa91dfa2576" />
<img width="1032" height="442" alt="image" src="https://github.com/user-attachments/assets/a662d378-2b3a-4eec-9bd4-eb35b5da6c03" />


## RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.
