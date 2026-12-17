# Pattern component dependencies

This maps the current repository configuration so we can move to a four-component core: **ZTWIM, Vault, cert-manager, and External Secrets Operator (ESO)**. That is the target, not what [`values-hub.yaml`](../values-hub.yaml) installs today.

- **Also on in today's hub:** Keycloak, qtodo, qtodo-db, ACM, the managed-cluster chart, CA distribution (`ztvp-certificates`), compliance scanning, and ACS (Central, Secured Cluster, and policies). Managed-cluster imports are configured with an empty list by default.
- **Opt-in today:** ODF/NooBaa storage, Quay, NetObserv/Loki, RHTAS, RHTPA, OpenShift Pipelines, Tekton Chains configuration, the qtodo supply-chain pipeline, and its registry and authentication variants. Confidential Containers uses a separate values profile.
- **Platform prerequisites:** OpenShift and the Validated Patterns bootstrap (OpenShift GitOps/Argo CD and the Validated Patterns Operator) are outside the four-component core. So are cluster ingress, OpenShift service CA, and persistent volume provisioning. In particular, the platform `StorageClass` used by PVCs is not the optional ODF/NooBaa object storage feature.

**Reading the graphs:** `A → B` means A needs or consumes B in the configuration shown. A dotted arrow is conditional, an optional integration, or a configuration reference rather than a runtime prerequisite. Labels say which. The first graph is specifically about feature resolution, not runtime. Arrows are not Argo CD sync waves. See the [sync-wave inventory](SYNC-WAVE-INVENTORY.md) for ordering.

## What the feature generator enables

These are the direct `depends_on` links in [`scripts/features/features.yaml`](../scripts/features/features.yaml). The generator resolves them transitively. The two isolated nodes, Entra ID for qtodo and UDN, have no declared dependencies even though they configure existing apps.

```mermaid
flowchart LR
    net["NetObserv"] --> storage["Storage"]
    quay["Quay"] --> storage
    rhtpa["RHTPA"] --> storage
    chains["Tekton Chains"] --> pipelines["OpenShift Pipelines"]
    chains --> rhtas["RHTAS"]
    supply["Supply chain"] --> chains
    supply --> rhtpa
    supply --> storage
    tokens["Quay token generator"] --> supply
    protected["Protected repos"] --> supply
    entra["Entra ID for supply chain"] --> supply
    supply -.->|requires a registry choice| registry["1: Quay / 2: BYO / 3: OpenShift"]
    tokens -.->|option 1 only| registry
    entq["Entra ID for qtodo"]
    udn["User-Defined Network"]
```

Storage, RHTAS, and Pipelines have no `depends_on` entries of their own either. **Pipelines can be enabled without RHTAS.** It is this pattern's Chains configuration and signing workflow that need RHTAS. Registry option 1 adds the Quay app and subscription through its [registry overlay](../scripts/features/registry/option-1-quay.yaml), not through a `supply-chain → quay` dependency. Options 2 and 3 do not deploy Quay, but still include object storage for RHTPA.

## Core, user identity, and the qtodo demo

```mermaid
flowchart LR
    subgraph foundation["Target core"]
        eso["ESO and vault-backend store"]
        vault["Vault"]
        ztwim["ZTWIM / SPIRE"]
        cm["cert-manager"]
    end
    eso -->|Kubernetes auth and KV reads| vault
    vault -->|SPIRE issuer for hub JWT auth| ztwim
    kc["Keycloak and ztvp realm"] -->|admin, DB, and realm secrets| eso
    kc -->|SPIFFE IdP and JWKS| ztwim
    app["qtodo"] -->|OIDC in default hub| kc
    app -->|SPIFFE socket and SVIDs| ztwim
    app -->|reads DB credentials via SPIFFE JWT| vault
    app -->|truststore password| eso
    app -->|PostgreSQL| db["qtodo-db"]
    db -->|same DB password via ExternalSecret| eso
    app -->|mounts ztvp-trusted-ca| ca["ztvp-certificates"]
    ca -->|Policy and Placement for CA distribution| acm["ACM"]
    kc -.->|qtodo client ID, subject, roles and users| app
    kc -.->|ACS client and user definitions| acs["ACS Central"]
    kc -.->|signer client and demo user| rhtas["RHTAS"]
    kc -.->|CLI and frontend clients, scopes and user| rhtpa["RHTPA"]
    udn["UDN overlay"] -->|app network attachment| app
    udn -->|shared CUDN and static DB IP| db
    app -.->|alternative OIDC provider| entra["Microsoft Entra ID"]
    trustee["Trustee in CoCo profile"] -->|Issuer and Certificate resources| cm
```

- **Two Vault paths:** ESO reads Vault using Kubernetes auth. qtodo uses SPIRE JWT auth to Vault directly for its DB credentials, while qtodo-db reads the same Vault password through ESO. The shared [Vault JWT override](../overrides/values-vault-jwt.yaml) defines app-specific policies and a `qtodo` role even in the unmodified hub. The Keycloak realm URL in that role is a **JWT audience string**, not an endpoint Vault contacts for verification. Vault contacts SPIRE. The Entra ID overlays change the audience along with qtodo's OIDC settings. See [Vault](vault.md) and the [qtodo chart](../charts/qtodo).
- **Keycloak's reverse arrows are ownership, not readiness:** The [realm values](../charts/rh-keycloak/values.yaml) import clients, users, roles, and secret placeholders for qtodo, ACS, RHTAS, and RHTPA even when the respective workloads are absent. The wrapper generates `qtodo-client-id` in the **Keycloak namespace**. Keycloak does not wait for qtodo to deploy. It does need the referenced Vault data, and its [PreSync hook](../charts/rh-keycloak/templates/wait-for-eso-webhook.yaml) waits for ESO before applying ExternalSecrets. Keycloak has its own PostgreSQL, not qtodo-db.
- **CA distribution is not cert-manager:** [`ztvp-certificates`](../charts/ztvp-certificates) extracts OpenShift ingress/service CAs (and configured custom CAs), then distributes the trust bundle through ACM in the hub configuration. qtodo's SPIRE-enabled deployment mounts that bundle. The checked hub charts do not show a cert-manager-issued TLS prerequisite for Vault, ESO, or ZTWIM. Vault's chart uses OpenShift service certificates by default. Trustee in the CoCo profile has a concrete cert-manager dependency.
- **UDN is a two-chart option:** The [UDN fragment](../scripts/features/udn.yaml) configures both qtodo and qtodo-db. Both namespaces, the shared secondary network, the static PostgreSQL IP, and OpenShift multi-network policy support need to agree. The generator does not install either app for this fragment.

## Storage, signing, and the supply chain

```mermaid
flowchart LR
    storage["NooBaa MCG"] -->|operator and bucket provisioning| odf["ODF"]
    quay["Built-in Quay"] -->|object bucket claim| storage
    quay -->|Quay bootstrap users and repos| eso["ESO / Vault-backed secrets"]
    net["NetObserv and LokiStack"] -->|Loki S3 bucket and credentials| storage
    pa["RHTPA"] -->|S3 bucket and credentials| storage
    pa -->|Policy creates the RHTPA CR| acm["ACM"]
    pa -->|PostgreSQL and CLI secrets| eso
    pa -->|frontend and CLI OIDC by default| kc["Keycloak realm"]
    pa -.->|SPIFFE helper and JWT role configuration| spire["ZTWIM / SPIRE"]
    as["RHTAS"] -->|Fulcio workload issuer| spire
    as -->|Fulcio email issuer in standard fragment| kc
    pa -.->|optional Sigstore endpoints| as
    ch["Tekton Chains configuration"] -->|operator-managed TektonConfig| tek["OpenShift Pipelines"]
    ch -->|Fulcio, Rekor and TUF| as
    ch -->|SPIFFE CSI and Chains identity| spire
    sc["qtodo supply-chain pipeline"] -->|Tekton Tasks and Pipeline| tek
    sc -->|sign and verify artifacts and images| as
    sc -->|SBOM upload in generated variants| pa
    sc -->|registry and enabled integration secrets| eso
    sc -->|SPIFFE signing by default| spire
    sc -.->|emits provenance results consumed by Chains| ch
    sc -->|push images and attestations| reg["Selected registry"]
    reg -.->|option 1| quay
    reg -.->|option 2| byo["BYO registry"]
    reg -.->|option 3| ocp["OpenShift image registry"]
    qt["qtodo"] -.->|pull image when registry is configured| reg
    sc -->|hard-coded restart RBAC target| ns["qtodo namespace"]
    sc -.->|restarts deployment if present| qt
    sc -.->|custom Git or Quay CA bundle| ca["ztvp-certificates"]
    reg -.->|node image-pull trust for options 1 and 3| ca
    token["Quay robot-token option"] -->|federated robot provisioner| sc
    token -->|identity token issuer| vault["Vault"]
    token -->|VaultDynamicSecret and Webhook generators| eso
    token -->|robot federation exchange| quay
    private["Protected repos option"] -->|Git credentials in Vault via ESO| eso
    private -->|configures clone authentication| sc
    entra["Entra ID supply-chain overlay"] -.->|changes email issuer| as
    entra -.->|changes OIDC provider| pa
    entra -.->|changes signing and SBOM upload auth| sc
```

- **Quay and NetObserv:** The [pattern's Quay override](../overrides/values-quay.yaml) uses `objectStorage.mode: odf` and Vault-backed bootstrap credentials. The upstream chart has a separate `mcg` mode, not what the pattern's Quay feature selects. [NetObserv](../charts/netobserv) uses the shared bucket provisioner for Loki and also needs a cluster PVC storage class for Loki. The feature installs both NetObserv and Loki operators.
- **RHTPA:** The [chart](../charts/rhtpa-operator) owns a separate PostgreSQL, creates an object bucket claim, and uses an ACM `Policy`/`PlacementRule` to create the `TrustedProfileAnalyzer` CR on `local-cluster`. It also has a separate ingress CA extraction job. Its SPIFFE helper ConfigMap and the [fragment's Vault JWT role](../scripts/features/rhtpa.yaml) are configuration coupling. The current CR template does not mount that SPIFFE helper, so these are not evidence that RHTPA startup requires SPIRE.
- **RHTAS and Chains:** The [Securesign template](../charts/rhtas-operator/templates/securesign.yaml) declares the SPIRE and Keycloak issuers, but it does not read Vault directly. The realm's demo credentials and optional pipeline OIDC credentials are separate, secret-backed integrations. [Chains](../charts/tekton-chains) uses the operator's `TektonConfig`, patches the controller configuration for SPIFFE, and creates SPIRE registration entries. The [pipeline](../charts/supply-chain/templates/pipeline-qtodo.yaml) calls RHTAS directly as well. Chains is part of the generated bundle, not the service the pipeline calls to sign each artifact.
- **Registry contracts:** qtodo and the pipeline share `global.registry.*`. With option 3 the [registry token refresher](../charts/supply-chain/templates/rbac/registry-token-refresher.yaml) uses SPIFFE JWT auth to write an OpenShift service-account token to Vault for ESO consumers. With short-lived Quay tokens, the [imperative Vault job](../ansible/configure-vault-quay-federation.yaml) and supply-chain robot provisioner set up federation, and ESO supplies separate push and pull credentials. qtodo's image seed job is incompatible with the read-only Quay pull token. See [registry options](supply-chain.md) and [short-lived Quay tokens](quay-short-lived-tokens.md).
- **qtodo namespace is a deployment dependency:** The chart always renders the [restart Role and RoleBinding](../charts/supply-chain/templates/rbac/pipeline-qtodo-restarter.yaml) in `qtodo`. The task itself skips the restart if the deployment is absent. A standalone pipeline still needs that namespace unless the RBAC is gated or moved. The generator also patches the existing `ztvp-certificates` app for supply-chain CA distribution and node trust. It warns and skips the patch if the app is missing.

## Cluster management, security, and alternate profiles

```mermaid
flowchart LR
    imports["Managed-cluster chart"] -->|import and policy APIs| acm["ACM"]
    imports -.->|kubeconfig for configured imports| eso["ESO with Vault"]
    acs["ACS Central"] -->|admin credentials| eso
    acs -->|OIDC login in default hub| kc["Keycloak realm"]
    acs -.->|commented registry integration values| quay["Quay"]
    secured["ACS Secured Cluster"] -->|Central endpoint and registration| acs
    policies["ACS policies"] -->|policy API and enforcement path| secured
    policies -.->|demo policy scope| demo["qtodo and qtodo-db namespaces"]
    compliance["Compliance scanning"] -->|scan APIs and controller| co["Compliance Operator"]
    workload["hello-coco"] -->|peer-pod runtime| sandbox["Sandboxed Containers"]
    workload -->|attestation and key release| trustee["Trustee / KBS"]
    workload -->|in-VM agent and x509pop| ztwim["ZTWIM / SPIRE"]
    workload -->|copies OpenShift pull secret, not from Vault| eso
    sandbox -->|peer-pods configuration| sp["Sandbox policies"]
    sandbox -->|configured Vault-backed secret store| eso
    sp -->|Policy distributes peer-pods configuration| acm
    trustee -->|KBS and attestation certificates| cm["cert-manager"]
    trustee -->|Vault-backed KBS inputs| eso
    trustee -->|secured profile reference-values policy| acm
    setup["CoCo imperative jobs"] -->|configures server x509pop| ztwim
    setup -->|initdata and agent credentials for KBS| trustee
```

- **ACS:** [Central](../charts/acs-central) seeds the registration secret used by the [Secured Cluster](../charts/acs-secured-cluster), and the two values blocks agree on `clusterName`. Both use the RHACS operator. The [ACS policies](../charts/acs-policies) target the demo namespaces. Quay integration is referenced in values, but the current Central templates do not consume `integration.quay`. Neither the default ACS policy chart nor the pipeline templates make ACS a prerequisite for the supply chain.
- **ACM and compliance:** The [managed-cluster chart](../charts/acm-managed-clusters) can pull import kubeconfigs through ESO and distribute hub GitOps trust/namespace policies when clusters and groups are configured. Compliance scanning uses its own operator and platform scan-result PVCs, not the optional NooBaa backend.
- **Other values profiles:** [`values-coco-dev.yaml`](../values-coco-dev.yaml) deploys the [CoCo stack](CONFIDENTIAL-CONTAINERS.md) with its own operators and imperative jobs. [`values-standalone.yaml`](../values-standalone.yaml) contains Vault and ESO. [`values-group-one.yaml`](../values-group-one.yaml) and [`values-devel.yaml`](../values-devel.yaml) contain ESO without a local Vault app, and `devel` also installs Pipelines. For Vault-backed secrets on a spoke, the spoke's ESO store must be able to authenticate to and trust the configured Vault endpoint.

## What to separate first

1. **Move integration configuration out of the core.** Keep Vault initialization, the ESO store, and SPIRE issuer support in the base. Have each feature supply its own Vault paths, JWT roles, policies, network-policy additions, and secret inputs. Start with the always-loaded [Vault JWT override](../overrides/values-vault-jwt.yaml) and the app entries in the [secrets template](../values-secret.yaml.template).
2. **Split Keycloak's deployment from its realm integrations.** Enable qtodo, ACS, RHTAS, and RHTPA clients, users, and secret mappings with the features that need them. Switch the consumer's OIDC and JWT audience wiring together when selecting Entra ID or another provider.
3. **Make ACM dependencies explicit or replace them.** `rhtpa` currently declares storage but also needs ACM to create its CR. qtodo needs a named trust bundle, not ACM itself. Either select ACM-backed CA distribution when qtodo is enabled or supply the bundle another way. Treat registry node trust and pipeline CA trust as separate consumers of that capability.
4. **Separate Pipelines, signing, and the qtodo deployment.** Keep Pipelines independent of RHTAS. Put the qtodo restart RBAC, image seeding, and registry pull settings behind explicit integration flags so the build/sign workflow does not depend on the demo namespace or deployment unless requested.
5. **Test the combinations that expose hidden dependencies.** Start with core-only, qtodo with and without Keycloak, Pipelines alone, RHTPA with no implicit ACM, and supply chain against all three registries. Validate both the rendered resources (including namespace and secret references) and a fresh Argo CD sync.

**Scope:** Repository configuration and chart interfaces, including published chart versions that match the values ranges where inspected. A read-only comparison with the configured cluster was used as a cross-check, not as the definition of the default hub. The graphs group operator/CRD dependencies under their components except where a separate operator or policy controller is needed to explain a boundary. They are not an inventory of all product-internal resources or a claim that every feature combination has been deployed.
