# Private document vault

**Question:** how do you let staff reach sensitive documents from anywhere without putting the storage on the internet?

```mermaid
flowchart LR
    L[Laptop] -->|point-to-site VPN| G[VPN Gateway]
    subgraph Virtual network
        G --> V[VM: DNS forwarder<br>and web proxy]
        G --> P[Private endpoints:<br>blob, file, queue, table]
        V --> P
    end
    P --> S[(Storage account<br>public access disabled)]
    V --> N[NAT Gateway] --> I[Internet]
```

## What I built

- A point-to-site VPN, so a laptop joins the virtual network from anywhere
- Private endpoints and private DNS zones for all four storage services, with public network access turned off
- A DNS forwarder, so VPN clients resolve storage names to private addresses
- A web proxy behind a NAT Gateway, giving travelling staff one fixed outbound address
- A small pipeline: documents in Blob storage, jobs in a queue, review notes in Files, status in a table

## Checks

| Test | Result |
|---|---|
| Read a document with the VPN on | Succeeded, over a private address |
| Same read, same credentials, VPN off | Refused |
| VM reads a document with its managed identity | Succeeded |
| Same VM tries to write a document | Refused: its role is read-only |
| SSH to the VM with the VPN off | Timed out: it has no public address |

I then caused two failures on purpose:

- **Wrong DNS answer.** The VPN was up and the credentials were valid, but storage was unreachable until the name resolved correctly again.
- **Proxy stopped.** Web access through the proxy failed, while document access carried on, because the two use separate paths.

## What I learned

- **Network access and permission are separate controls.** Reaching the storage did not grant rights to it, and valid rights did not help without a network path.
- **DNS is part of the security design.** With private endpoints, a wrong name lookup looks just like an outage.
