# Securing Remote Worker Environment using AWS

Here's a diagram of an architecture that helps you understand and build a secure desktop environment for remote workers to access key line of business applications and data.

![Securing Remote Worker Environment using AWS](imgs/Securing%20Remote%20Worker%20Environment%20using%20AWS.png)

1. Users connect to their desktop using the Amazon WorkSpaces application by supplying a username, password, and MFA code.
2. Amazon WorkSpaces authentication gateway authenticates against Directory Service.
3. MFA code is authenticated against MFA service's. For example: Okta, Multifactor Authenticator, OneLogin.
4. Users are connected to their virtual desktop through Amazon WorkSpaces.
5. Users access core systems and files hosted on Amazon EC2 and Amazon FSx.
6. Group policy is implemented in Active Directory to prevent unwanted activities.
7. Domain Controller DNS forwards to Amazon Route 53 VPC DNS resolver with applied rules.
8. Outbound internet traffic is filtered first by AWS Network Firewall, then sent through a NAT gateway and internet gateway to the public internet.
9. Firewall rules are set up to block outbound traffic to unwanted sites (such as file sharing platforms) to prevent data leaks.

## A Secure Entry Point

The journey begins with the user device and authentication layer. Users connect using their own devices and gain access through the Amazon WorkSpaces authentication gateway, underscored by virtual Multi-Factor Authentication (MFA) tokens. This not only verifies the users' identities but also enhances security from the very first interaction.

## Building on Private Subnets

Behind the scenes, various essential services operate within private subnets:

- **AWS Directory Service Active Directory** manages user credentials and directory services.
- **Amazon EC2 RADIUS servers** ensure safe remote authentication.
- **Amazon WorkSpaces user desktops** provide the virtual work environment.
- **Amazon FSx for Windows File Server** offers robust file storage and sharing capabilities.
- **Amazon EC2 app servers** host the applications users need.
- **Amazon Route 53 VPC DNS Resolver** ensures efficient and accurate name resolution within the Virtual Private Cloud (VPC).

This tightly integrated environment delivers a seamless transition from authentication to operational productivity while keeping data secure.

## Protecting the Environment with Network Firewalls

Security is further strengthened within dedicated firewall subnets. Here, AWS Network Firewall is deployed with predefined firewall rules to ensure that only legitimate traffic is allowed. This additional layer of security deters unauthorized access and fortifies the overall environment against potential threats.

## Connecting to the World: Public Subnets

To bridge internal resources and the outside world, NAT Gateways and Internet Gateways are placed in public subnets. The NAT Gateway enables resources in private subnets to access the internet securely, while the Internet Gateway manages overall communication between the VPC and external networks.
