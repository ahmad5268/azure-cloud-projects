# Load balancing and autoscale

**Question:** what does it take to keep a web service up when a server fails or traffic spikes?

I ran the same Python web service three ways: on one VM, on two VMs behind a load balancer, and on a scale set that adds servers by itself.

```mermaid
flowchart LR
    U[Users] --> LB[Load Balancer<br>health probe]
    subgraph Private subnet
        A[Instance 1]
        B[Instance 2]
        C[Instances 3 and 4<br>added under load]
    end
    LB --> A & B & C
    A & B & C -->|managed identity| T[(Table storage)]
```

## Results

**When a server stopped**

| Setup | Longest outage | What fixed it |
|---|---|---|
| One VM | 52.5 s | I restarted it by hand |
| Two VMs behind the load balancer | 5.4 s (2 of 62 requests failed) | The health probe removed the dead server |

**Under load**

| Concurrent requests | One VM | Two VMs |
|---|---|---|
| 10 | 11.7 req/s, 0 failed | 19.7 req/s, 0 failed |
| 60 | 7.3 req/s, 150 failed | 18.4 req/s, 37 failed |
| 120 | 9.2 req/s, 204 failed | 14.6 req/s, 146 failed |

Under a sustained 10-minute overload, the scale set grew from two to four instances, then scaled back in. It still failed most requests in that run: it reacts to a 5-minute CPU average, so new servers arrived well after the spike began.

## What I learned

- **Autoscale handles growth, not sudden spikes.** A predictable rush needs capacity scheduled before it starts.
- **A healthy probe does not mean a fast service.** The probe endpoint kept answering while real requests timed out.
- **Bigger machines did not help.** The app is a single Python process, so a second CPU sat mostly idle. More instances did help.
- **Managed identity suits autoscale.** New instances get storage access without a key being copied to them.

I also connected this network to a hub VNet by peering and brought up a site-to-site VPN from the hub to a remote gateway. The tunnel connected and routes were correct, but no replies came back from the remote network, so I could not confirm end-to-end traffic.
