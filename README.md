# Keycloak Multi-Tenant Helm Chart

This Helm chart deploys a production-ready, multi-tenant [Keycloak](https://www.keycloak.org/) cluster on Kubernetes. It is designed to provide secure, scalable, and highly available identity and access management for multiple tenants (realms) using a single Keycloak deployment.

## Features

- **Multi-Tenant Support:** Manage multiple realms (tenants) within a single Keycloak instance.
- **External PostgreSQL Integration:** Connects Keycloak to an external PostgreSQL database for reliable data storage.
- **Automated TLS with cert-manager:** Integrates with cert-manager and Let’s Encrypt to automatically provision and renew TLS certificates for secure HTTPS access.
- **Flexible Hostname/DNS Configuration:** Supports custom hostnames and multiple DNS names for SSO endpoints (e.g., `auth.example.com`, `login.example.com`).
- **Ingress Integration:** Easily expose Keycloak via your preferred ingress controller (e.g., Traefik, NGINX) with configurable ingress class.
- **Secure Secret Management:** Database credentials and admin credentials are stored securely in Kubernetes Secrets, generated and managed by the chart.
- **Customizable:** All Keycloak, database, and ingress settings are configurable via `values.yaml`.

## Prerequisites

- Kubernetes 1.20+
- Helm 3.0+
- [cert-manager](https://cert-manager.io/) (for automated TLS)
- An external PostgreSQL database (or managed Postgres service)
- An ingress controller (e.g., Traefik, NGINX)

## Installation

To install the chart, use the following command:

```bash
helm install <release-name> .
```

Replace `<release-name>` with your desired release name.

## Configuration

Configure tenants and Keycloak settings in your `values.yaml`. Example:

```yaml
keycloak:
  name: mytenant
  instances: 2
  db:
    vendor: postgres
    host: mytenant-postgres
    usernameSecret:
      name: keycloak-db-secret
      key: username
    passwordSecret:
      name: keycloak-db-secret
      key: password
  http:
    tlsSecret: mytenant-tls
  hostname:
    hostname: auth.example.com
  proxy:
    headers: xforwarded
  externalAccess:
    enabled: true

certificate:
  additionalDnsNames:
    - login.example.com
    - sso.example.com
```

You can override these values by specifying them in a `values.yaml` file or directly in the command line using `--set`.

## Accessing Keycloak

After deployment, retrieve the initial admin credentials:

```bash
kubectl get secret <release-name>-<tenant-name>-initial-admin -o jsonpath="{.data.username}" | base64 --decode
kubectl get secret <release-name>-<tenant-name>-initial-admin -o jsonpath="{.data.password}" | base64 --decode
```

Access the Keycloak admin console at:  
`https://<your-configured-hostname>/admin/`

## Uninstalling the Chart

To uninstall the chart, use the following command:

```bash
helm uninstall <release-name>
```

## Keycloak config automation (`keycloakConfig`)

Added 2026-10-23 to unblock the Operator's `KeycloakOIDCClient` CRD (used by `ITL.Headscale`/`ITL.Headscale.UI` and others) - that CRD needs the `client-admin-api:v2` feature enabled (`keycloak.features.enabled`, set by default in this chart's `values.yaml`) and a persistent admin service-account credential to call Keycloak's own admin REST API with.

A `post-install,post-upgrade` Helm hook Job (`templates/keycloak-config-job.yaml`, gated by `keycloakConfig.enabled`) handles both, idempotently - it's safe to run on every `helm upgrade`, not just the first install:

1. **`read-bootstrap-creds`** (kubectl image) - checks if `<crName>-admin` already exists. If so, every later step is skipped and the Job just exits clean.
2. **`create-admin-client`** (official Keycloak image, `kcadm.sh`) - only runs if step 1 didn't skip. Authenticates using the one-time `<crName>-initial-admin` bootstrap credentials (still valid until *someone* logs in as `temp-admin` and the Operator notices a real admin exists - see [Keycloak's bootstrap-admin docs](https://www.keycloak.org/operator/advanced-configuration)), creates a confidential client in the `master` realm with service accounts enabled, and scopes it to `realm-admin` on `itlusions-realm` specifically - **not** a global master superadmin.
3. **`write-admin-secret`** (kubectl image) - writes `<crName>-admin` with that client's credentials. This is the Secret both the Operator's `client-admin-api:v2` controller and step 4 below authenticate with.
4. **`apply-realm-config`** ([`keycloak-config-cli`](https://github.com/adorsys/keycloak-config-cli)) - applies `files/realm-config/itlusions-shared.yaml` idempotently: the `vpn-users`/`platform-admins`/`auditors` groups from [`ITL.K8s`'s persona doc](https://github.com/ITlusions/ITL.K8s/blob/main/docs/3-authentication/3.4-personas-and-roles.md), a `headplane-role` client scope, and (added 2026-10-30 for `ITL.Identity.Spire` Phase 2) the `spire-trust` identity provider plus the `svid-toggle-demo-workload-exchange` client that exchanges a SPIRE JWT-SVID for a Keycloak access token via RFC 7523 JWT Authorization Grant - see [`ITL.Identity.Spire/docs/1-operations/1.4-keycloak-token-exchange.md`](https://github.com/ITlusions/ITL.Identity.Spire/blob/main/docs/1-operations/1.4-keycloak-token-exchange.md) for why that grant type, not `token-exchange`, is the real mechanism on this Keycloak version, and for the one credential-handling step still pending a human to finish live verification.

**Deliberately out of scope**: per-app OIDC clients (headscale, headplane, itl-website, ...). Those stay owned by each app's own chart via its own `KeycloakOIDCClient` CR - this Job never gets RBAC into any namespace but its own. Once step 3 creates the admin secret, those CRs reconcile on their own via the Operator's existing watch loop; nothing here needs to know they exist.

### If the one-time bootstrap credential is already gone

If `<crName>-initial-admin` has already been consumed/deleted (true for any cluster where someone's logged in as `temp-admin` since) before this Job ever got to run once, step 2 fails - there's no automated fallback for that case by design (it would mean embedding some *other* standing admin credential, defeating the point). Create `<crName>-admin` by hand instead, same shape the Job would have produced: a confidential client in `master` with service accounts enabled, scoped to `realm-admin` on `itlusions-realm`, its `client-id`/`client-secret` in a Secret named `<crName>-admin` with those exact keys.

### Known gap: `headplane-role` isn't attached to the `headplane` client automatically

See the comment block in `files/realm-config/itlusions-shared.yaml` - realm-wide default client scopes can silently replace the realm's existing defaults, so this chart deliberately doesn't force it. Attaching `headplane-role` to the `headplane` client is a manual `kcadm.sh` step, documented there. Separately, the claim this mapper produces (the group's bare name, e.g. `platform-admins`) doesn't match Headplane's expected role vocabulary (`admin`, `auditor`, etc.) - also unresolved, also documented there.

## Notes

- For advanced configuration, see the chart's `templates/` and `values.yaml`.
- This chart is suitable for production and development environments.
- For more details on Keycloak multi-tenancy, see the [Keycloak documentation](https://www.keycloak.org/documentation).

---
<br>


**Niels Weistra** at **n.weistra@itlusions.com**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-blue?logo=linkedin&logoColor=white)](https://nl.linkedin.com/in/nielswei)