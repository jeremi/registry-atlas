# Inspect a registry with Atlas

Use this page to point Atlas at a published registry, explore the catalog and discovery
artifacts it exposes, and check whether its published capabilities match what the strict
capability engine can verify.

## When to use this

Use these steps when you want to:

- Confirm that a registry's metadata endpoint returns well-formed Data Catalog Vocabulary (DCAT)
  or BRegDCAT-AP documents before you write integration code.
- Browse the schemas, SHACL shapes, ODRL policies, and evidence offerings the registry publishes.
- Run a strict capability query to check whether the registry's metadata supports a specific
  information need (for example, farmer registration status or disability status).

## Prerequisites

- Atlas is running locally.
  Follow [Run Atlas locally](./run-locally.md) first if you have not already.
- You have the metadata endpoint URL for the registry you want to inspect.
  For Registry Relay, this is the URL at the path `/metadata` (for example,
  `http://127.0.0.1:4242/metadata` for the local all-standards demo).
- Optional: a bearer token if the endpoint requires authorization.
  Bearer tokens are session-only in Atlas and are never persisted.

## Steps

### 1. Open Atlas

Open `http://127.0.0.1:5177` in a browser.

### 2. Enter the registry URL

Type the catalog endpoint URL into the URL field in the top bar.

For the Registry Relay all-standards demo, the URL is:

```text
http://127.0.0.1:4242/metadata
```

If the endpoint requires authorization, paste the bearer token into the session token field
next to the URL.
The token is forwarded to the proxy and is discarded when the browser tab closes.

### 3. Select a profile (optional)

Atlas infers the catalog profile from the `conformsTo` declaration in the catalog document
when one is present.
Supported profiles are DCAT-AP 3.0.0, DCAT-AP 2.1.1, BRegDCAT-AP, and the Registry Relay
publisher-specific profile.
If Atlas cannot infer the profile, select one manually from the profile dropdown.

### 4. Run discovery

Press **Discover**.

The proxy fetches the catalog document and follows links to retrieve every artifact it finds:
SHACL shapes, JSON Schema files, ODRL policy documents, OpenAPI descriptions, and OGC API
Records landing pages.
Atlas classifies each fetched artifact into a semantic asset kind and assembles a
`DiscoveryReport`.

Discovery progress is visible in the loading state.
The proxy enforces an 8-second timeout per request and a 2 MB response size limit.
Large or slow registries may produce partial reports if artifacts time out.

### 5. Browse the Overview tab

The **Overview** tab shows:

- Total counts of discovered artifact types and semantic assets.
- Recognized profile and conformance status.
- Gaps or missing items (for example, missing policy documents or absent SHACL shapes).
- Follow-up evidence links.

Gaps are flagged explicitly.
A missing item in the overview means Atlas could not find or parse that artifact kind,
not necessarily that the registry does not publish it.
The artifact may be behind an auth-required endpoint, may use a content type the proxy
does not accept, or may be linked incorrectly.

### 6. Browse discovered assets in the Semantic assets tab

Open **Semantic assets**, select a dataset and check **Access methods**.
Atlas infers this grouping by matching a distribution or service URI or its
endpoint URL against dataset URI prefixes. A published link can be missing
from the list, and a match alone does not prove the publisher declared it.

To verify a link, check the source catalogue or [save a CLI harvest](./reference.md#cli-quick-reference).
In a v2 report, find the dataset URI in `report.relations` as the subject of
`dcat:distribution`. Follow the object URI to the distribution and check its
`dcat:accessURL`, if declared.

### 7. Trace a public service to its evidence providers

Open **Services** for a source that publishes CPSV-AP and CCCEV descriptions.
Check the authority and each requirement. For an evidence option, look for
the named providers and access services. A missing route means the description
did not establish that link. A dataset alone does not establish a public service.

### 8. Run a strict capability query

Run the [bundled command-line example](./run-locally.md#verification) to try
the strict matcher. For your own source, [save a harvest](./reference.md#cli-quick-reference)
and pass the saved JSON file to `--envelope`. This example looks for the exact
label `Farmer` in that file.

```sh
cargo run -q -p system-capability-discovery --bin system-capability-query -- \
  --envelope target/registry.json --need farmer_status label Farmer --pretty
```

Use terms from the published metadata.
See [Registry Atlas reference](./reference.md) for the canonicalization rules.

The engine produces candidate routes for each matched need.
Each candidate route includes:

- A confidence indicator.
- The access endpoint URL.
- The access kind (for example, `data_service`, `distribution`).
- Evidence references (the discovered artifact and field that produced the match).
- Gaps (for example, `LegalBasisUnknown`, `AuthorityUnknown`, `FreshnessUnknown`).
- Review flags that indicate where human or governance review is recommended.

Candidate routes point you to where data might be, with evidence for why.
Authorization and legal access checks are outside Atlas's scope.

Once you have a candidate route, copy the access endpoint URL from the route detail and make
a test call directly against the registry (with whatever authorization your integration holds).
The gaps listed on the route (for example, `LegalBasisUnknown`) tell you what you still need
to confirm before putting the route into production code.

### 9. Inspect the evidence trail

Open **Evidence** to inspect the metadata trail and expand **Semantic discovery report** for a summary.

The comparison view lets you separate:

- `core` view: only fields that Atlas recognized via standard DCAT, DCAT-AP, or BRegDCAT-AP vocabulary.
- `publisher` view: registry-specific metadata that Atlas found but did not map to a standard term.
- `diff` view: side-by-side comparison of the two.

## Verification

After completing the steps, confirm:

- The Overview tab shows at least one catalog asset and no parse errors.
- The Semantic assets tab lists datasets or data services.
- The capability query returns candidate routes for at least one need when the registry
  publishes metadata with the terms you queried.
- The Evidence tab shows the report summary with a non-zero semantic asset count.

For the Registry Relay all-standards demo, the expected summary is 168 assets across 29 artifacts,
broken down as follows: 1 `api_description`, 3 `catalog`, 22 `class`, 44 `data_service`,
27 `dataset`, 44 `distribution`, and 27 `policy`.
These counts are verified against the bundled fixture at
[`fixtures/system-capability/registry-relay-all-standards.report.json`](https://github.com/jeremi/registry-atlas/blob/main/fixtures/system-capability/registry-relay-all-standards.report.json)
and match the expected values documented in
[`HOW_TO_TEST_V0_1.md`](https://github.com/jeremi/registry-atlas/blob/main/HOW_TO_TEST_V0_1.md).

## Troubleshooting

### Atlas shows `fetch-error` or `auth-required`

Check that the registry endpoint is reachable and that the URL is correct.
If the endpoint requires a bearer token, confirm the token is entered in the session token field.
If you are inspecting a local Registry Relay instance, confirm `ATLAS_PROXY_ALLOW_LOCAL=1` is
set or that `NODE_ENV` is not `production`.

### Discovery returns zero assets

The catalog document may use a format or content type the proxy does not accept.
The proxy allows `application/ld+json`, `application/json`, `application/schema+json`,
`application/vnd.oai.openapi+json`, `application/yaml`, and `text/*` responses.
RDF/XML and N-Quads are not yet supported.

### Capability query returns no matches

The strict engine requires exact term matches after canonicalization.
Browse the harvested report assets to find the exact labels,
IRIs, or field names the registry publishes.
Use those values as your query terms.

### Response size limit exceeded

The proxy caps responses at 2 MB.
A registry that serves a very large SHACL graph or JSON Schema in a single document may
exceed this limit.
Set `ATLAS_PROXY_MAX_BYTES` to a higher value in the proxy environment if needed.

## Next

- [Registry Atlas reference](./reference.md)
- [Registry Atlas overview](./overview.md)
- [Run Atlas locally](./run-locally.md)
