# NAT Gateways

A NAT gateway is a Network Address Translation (NAT) service. You can use a NAT gateway so that instances in a private subnet can connect to services outside your VPC, but external services cannot initiate a connection with those instances.

Each NAT gateway is created in a specific AZ and implemented with redundancy in that zone. If you have resources in multiple AZs and they share one NAT gateway, and if the NAT gateway's AZ is down, resources in the other AZs lose internet access.

Below we can visually see this concept.

```mermaid
flowchart TD
    I[Internet]
    subgraph VPC
        subgraph AZ1[Availability Zone 1]
            subgraph PUB1[Public subnet]
                NAT[NAT gateway]
            end
            subgraph PRIV1[Private subnet]
                S1[Instances]
            end
        end
        subgraph AZ2[Availability Zone 2]
            subgraph PRIV2[Private subnet]
                S2[Instances]
            end
        end
    end
    S1 --> NAT
    S2 -->|Loses internet access if AZ 1 is down| NAT
    NAT --> I
```

## Resiliency

To provide resiliency for applications, a NAT gateway must be deployed to each AZ, with a default route in each private subnet pointed to a NAT gateway inside a public subnet within its own AZ.

```mermaid
flowchart TD
    I[Internet]
    subgraph VPC
        subgraph AZ1[Availability Zone 1]
            subgraph PUB1[Public subnet]
                NAT1[NAT gateway]
            end
            subgraph PRIV1[Private subnet<br/>0.0.0.0/0 to NAT gateway in AZ 1]
                S1[Instances]
            end
        end
        subgraph AZ2[Availability Zone 2]
            subgraph PUB2[Public subnet]
                NAT2[NAT gateway]
            end
            subgraph PRIV2[Private subnet<br/>0.0.0.0/0 to NAT gateway in AZ 2]
                S2[Instances]
            end
        end
    end
    S1 --> NAT1 --> I
    S2 --> NAT2 --> I
```
