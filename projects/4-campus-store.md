# Campus store

**Question:** how do you release, roll back and scale a shop without losing or double-selling anything?

A store API running on Kubernetes and on Container Apps, with orders in Azure SQL and the product catalogue in Cosmos DB.

```mermaid
flowchart LR
    C[Client] -->|HTTPS| APP[Container Apps<br>store API]
    APP -->|managed identity| SQL[(Azure SQL<br>orders and stock)]
    APP -->|managed identity| COS[(Cosmos DB<br>catalogue)]
    ACR[Container Registry] --> APP
    ACR --> AKS[AKS cluster<br>rollout and recovery tests]
```

## Results

**The last item in stock.** Two buyers ordered the final unit at the same moment. One got the item, the other got a clear "out of stock" response, and stock ended at zero. The guarantee lives in the database, so it holds however many copies of the API run.

**Release and rollback on Kubernetes**, with a client sending two requests a second:

| Change | Requests | Failed |
|---|---|---|
| Version 1 to 2 | 101 | 0 |
| Rollback to version 1 | 74 | 3 |

**Query cost in Cosmos DB**

| Read | Cost |
|---|---|
| One product by ID and category | 1.0 RU |
| Browse one category | 2.9 RU |
| Search across all categories | 5.6 to 8.3 RU, depending on page size |

**Least privilege.** The API's database user can read, insert orders and update stock. An attempt to delete an order was refused by the database itself.

## What I learned

- **One clean release does not prove zero downtime.** The same settings gave no errors going forward and three going back. Real zero downtime needs graceful shutdown and connection draining.
- **Rolling back code does not roll back data.** Orders written by a faulty version stay in the database and need their own repair.
- **Local storage in a container is temporary.** Files survived a container restart but not a pod replacement.
- **Managed Kubernetes hides cost.** Two thirds of the $4.10 total sat in a separate resource group that Azure creates for the nodes.
