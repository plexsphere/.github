# Plexsphere

**The sovereign control plane between your ecosystem and any provider.**

> _Infrastructure you can't move is infrastructure you don't control._

Plexsphere makes heterogeneous, multi-provider infrastructure (bare-metal,
VMs, Kubernetes clusters, and edge devices, across clouds and on-premises)
behave as one coherent fabric. It provides identity, policy, secrets, mediated
access, and provisioning on open standards, over an encrypted WireGuard mesh
of [plexd](https://github.com/plexsphere/plexd) agents. Services are built
against Plexsphere, not against a provider, so the infrastructure underneath
can change without them noticing.

> ⚠️ **Status: Pre-release.** Plexsphere is under active development and has
> no tagged release yet. APIs and the domain model will evolve as the platform
> is validated against real deployments.

## What it does

- **Identity** — per-Domain OIDC federation and relationship-based access
  control (ReBAC) along a Domain → Project → Resource hierarchy. Plexsphere
  stores no passwords; 2FA, OTP, and WebAuthn stay with your identity provider.
- **Network** — an end-to-end encrypted WireGuard mesh across providers.
  Bridges add relay fallback for nodes behind NAT, public ingress, site-to-site
  tunnels, and user access.
- **Policy** — declarative L3/L4 rules targeted by labels, compiled per node
  and delivered as Ed25519-signed events.
- **Secrets** — values are stored in OpenBao and reach a node wrapped in that
  node's own key. They are never persisted on the node in plaintext.
- **Mediated access** — short-lived, JWT-bound, audited `ssh`, `k8s`, and
  `tcp` sessions through the mesh instead of services exposed to the internet.
- **Provisioning** — versioned Crossplane Blueprints create VMs, clusters, and
  bridges on AWS, GCP, Azure, Hetzner, or OpenStack, with cloud credentials
  kept in OpenBao; the new resource joins the mesh on first boot. Existing
  machines and clusters can be adopted instead.
- **Operations and governance** — fleet-wide actions and hooks, ingest of
  metrics, logs, and node audit events with forwarding to your own sinks, a
  tamper-evident audit log, and approval workflows for dual control.

## Trust model

Plexsphere is the control plane. It may mediate the session plane (operator
access, checked against ReBAC and audited), and it is never on the data plane:
it holds no node private keys and forwards no traffic between nodes. Each
Domain has its own mesh and identity realm.

## Surfaces

- **Console** — the operator web UI for every Domain and Project.
- **`plexctl`** — the CLI, with the same authorization model as the Console.
- **REST + SSE API** — versioned under `/v1` and described by OpenAPI 3.1.
  The Console and `plexctl` use the same API.

Plexsphere is self-hostable end to end and installs with Helm.
