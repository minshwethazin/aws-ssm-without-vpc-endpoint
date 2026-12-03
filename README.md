AWS Session Manager without VPC Endpoints using Terraform

Project Overview

This project demonstrates how to securely access Amazon EC2 instances deployed in private subnets using AWS Systems Manager Session Manager without configuring VPC endpoints or a bastion host.

A public NAT Gateway provides outbound connectivity, allowing the private EC2 instances to communicate with AWS Systems Manager public endpoints.

The infrastructure is provisioned and managed using Terraform.

Objectives

* Provision AWS networking infrastructure using Terraform.
* Deploy EC2 instances in private subnets.
* Configure IAM roles and instance profiles for Systems Manager.
* Establish secure remote access without SSH.
* Enable outbound internet connectivity through a NAT Gateway.
* Verify network connectivity and public IP translation.
* Understand Session Manager connectivity without VPC endpoints.

Architecture

             AWS Systems Manager
               Public Endpoints
                      |
                   Internet
                      |
              Internet Gateway
                      |
        +-------------+-------------+
        |       Public Subnet       |
        |        NAT Gateway        |
        +-------------+-------------+
                      |
          +-----------+-----------+
          |                       |
   Private Subnet 01       Private Subnet 02
          |                       |
        EC2 01                  EC2 02
      SSM Agent               SSM Agent

AWS Services Used

Service	Purpose
Amazon VPC	Network isolation
Public Subnets	NAT Gateway placement
Private Subnets	Private EC2 deployment
Internet Gateway	Internet connectivity
NAT Gateway	Outbound internet access
Elastic IP	Public IPv4 address for NAT Gateway
Amazon EC2	Compute instances
AWS IAM	Instance permissions
AWS Systems Manager	Secure remote access
Security Groups	Network traffic control
Route Tables	Network traffic routing

Technologies

* Terraform
* AWS CLI
* AWS Systems Manager Session Manager
* Ubuntu 24.04 LTS
* Linux
* Git and GitHub

Network Configuration

AWS Region: ap-northeast-1 (Tokyo)

Subnet	CIDR Block
Public Subnet 01	10.0.1.0/24
Public Subnet 02	10.0.2.0/24
Public Subnet 03	10.0.3.0/24
Private Subnet 01	10.0.253.0/24
Private Subnet 02	10.0.254.0/24
Private Subnet 03	10.0.255.0/24

Project Structure

ssm-without-vpcendpoint/
├── providers.tf
├── versions.tf
├── variables.tf
├── fe-vpc.tf
├── fe-private-instances.tf
├── session-manager.tf
├── fe-output.tf
├── evidence/
├── .gitignore
└── README.md

Prerequisites

* AWS account
* Terraform installed
* AWS CLI configured
* Session Manager plugin installed for CLI access
* Appropriate AWS IAM permissions

Deployment

1. Initialize Terraform

terraform init

2. Validate the configuration

terraform fmt
terraform validate

3. Review the execution plan

terraform plan

4. Deploy the infrastructure

terraform apply

Deployment result:

Apply complete!
Resources: 30 added, 0 changed, 0 destroyed.

Connecting to Private EC2 Instances

Retrieve the Session Manager connection commands:

terraform output session_manager_commands

Execute the generated commands from the local terminal:

aws ssm start-session --target INSTANCE_ID --region ap-northeast-1

Alternatively, connect through AWS Management Console using Session Manager.

Testing and Verification

1. Verify Private IP Addresses

ip addr
hostname

2. Verify SSM Agent Status

sudo snap services amazon-ssm-agent

3. Verify Internet Connectivity

curl -I https://www.google.com

4. Verify NAT Gateway Public IP

curl https://checkip.amazonaws.com

Both private EC2 instances returned the same public IPv4 address assigned to the NAT Gateway.

Test Results

Verification	Instance 01	Instance 02
Session Manager connection	PASS	PASS
Private IP	10.0.253.155	10.0.254.174
Hostname	ip-10-0-253-155	ip-10-0-254-174
Internet connectivity	PASS	PASS
NAT Gateway IP match	PASS	PASS

Overall connectivity test result: SUCCESS

The results confirm that both private EC2 instances can establish Session Manager connections and access the internet through the NAT Gateway.

How It Works

The SSM Agent running on each private EC2 instance initiates outbound HTTPS connections to AWS Systems Manager public endpoints.

The private subnet route table directs internet-bound traffic to the NAT Gateway. The NAT Gateway translates the private IPv4 address into its associated public IPv4 address.

This allows remote instance management without requiring inbound SSH connections.

Security Considerations

* EC2 instances are deployed in private subnets.
* Session Manager does not require inbound SSH access.
* IAM instance profiles provide permissions to the SSM Agent.
* No bastion host is required.
* NAT Gateway supports outbound connections without allowing unsolicited inbound internet connections.
* Sensitive information and Terraform state files must not be committed to GitHub.

Architecture Trade-offs

Advantages

* No SSH key management required.
* Secure remote access through IAM-controlled Session Manager.
* Outbound internet access for software installation and system updates.
* No interface VPC endpoints required.

Limitations

* NAT Gateway incurs hourly and data processing charges.
* Connectivity depends on the NAT Gateway and Internet Gateway.
* A single zonal NAT Gateway introduces an availability dependency.
* Interface VPC endpoints may be preferable for environments requiring private AWS service connectivity.

Key Learnings

Through this project, I gained practical experience in:

* AWS VPC networking and subnet design.
* Public and private subnet routing.
* NAT Gateway and Elastic IP configuration.
* IAM roles and EC2 instance profiles.
* AWS Systems Manager Session Manager.
* Outbound connectivity and IP address translation.
* Terraform infrastructure deployment.
* Network troubleshooting and verification.

Evidence

Deployment screenshots and connectivity verification results are stored in the evidence/ directory.

Cleanup

To avoid unnecessary AWS charges, terminate active sessions and destroy the infrastructure after testing.

terraform destroy

Conclusion

This project successfully demonstrates remote access to private EC2 instances using AWS Systems Manager Session Manager without VPC endpoints.

By implementing and testing NAT Gateway-based connectivity, I developed a practical understanding of AWS networking, secure instance management, and Infrastructure as Code using Terraform.