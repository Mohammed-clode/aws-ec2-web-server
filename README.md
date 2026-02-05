# AWS EC2 Web Server Project 🚀

## Project Overview 
Deploying a Linux-based web server on AWS EC2 allows for full control over the operating system and server configuration. In this project, I provisioned an EC2 instance and configured it to serve a website.

## Architecture 
* Compute: AWS EC2 (t2.micro / Amazon Linux 2023).
* Web Server: Apache HTTP Server.
* Security: Configured Security Groups to allow inbound traffic on port 80 (HTTP) and 22 (SSH).

## Steps to Reproduce 
1.  Launch Instance: Launched an EC2 instance using the AWS Management Console.
2.  Network Config: Enabled HTTP traffic from the internet in the Security Group settings.
3.  Server Setup: Connected via SSH (EC2 Instance Connect) and ran the following commands to install the web server:
   
    sudo yum install httpd -y
    sudo systemctl start httpd
    
4.  Verification: Accessed the server via its Public IPv4 address.
