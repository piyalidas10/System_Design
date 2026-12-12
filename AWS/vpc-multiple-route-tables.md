# Multiple Route Tables in a Single VPC

You can have **multiple Route Tables inside a single VPC**. In fact, this is the recommended approach when you have different subnets that need different network routing rules.

A VPC does **not** have a one-route-table-per-VPC restriction.

## 1. One VPC → Multiple Route Tables → Multiple Subnets

For example, let's create one VPC with four subnets and two route tables.

**AWS VPC: `10.12.0.0/16`**

**Public Route Table (RT-01)**

```
10.12.0.0/16 → local
0.0.0.0/0    → IGW
```

Associated subnets:

- Public Subnet A
- Public Subnet B

**Private Route Table (RT-02)**

```
10.12.0.0/16 → local
0.0.0.0/0    → NAT
```

Associated subnets:

- Private Subnet A
- Private Subnet B

Notice that:

- One public route table can be associated with multiple public subnets.
- One private route table can be associated with multiple private subnets.
- Each subnet is associated with only one route table at a time.

## 2. Can we create a separate Route Table for every subnet?

Absolutely!

For example:

| VPC component   | Route Table |
| --------------- | ----------- |
| Public Subnet A | Public-RT   |
| Public Subnet B | Public-RT   |
| Backend Subnet  | Backend-RT  |
| Database Subnet | Database-RT |

You might do this when backend and database subnets require different routing policies.

## 3. Important AWS rule

Every VPC automatically gets a **Main Route Table** when created.

You have two choices:

1. Use the Main Route Table for subnets that don't have an explicit association.
2. Create additional custom Route Tables and explicitly associate subnets with them.

A subnet can only be associated with one route table at a time.

## 4. Real-world banking application example

Imagine deploying a banking application:

<img src="./imgs/Amazon RDS for Db2 with application servers.png" />

Reference: [Best practices for creating a VPC for Amazon RDS for Db2 | AWS Database Blog](https://aws.amazon.com/blogs/database/best-practices-for-creating-a-vpc-for-amazon-rds-for-db2/)

| Subnet     | Route Table | Routing          |
| ---------- | ----------- | ---------------- |
| Public-AZ1 | Public-RT   | Internet Gateway |
| Public-AZ2 | Public-RT   | Internet Gateway |
| App-AZ1    | App-RT      | NAT Gateway      |
| App-AZ2    | App-RT      | NAT Gateway      |
| DB-AZ1     | DB-RT       | Local only       |
| DB-AZ2     | DB-RT       | Local only       |

This provides better control over network traffic.

## Summary

Remember this simple rule:

- **VPC** = One private network.
- **Subnets** = Multiple network segments.
- **Route Tables** = Multiple routing configurations.
- **Subnet-to-Route Table** = One active association per subnet.

You can have many subnets sharing a route table, or give each subnet its own route table.
