# Azure Virtual Networks, Peering, Containers, and Load Balancer

I built a small multi-region network in **Microsoft Azure**: two virtual networks in different regions connected with **VNet peering**, three container instances (Linux and Windows) running inside them, and an **Azure Load Balancer** that publishes the containers through one public front end. When I finished, I deleted every resource to avoid ongoing cost.

**Skills shown:** Azure virtual networks and address planning, VNet peering across regions, Azure Container Instances (Linux and Windows), Azure Load Balancer backend pools, rules and health probes, resource cleanup.

## Architecture

```mermaid
flowchart LR
    U[Internet user] -->|ports 8081 / 8082 / 8083| LB["Azure Load Balancer<br/>NorwayEast-LB-lucyc"]
    subgraph N["VNet NorwayEast-lucyc, 10.0.0.0/24, Norway East"]
        NG["nginx container<br/>Linux, 10.0.0.4"]
        HW["helloworld container<br/>10.0.0.5"]
    end
    subgraph B["VNet BelgiumCentral-lucyc, 10.0.1.0/24, Belgium Central"]
        WN["windows container<br/>Windows, 10.0.1.4"]
    end
    LB --> NG
    LB --> HW
    LB --> WN
    N <-->|VNet peering| B
```

| Resource | Region | Address or setting |
| --- | --- | --- |
| Virtual network `NorwayEast-lucyc` | Norway East | `10.0.0.0/24` |
| Virtual network `BelgiumCentral-lucyc` | Belgium Central | `10.0.1.0/24` |
| Container `nginx` (Linux) | Norway East | private IP `10.0.0.4` |
| Container `helloworld` | Norway East | private IP `10.0.0.5` |
| Container `windows` (Windows) | Belgium Central | private IP `10.0.1.4` |
| Load balancer `NorwayEast-LB-lucyc` | Norway East | three backend pools and three rules on front-end ports 8081, 8082 and 8083 |

## 1. Virtual networks

I created one virtual network in each region with non-overlapping `/24` address spaces, so they could be peered later.

![Norway East virtual network](screenshots/01-virtual-network-norway-east.png)
![Belgium Central virtual network](screenshots/02-virtual-network-belgium-central.png)

## 2. Peering

I peered the networks in both directions. Azure requires a peering on each side, and both show **Fully synchronized**, which lets resources in one region reach private addresses in the other.

![Peering from Norway East](screenshots/03-peering-norway-to-belgium.png)
![Peering from Belgium Central](screenshots/04-peering-belgium-to-norway.png)

## 3. Container instances

I deployed three container instances into the virtual networks: an `nginx` Linux container and a `helloworld` container in Norway East, and a Windows container in Belgium Central. The private IPs come from each network's address range.

![nginx container](screenshots/05-container-nginx.png)
![helloworld container](screenshots/06-container-helloworld.png)
![Windows container](screenshots/07-container-windows.png)

## 4. Load balancer

I created a load balancer with one backend pool per container and one rule per pool, each with an HTTP health probe. Browsing to the load balancer's public address on port 8082 returned the helloworld container's welcome page, which confirmed traffic reaching a container through the load balancer.

![Load balancer overview](screenshots/09-load-balancer-overview.png)
![Backend pools](screenshots/10-backend-pools.png)
![Load balancing rules](screenshots/11-load-balancing-rules.png)
![helloworld served through the load balancer](screenshots/08-helloworld-through-load-balancer.png)

## 5. Cleanup

I deleted all resources when I finished. The resource group list is empty.

![Resources deleted](screenshots/12-resources-deleted.png)

## Troubleshooting note

The nginx page did not load in the browser; I got an error and did not resolve it during the lab. Reviewing the rules table afterwards, the pattern is visible: the helloworld rule maps front-end port 8082 to **back-end port 80** and worked, while the NGINX and Windows rules map to back-end ports **79** and **78**. Web containers normally listen on port 80, so those two rules most likely pointed at ports with nothing listening. The fix would be to edit those rules to use back-end port 80, then confirm the health probe reports healthy.

## What I would improve

- Fix the back-end ports on the NGINX and Windows rules, then test all three front-end ports.
- Add a network security group that allows only the needed ports.
- Use an Application Gateway or a standard HTTPS front end instead of plain HTTP on non-standard ports.
- Define the environment as code (Bicep or Terraform) so it can be rebuilt and torn down in minutes.
