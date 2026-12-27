# AWS VPC (Virtual Private Cloud)

> **Amazon VPC (Virtual Private Cloud)** is a logically isolated virtual network on AWS where you launch resources—like EC2 instances and RDS databases—inside IP ranges, subnets, and routing rules you control. Accounts created after December 4, 2013 get a default VPC in each AWS Region, and you can build custom VPCs in the console, CLI, SDKs, or API.

## Is AWS VPC regional or global?

AWS VPC is **regional**. Every VPC lives inside a single AWS Region and can't directly span multiple Regions on its own.

A few practical details on how that scope works:

- **Availability Zones (AZs):** Inside its Region, a VPC can span multiple AZs (and you get a default VPC per Region).
- **Subnets:** Individual subnets are tied to a single AZ (or edge extensions like Local Zones, Wavelength, or Outposts).
- **Multi-Region connectivity:** To connect VPCs across Regions, you link separate regional VPCs using cross-region VPC peering, Transit Gateway, or VPN.

## What is Amazon VPC?

With Amazon Virtual Private Cloud (Amazon VPC), you can launch AWS resources in a logically isolated virtual network that you've defined. This virtual network closely resembles a traditional network that you'd operate in your own data center, with the benefits of using the scalable infrastructure of AWS.

<img src="https://docs.aws.amazon.com/images/vpc/latest/userguide/images/how-it-works.png" />

An example VPC has one subnet in each of the Availability Zones in the Region, EC2 instances in each subnet, and an internet gateway to allow communication between the resources in your VPC and the internet.

For more information, see Amazon Virtual Private Cloud (Amazon VPC).

## Features

The following features help you configure a VPC to provide the connectivity that your applications need.

| Feature | Description |
| --- | --- |
| **Virtual private clouds (VPC)** | A virtual network that closely resembles a traditional network that you'd operate in your own data center. After you create a VPC, you can add subnets. |
| **Subnets** | A range of IP addresses in your VPC. A subnet must reside in a single Availability Zone. After you add subnets, you can deploy AWS resources in your VPC. |
| **IP addressing** | You can assign IP addresses, both IPv4 and IPv6, to your VPCs and subnets. You can also bring your public IPv4 addresses and IPv6 GUA addresses to AWS and allocate them to resources in your VPC, such as EC2 instances, NAT gateways, and Network Load Balancers. |
| **Routing** | Use route tables to determine where network traffic from your subnet or gateway is directed. |
| **Gateways and endpoints** | A gateway connects your VPC to another network. For example, use an internet gateway to connect your VPC to the internet. Use a VPC endpoint to connect to AWS services privately, without the use of an internet gateway or NAT device. |
| **Peering connections** | Use a VPC peering connection to route traffic between the resources in two VPCs. |
| **Traffic Mirroring** | Copy network traffic from network interfaces and send it to security and monitoring appliances for deep packet inspection. |
| **Transit gateways** | Use a transit gateway, which acts as a central hub, to route traffic between your VPCs, VPN connections, and Direct Connect connections. |
| **VPC Flow Logs** | A flow log captures information about the IP traffic going to and from network interfaces in your VPC. |
| **VPN connections** | Connect your VPCs to your on-premises networks using AWS Virtual Private Network (Site-to-Site VPN). |

## How AWS provides resilience

In a VPC there are a few concepts to understand. First there are Availability Zones (AZs), and these are per Region. Not all Regions have the same number of AZs. Most Regions have three AZs, while others have four (Seoul, Tokyo, Oregon) or six (Northern Virginia).

An AZ is an independent failure domain consisting of one or more data centers. Each AZ is isolated from the fault domains of another AZ, such as geolocation, power, cooling, fire, flood and other natural disasters. While it may be possible to have multiple AZs affected by a single event, it is unlikely that all will be affected simultaneously to take down an entire Region. While this has occurred in the past, a regional outage is highly uncommon.

### Placement of resources

When we place an EC2 instance, container, EBS volume, a private Lambda, a single RDS instance or other types of infrastructure in a given subnet, we are deploying into a **single AZ**.

Some services let you declare which subnets the resources will be deployed to for multi-AZ deployment, such as:

- RDS Multi-AZ
- Load balancers (Classic, Gateway, Application or Network)
- VPC Endpoints
- DocumentDB
- Amazon MQ
- API Gateway

During placement, we are making conscious decisions on where to place these resources across AZs. Placement is important, as is the traffic flow between AZs, because cross-AZ traffic is charged.

If using S3 One Zone - Infrequent Access, you are placing objects in a single AZ. Objects are not distributed across AZs like S3 Standard or S3 Glacier tiers.

### Did you know?

The placement of AZs is unique per VPC, even in the same account. What this means is that `ap-southeast-2a` (Sydney Region) in one VPC may not be the same as `ap-southeast-2a` in another VPC! Absolute references are provided so you can align resources into the same AZ across different mappings, known as **Availability Zone IDs**. These map across different VPCs.

If you have traffic crossing from one VPC to another, to avoid cross-AZ charges you can reference the AZ ID across each VPC. The AZ IDs are the same for every account, even though the Availability Zone names can map differently for each account.

<img src="./imgs/vpc_availability_zone.webp" />

---

# Amazon VPC Networking Components

Amazon Virtual Private Cloud (VPC) allows you to provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define. It gives you complete control over your virtual networking environment, including IP address ranges, subnets, and route tables.

![Amazon VPC core and connectivity components](./imgs/vpc_core_components_.webp)

## Core Components: Inside the VPC

These are the building blocks you use to construct your private network.

### 1. Subnets (Public vs. Private)

A subnet is a range of IP addresses in your VPC. You launch resources (like EC2 instances) inside a subnet.

- **Public Subnet:** Has a direct route to an Internet Gateway. Resources here have public IP addresses and can talk to the internet directly. Used for: Load Balancers, Bastion Hosts, NAT Gateways.
- **Private Subnet:** Not directly connected to the internet. Resources only use private IP addresses and are mainly used for Application Servers and Databases.

### 2. Route Tables

A Route Table contains rules that control how network traffic moves inside a VPC.

- Every subnet must be associated with a route table.
- **Local Route:** Every route table automatically gets a "local" route (e.g., `10.0.0.0/16 -> Local`), which allows all resources inside the VPC to talk to each other.

### 3. Internet Gateway (IGW)

A horizontally scaled, redundant, and highly available VPC component that allows communication between your VPC and the internet.

- It allows resources with public IP addresses to communicate with the internet by performing Network Address Translation (NAT).
- One IGW can be attached to a VPC at a time.

![Public subnet route table sending 0.0.0.0/0 to the Internet Gateway](./imgs/Internet%20Gateway%20%28IGW%29.jpg)

### 4. NAT Gateway (Network Address Translation)

A NAT Gateway allows resources in a private subnet to access the internet for tasks such as software updates, while preventing direct internet access to those resources.

- **Placement:** You must create the NAT Gateway in a Public Subnet.
- **Routing:** You update the Private Subnet's route table to send internet traffic (`0.0.0.0/0`) to the NAT Gateway.

### 5. Security Groups & Network ACLs (Firewalls)

- **Security Groups:** Act as a virtual firewall for your instance to control inbound and outbound traffic. They are **stateful** (if you allow a request in, the response is automatically allowed out).
- **Network ACLs (NACLs):** Provide security at the subnet level by controlling inbound and outbound traffic. They are **stateless**, so traffic must be explicitly allowed in both directions.

![Traffic flow through the Internet Gateway, public subnet, NAT Gateway and private subnet](./imgs/Security%20Groups%20%26%20Network%20ACLs%20%28Firewalls%29.webp)

### Traffic Flow Steps

1. User sends request to the internet.
2. Traffic enters the VPC through the Internet Gateway (IGW).
3. Public subnet resources access the internet directly via the IGW.
4. The IGW sends traffic to the internet and gets the response.
5. Private subnet resources access the internet via the NAT Gateway and get the response.

## Connectivity Components

These components connect your VPC to other networks (other VPCs, on-premises data centers, or AWS services).

### 1. VPC Peering

A networking connection between two VPCs that enables you to route traffic between them using private IPv4 or IPv6 addresses.

- **Use Case:** Connecting your "Dev" VPC to your "Shared Services" VPC.
- **Limitation:** It is **non-transitive**. If VPC A peers with B, and B peers with C, A cannot talk to C.

### 2. AWS Transit Gateway

A cloud router that connects VPCs and on-premises networks through a central hub.

- **Use Case:** Connecting hundreds of VPCs together or connecting multiple VPCs to a single on-premises VPN.
- **Advantage:** Simplifies management compared to complex meshes of VPC peering.

### 3. VPC Endpoints (PrivateLink)

Enables you to privately connect your VPC to supported AWS services (like S3, DynamoDB, Kinesis, etc.) without requiring an Internet Gateway or NAT device.

- **Interface Endpoints:** Elastic Network Interfaces (ENIs) with a private IP that serve as an entry point for traffic destined to a supported service.
- **Gateway Endpoints:** A gateway that is a target for a specific route in your route table (supported for S3 and DynamoDB).

### 4. AWS Site-to-Site VPN

Enables you to create a secure connection between your data center or branch office and your AWS cloud resources.

- **Virtual Private Gateway (VGW):** The VPN concentrator on the Amazon side of the connection.
- **Customer Gateway:** A physical device or software application on your side of the connection.

### 5. AWS Direct Connect

A dedicated network connection from your premises to AWS. It bypasses the public internet entirely.

- **Use Case:** High-throughput workloads (10 Gbps+), consistent network performance, or regulatory requirements for private connectivity.

## Benefits of Using AWS VPC

- **Efficient coordination:** VPC can scale to a vast extent and users have total control over a network size including automation resources.
- **Protection:** The VPC environment is more secure, and its resources contain cloud infrastructure which uses firewalls to protect the system from internet attacks.
- **Enhanced performance:** VPCs enable a hybrid cloud environment in which a VPC is used by an organization as an extension of their database instead of having to deal with the complexity of building an on-premises private cloud.
- **Low cost:** VPCs are within a public cloud, so the cost is quite economical.
- **Easy to use:** AWS VPC can be easily created using the AWS Management Console in two ways: manually, or through the Start VPC Wizard.
- **Variety of connectivity options:** AWS VPC can be connected to a variety of resources, such as the internet, other VPCs, VPN connections, etc.

## VPC Peering

- VPC Peering allows two VPCs to connect and communicate with each other using private IP addresses.
- Instances in connected VPCs can work like they are in the same private network.
- VPC Peering can be created between VPCs in the same AWS account or different AWS accounts.
- It also supports connections between VPCs in different AWS Regions.

## Pricing for Amazon VPC

There is no additional charge for using a VPC itself, but there are charges for using some VPC components like NAT Gateways, IP Address Manager, Traffic Mirroring and many more. If a user creates a NAT Gateway in their VPC, they are charged for every "NAT Gateway-hour" used.

## VPC for web and database servers

The following diagram provides an overview of the resources included in this example. The VPC has public subnets and private subnets in two Availability Zones.

<img src="https://docs.aws.amazon.com/images/vpc/latest/userguide/images/vpc-example-web-database.png" />

- The web servers run in the public subnets and receive traffic from clients through a load balancer. The security group for the web servers allows traffic from the load balancer.
- The database servers run in the private subnets and receive traffic from the web servers. The security group for the database servers allows traffic from the web servers.
- The database servers can connect to Amazon S3 by using a gateway VPC endpoint.

```mermaid
flowchart TD
    C[Clients] --> LB[Load Balancer]
    subgraph VPC
        subgraph AZ1[Availability Zone 1]
            subgraph PUB1[Public subnet]
                W1[Web server]
            end
            subgraph PRIV1[Private subnet]
                D1[(Database server)]
            end
        end
        subgraph AZ2[Availability Zone 2]
            subgraph PUB2[Public subnet]
                W2[Web server]
            end
            subgraph PRIV2[Private subnet]
                D2[(Database server)]
            end
        end
        LB -->|Web server SG allows traffic from the load balancer| W1
        LB --> W2
        W1 -->|Database SG allows traffic from the web servers| D1
        W2 --> D2
        D1 --> EP[Gateway VPC endpoint]
        D2 --> EP
    end
    EP --> S3[(Amazon S3)]
```


## VPC with servers in private subnets and NAT

This example demonstrates how to create a VPC that you can use for servers in a production environment.

<img src="https://docs.aws.amazon.com/images/vpc/latest/userguide/images/vpc-example-private-subnets.png" />

- To improve resiliency, you deploy the servers in two Availability Zones, by using an Auto Scaling group and an Application Load Balancer.
- For additional security, you deploy the servers in private subnets. The servers receive requests through the load balancer.
- The servers can connect to the internet by using a NAT gateway. To improve resiliency, you deploy the NAT gateway in both Availability Zones.

The following diagram provides an overview of the resources included in this example. The VPC has public subnets and private subnets in two Availability Zones.

- Each public subnet contains a NAT gateway and a load balancer node.
- The servers run in the private subnets, are launched and terminated by using an Auto Scaling group, and receive traffic from the load balancer.
- The servers can connect to the internet by using the NAT gateway.
- The servers can connect to Amazon S3 by using a gateway VPC endpoint.

```mermaid
flowchart TD
    C[Clients] --> LB[Application Load Balancer]
    subgraph VPC
        subgraph AZ1[Availability Zone 1]
            subgraph PUB1[Public subnet]
                LBN1[Load balancer node]
                NAT1[NAT gateway]
            end
            subgraph PRIV1[Private subnet]
                S1[Server<br/>Auto Scaling group]
            end
        end
        subgraph AZ2[Availability Zone 2]
            subgraph PUB2[Public subnet]
                LBN2[Load balancer node]
                NAT2[NAT gateway]
            end
            subgraph PRIV2[Private subnet]
                S2[Server<br/>Auto Scaling group]
            end
        end
        LB --- LBN1
        LB --- LBN2
        LBN1 --> S1
        LBN2 --> S2
        S1 --> NAT1
        S2 --> NAT2
        S1 --> EP[Gateway VPC endpoint]
        S2 --> EP
    end
    NAT1 --> I[Internet]
    NAT2 --> I
    EP --> S3[(Amazon S3)]
```


## VPN connections between VPCs using software VPN appliances

Amazon VPC provides network routing flexibility. This includes the ability to create secure VPN tunnels between two or more software VPN appliances to connect multiple VPCs into a larger virtual private network, so that instances in each VPC can seamlessly connect to each other using private IP addresses.

<img src="./imgs/vpn-vpc-to-vpc-routing.png" />

- This option is recommended when you want to manage both ends of the VPN connection using your preferred VPN software provider.
- This option uses an internet gateway attached to each VPC to facilitate communication between the software VPN appliances.


## VPC peering with a third-party account

You can use VPC peering to connect to a third-party account and enable direct interaction between applications and resources in your AWS account with applications and services in the third-party account.

<img src="./imgs/VPC peering.png" />

VPC peering is a networking connection between two VPCs that allows you to route traffic between them by using private IPv4 addresses or IPv6 addresses. The VPCs do not need to be in the same AWS account or AWS Region. There is no gateway or other device; the VPCs communicate directly.

This architecture supports bidirectional traffic between the VPCs and supports all types of IP traffic. Traffic remains on the global AWS infrastructure and never travels over the public internet. This reduces the risk from external threats, such as common exploits and DDoS attacks. All inter-Region traffic is encrypted. This architecture is designed to prevent single points of failure and bandwidth bottlenecks.

The following architecture diagram shows how you can use VPC peering connections to connect VPCs in your account with a VPC in the third-party account.

```mermaid
flowchart LR
    subgraph YOURS[Your AWS account]
        V1[VPC A]
        V2[VPC B]
    end
    subgraph THIRD[Third-party AWS account]
        V3[Third-party VPC]
    end
    V1 <-->|VPC peering connection| V3
    V2 <-->|VPC peering connection| V3
```

### Limitations

VPC peering is subject to limitations, such as these:

- Connections do not support transitive peering relationships.
- Connections do not support overlapping CIDR blocks.
- There is a quota on the number of connections each VPC can have.

For more information, see VPC peering limitations.

Because the number of peering connections grows with the number of VPCs, this architecture is not recommended if scalability is one of your requirements.

### Cost considerations

- There is no charge to create a VPC peering connection.
- There is a charge for data transfer across peering connections.


## Connect your VPC to other networks

You can connect your virtual private cloud (VPC) to other networks, such as other VPCs, the internet, or your on-premises network.

<img src="./imgs/VPC connect to other networks.png" />

The diagram demonstrates some of these connectivity options:

- VPC A is connected to the internet through an internet gateway, and the EC2 instance in the private subnet can connect to the internet using a NAT gateway in the public subnet.
- VPC B is also connected to the internet, but through a direct internet gateway, allowing the EC2 instance in the public subnet to access the internet.
- VPC A and VPC B are connected to each other through a VPC peering connection and a transit gateway.
- The transit gateway has a VPN attachment to a data center, and VPC B has a Direct Connect connection to the same data center.

```mermaid
flowchart LR
    I[Internet]
    DC[Data center]
    subgraph A[VPC A]
        IGWA[Internet gateway]
        subgraph PUBA[Public subnet]
            NAT[NAT gateway]
        end
        subgraph PRIVA[Private subnet]
            EC2A[EC2 instance]
        end
        EC2A --> NAT --> IGWA
    end
    subgraph B[VPC B]
        IGWB[Internet gateway]
        subgraph PUBB[Public subnet]
            EC2B[EC2 instance]
        end
        EC2B --> IGWB
    end
    TGW[Transit gateway]
    IGWA --> I
    IGWB --> I
    A <-->|VPC peering| B
    A <--> TGW
    B <--> TGW
    TGW <-->|VPN attachment| DC
    B <-->|Direct Connect| DC
```

This interconnectivity enables organizations to integrate their cloud resources with on-premises infrastructure, creating a hybrid cloud environment.

Connecting VPCs to other networks is an important aspect of building cloud infrastructure within AWS. It offers organizations flexibility and control over their networking configurations, allowing them to design VPC architectures that align with their business requirements and security needs. These connectivity options help efficient data flow between various components of a distributed IT landscape, whether they are within the cloud or on-premises.

AWS provides a range of tools and features to enable these VPC connections, including internet gateways, NAT gateways, VPC peering, transit gateways, and Direct Connect. By using these capabilities, organizations can create secure and integrated cloud environments that seamlessly integrate with their existing IT infrastructure.


## AWS Transit Gateway

AWS Transit Gateway is a managed routing service that connects VPCs and on-premises networks. Transit Gateway can help you simplify your network topology and avoid complex peering relationships between large numbers of VPCs.

Transit Gateway acts as a cloud router. Each new connection is only made once between a VPC and the transit gateway. By using the transit gateway as a hub that supports transitive routing, you do not need to add peer relationships between every single VPC in a mesh topology. For more information about Transit Gateway and its quotas, see Quotas for your transit gateways.

<img src="./imgs/Transit Gateway.png" />

### Benefits of using Transit Gateway to integrate a third-party service

- Supports bidirectional traffic between your VPCs and the third-party network.
- Supports all types of IP traffic (both TCP and UDP).
- Deploys a centralized traffic inspection point between your VPCs and the third-party network.
- Easily scales as the number of VPCs involved in the integration changes.

### Disadvantages of using a Transit Gateway solution

- This option is typically more expensive than the direct peering options.
- Overlapping CIDR blocks are not supported.
- Many third-party providers do not support this solution because they want to maintain complete control and minimize sharing components with their customers.

The following architecture diagram shows a simplified representation of using Transit Gateway to connect your VPCs to those of a third-party provider. Each VPC connects to the transit gateway, and the gateway supports transitive routing between all of the attached VPCs.

```mermaid
flowchart LR
    subgraph YOURS[Your AWS account]
        V1[VPC A]
        V2[VPC B]
        V3[VPC C]
    end
    TGW{{Transit gateway}}
    subgraph THIRD[Third-party provider]
        TP[Third-party VPC]
    end
    V1 <--> TGW
    V2 <--> TGW
    V3 <--> TGW
    TGW <--> TP
```


## Custom failover health checks for private VPC resources

You may want to monitor your resources with private IP addresses or private domain names in VPCs. You could associate that health check with a record in a Route 53 hosted zone (public or private) to achieve a failover scenario when the primary record is unhealthy.

You can use an AWS CloudFormation template to perform TCP, HTTP, and HTTPS health checks for private resources in a VPC. The term *private resource* refers to any resource in a VPC not accessible over the internet.

<img src="./imgs/vpc_Failover Health Checks.webp" />


## Summary Table: When to Use What?

| Component | Purpose | Traffic Flow |
| --- | --- | --- |
| Internet Gateway | Public internet access. | VPC <-> Internet |
| NAT Gateway | Outbound internet access for private servers. | Private Subnet -> NAT -> Internet |
| VPC Peering | Connect two VPCs directly. | VPC A <-> VPC B |
| Transit Gateway | Connect many VPCs/VPNs centrally. | VPCs <-> Hub <-> VPNs |
| VPN | Secure encrypted tunnel over internet. | VPC <-> On-Premises |
| Direct Connect | Dedicated physical fiber connection. | VPC <-> On-Premises (No Internet) |
