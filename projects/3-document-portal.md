# Document portal

**Question:** how do you run an internal web app where nobody handles a password or storage key?

A Flask portal where officers upload documents and reviewers can only read them. I deployed it from source, then as a container, then on two other container platforms to compare them.

```mermaid
flowchart LR
    U[Staff] -->|Entra ID sign-in| A[App Service<br>Flask portal]
    R[Container Registry] -->|image| A
    A -->|managed identity| B[(Blob storage)]
    A -->|managed identity| T[(Table storage)]
    A -->|private endpoint| K[Key Vault]
    A --> M[Application Insights]
```

## Checks

| Test | Result |
|---|---|
| Officer uploads a document | Stored, and its SHA-256 matched the local file |
| Reviewer tries to upload | 403, stopped by the role check |
| Request without signing in | 401 |
| Anonymous request straight to storage | Refused: public access is off |
| App restarted, then a new version released | Documents still there |

The app and the user are authorised separately. The user's role decides what they can do in the portal; the app's managed identity decides what the portal can touch, scoped to one blob container and one table.

## Comparing the hosting options

| Platform | Unit | Good for |
|---|---|---|
| App Service | Apps sharing a plan | A web app that needs sign-in and TLS handled for it |
| Container Instances | A group of containers sharing a network | A short job or a tightly coupled pair |
| Container Apps | Replicas of one revision | A service that scales and releases by revision |

## What I learned

- **"Pushed", "running" and "serving" are three different claims.** Each needs its own evidence: the image digest, the version endpoint and request telemetry.
- **Stopping an app does not stop its bill.** The plan, registry and private endpoint are charged whether or not the app runs. The whole lab cost $2.74 over three days.
