# Azure cloud projects

Four systems I deployed, tested and broke on Azure between October and December 2026. Each write-up covers the architecture, what I measured and what I learned.

| Project | Focus | Headline result |
|---|---|---|
| [Load balancing and autoscale](projects/1-load-balancing-and-autoscale.md) | VMs, Load Balancer, scale sets, managed identity | Losing a server cost 5 seconds of errors instead of 52 |
| [Private document vault](projects/2-private-document-vault.md) | VPN, NAT, private endpoints, private DNS | Storage reachable only through the VPN, with public access off |
| [Document portal](projects/3-document-portal.md) | App Service, Entra ID, Key Vault, containers | No storage keys or connection strings anywhere in the app |
| [Campus store](projects/4-campus-store.md) | AKS, Container Apps, Azure SQL, Cosmos DB | Two buyers, one item left: exactly one order |

## Skills used

- **Compute:** Virtual Machines, scale sets, App Service, Container Instances, Container Apps, AKS
- **Networking:** VNets, peering, NSGs, Load Balancer, NAT Gateway, site-to-site and point-to-site VPN, Private Link, private DNS
- **Identity:** Entra ID app roles, managed identities, least-privilege RBAC, Key Vault
- **Data:** Azure SQL, Cosmos DB, Blob, Table, Queue and File storage
- **Operations:** Docker, Container Registry, Application Insights, rolling releases and rollbacks, cost analysis

## Relevant coursework

Cloud Development, Databases and Operating Systems at LUMS.

## About this repository

These projects were labs in a cloud development course at LUMS. The scenarios and starter applications belong to the course, so this repository has no assignment text, starter code or solution code. It describes the systems and my own measurements. I used Claude as a study and debugging assistant, including to draft some of the campus store's data-access code, which I reviewed, ran and tested.

The resources have been deleted, and identifiers such as subscription IDs and IP addresses are left out.
