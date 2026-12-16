---
name: nanopub
description: Create, sign, publish, query, or retract nanopublications
argument-hint: [nanopub URL, description, or action]
---

Help the user work with nanopublications. This includes creating new nanopubs, fetching and inspecting existing ones, superseding or retracting nanopubs, and publishing to the test server or live network.

**Where things are.** `<skill-dir>` below means the directory this SKILL.md is in. The helper scripts (`<skill-dir>/scripts/`) and the mirror folders (`<skill-dir>/queries/`, `<skill-dir>/assertion-templates/`, `<skill-dir>/resource-views/`) live there, not in the project you are working in, so run the scripts by that full path. The project may have its own `scripts/` folder, templates or instructions (such as a CLAUDE.md); don't mix them up with this skill's. The project's instructions decide how the project is organized (where nanopub files go, naming, its own build scripts); this skill covers how nanopubs work. Scratch TriG files go in `tmp/` in the current working directory unless the project says otherwise. The nanopub CLI jar goes in `~/.nanopub/lib/` (step 4), never into the project.

## Creating an Agent/Bot Identity

To publish nanopubs on behalf of a software agent (bot), you need to create a dedicated identity with its own key pair and introduction nanopub.

### Generate an RSA key pair

```bash
openssl genrsa -out ~/.nanopub/<agent>_id_rsa 2048
openssl rsa -in ~/.nanopub/<agent>_id_rsa -pubout -outform PEM -out ~/.nanopub/<agent>_id_rsa.pub
```

Extract the public key as a single-line base64 string (needed for the introduction nanopub):

```bash
grep -v '^\-' ~/.nanopub/<agent>_id_rsa.pub | tr -d '\n'
```

`openssl genrsa` writes a PKCS#8 **PEM** file (with `-----BEGIN PRIVATE KEY-----` header lines). The CLI accepts that from **nanopub-java 1.92.0** onward; older jars expect only the headerless base64 body (as `mkkeys` writes it) and abort with a `PKCS8Key` parse error. The `sign` command also reads the sibling `<key>.pub` file, so keep both files next to each other.

**Never delete or alter key files in `~/.nanopub/`** — they are required to sign and retract nanopubs published with that identity. Losing a key means losing the ability to manage those nanopubs.

### Create an introduction nanopub

The introduction nanopub declares the agent's identity, links it to an owner (via ORCID), and registers its public key. The agent's IRI is typically a sub-IRI of this nanopub itself (e.g. `sub:agent-name`), which gets resolved to a full trusty URI after signing.

```turtle
@prefix this: <http://purl.org/nanopub/temp/np001/> .
@prefix sub: <http://purl.org/nanopub/temp/np001/> .
@prefix np: <http://www.nanopub.org/nschema#> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix npx: <http://purl.org/nanopub/x/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix orcid: <https://orcid.org/> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .

sub:Head {
  this: a np:Nanopublication ;
    np:hasAssertion sub:assertion ;
    np:hasProvenance sub:provenance ;
    np:hasPublicationInfo sub:pubinfo .
}

sub:assertion {
  sub:agent-name a npx:Bot, npx:SoftwareAgent ;
    foaf:name "Agent Display Name" ;
    <http://purl.org/vocab/frbr/core#owner> orcid:OWNER-ORCID .

  sub:decl npx:declaredBy sub:agent-name ;
    npx:hasAlgorithm "RSA" ;
    npx:hasPublicKey "PUBLIC-KEY-BASE64" .
}

sub:provenance {
  sub:assertion prov:wasAttributedTo orcid:OWNER-ORCID .
}

sub:pubinfo {
  this: dct:created "TIMESTAMP"^^xsd:dateTime ;
    rdfs:label "Agent Display Name" ;
    dct:creator sub:agent-name ;
    dct:license <https://creativecommons.org/licenses/by/4.0/> ;
    npx:hasNanopubType npx:declaredBy ;
    npx:introduces sub:agent-name .

  orcid:OWNER-ORCID foaf:name "Owner Name" .
}
```

### Sign and publish the introduction

Sign the introduction with the **agent's own key** (not the owner's key), and name the agent itself as the signer by passing its **temporary sub-IRI** to `-s`:

```bash
java -jar "$JAR" udtime -o tmp/<agent>-intro-dated.trig tmp/<agent>-intro.trig
java -jar "$JAR" sign -k ~/.nanopub/<agent>_id_rsa \
  -s http://purl.org/nanopub/temp/np001/<agent-name> \
  -o tmp/<agent>-intro-signed.trig tmp/<agent>-intro-dated.trig
java -jar "$JAR" publish tmp/<agent>-intro-signed.trig
```

(`udtime` refreshes the timestamp before signing; see step 4.)

The signer IRI goes through the same temp-URI replacement as the rest of the nanopub, so `npx:signedBy` comes out as the agent's own trusty sub-IRI (`sub:<agent-name>`, i.e. `<trusty-uri>/<agent-name>`): the introduction is **self-signed** by the very agent it introduces, and `check -v` lists that IRI under CREATORS. This needs **nanopub-java ≥ 1.92.0** — earlier versions added the signer statement after the replacement pass, so `npx:signedBy` kept the raw `http://purl.org/nanopub/temp/...` IRI and `check -v` reported "The signer is not a creator".

Without `-s`, `sign` falls back to the `orcid_id` in `~/.nanopub/profile.yaml`, which attributes the introduction to the **owner's ORCID** while it is signed with the agent's key. That is a legitimate alternative — just choose it deliberately rather than by omission.

After publishing, note the trusty URI — the agent's IRI becomes `<trusty-uri>/<agent-name>` (e.g. `https://w3id.org/np/RAxxxxx/agent-name`). Use this IRI as `dct:creator` and for `-s` when signing/retracting nanopubs with this agent.

### Using the agent identity

When creating nanopubs as this agent, sign with `-k` and pass the published agent IRI to `-s`, so that `npx:signedBy` matches the key that signed and the agent IRI used as `dct:creator`:

```bash
java -jar "$JAR" udtime -o tmp/<name>-dated.trig tmp/<name>.trig
java -jar "$JAR" sign -k ~/.nanopub/<agent>_id_rsa -s <agent-IRI> -o tmp/<name>-signed.trig tmp/<name>-dated.trig
```

(Here the agent already exists, so `-s` takes its full trusty IRI; the temp sub-IRI form above is only for the introduction that mints it.)

When retracting, specify the agent as signer:

```bash
java -jar "$JAR" retract -i <nanopub-uri> -k ~/.nanopub/<agent>_id_rsa -s <agent-IRI> -p
```

## Nanopublication Structure

Every nanopub (`.trig` file) contains four named graphs:

1. **Head** — links to the other three graphs
2. **Assertion** — the semantic claims (domain-specific RDF triples)
3. **Provenance** — attribution and source references (e.g. `prov:wasAttributedTo`, `prov:wasDerivedFrom`)
4. **PublicationInfo** — metadata (creator, timestamp, license), and RSA signature (in signed versions)

**Allowed URI schemes (nanopub-java ≥ 1.93.0).** Nanopubs are no longer http(s)-only. `org.nanopub.UriSchemes` states the policy by position, and `check` enforces it:

- **Subjects and objects**: `http`, `https`, plus `ipfs:`, `ipns:` (content-addressed data) and `did:`, `at:` (decentralized identifiers).
- **Predicates**: `http(s)` only — a CID or DID as a predicate is meaningless.
- **The nanopub's own URI and its four graph URIs**: `http(s)` only, because the trusty URI scheme assumes it. This was previously only implied by the blanket check and is now checked explicitly.

Scheme matching follows RFC 3986 and is case-insensitive, so lookalikes such as `didsomething://` are not mistaken for a DID. Use `UriSchemes` rather than an ad-hoc `matches("https?://.+")` test when writing downstream tooling. On **older jars** every non-http(s) URI is rejected outright, and Nanodash renders such IRIs as plain text unless the instance carries the non-http(s) link support (knowledgepixels/nanodash#655, still on a branch as of 2026-08-28) — so a nanopub using them validates but is not yet clickable everywhere.

## Workflow

### 1. Determine the action

The user may want to:
- **Create** a new nanopub from RDF content, a claim, a shape, or other structured content
- **Fetch/inspect** an existing nanopub by URL or trusty ID
- **Query** nanopubs via Nanopub Query (the grlc-based SPARQL query API)
- **Supersede** an existing nanopub with updated content
- **Retract** a published nanopub

If the argument is `$ARGUMENTS`, use that as the starting point.

#### Fetching an existing nanopub

Fetch via HTTP GET with `Accept: application/trig`:

```bash
curl -s -L -H "Accept: application/trig" "<nanopub-url>"
```

Display the nanopub URI, full TriG content, and a summary of the named graphs.

#### Querying nanopubs via Nanopub Query

Nanopub Query is a grlc-based API that exposes published SPARQL query templates as REST endpoints. The base instance is at `https://query.knowledgepixels.com/`.

**Discovering available queries:**

To list all available queries at the current point in time, use the `get-queries` meta-query:

```bash
curl -s "https://query.knowledgepixels.com/api/RAQqjXQYlxYQeI4Y3UQy9OrD5Jx1E3PJ8KwKKQlWbiYSw/get-queries"
```

This returns all published query templates and can be used as a starting point to find queries relevant to a given task.

**Downloading all query templates locally:**

Run the [download script](scripts/download-queries.sh) to fetch all query template nanopublications as individual TriG files into the [queries/](queries/) folder:

```bash
bash <skill-dir>/scripts/download-queries.sh
```

This is useful for browsing, searching, or analyzing the full set of available queries offline. Files are named `<trusty-id>_<label>.trig`. Re-running the script skips already-downloaded files, renames a file whose label has since changed, and removes a local file only once the nanopub is confirmed superseded, invalidated or retracted (see [README](README.md#keeping-the-mirrors-in-sync)).

**Downloading all assertion templates locally:**

Similarly, run the [assertion template download script](scripts/download-assertion-templates.sh) to fetch all assertion template nanopublications into the [assertion-templates/](assertion-templates/) folder:

```bash
bash <skill-dir>/scripts/download-assertion-templates.sh
```

Assertion templates define the structure for creating nanopubs of a specific type (e.g. expressing a claim, defining a class, declaring event participation). They can be listed via the API:

```bash
curl -s "https://query.knowledgepixels.com/api/RA1RlUGUZ1cUJYzT00k2PaX-nHgpczcJiFjVSzxMtXVTA/get-assertion-templates"
```

(Sibling queries: `RAd49_ERRKQxWqrXZ0Gdy9cluP9H8vbCTtW5Un4yKBVqw/get-provenance-templates` and `RAi5QKbupXbqI0JGyHJBAZVB3MYfG3PkiPyJrI13XEQ8s/get-pubinfo-templates`. These read the label off the typed template node, so they cover both template identity shapes below, and they list only the current governed winner per template, not every version. All three require that node to carry at least one `nt:hasStatement` (2026-10-23 versions, superseding `RAi6EPio…`/`RA4ynLpm…`/`RAxzYV8P…`): nanopub-query infers the nanopub type from an assertion type triple, so a **maintained-resource declaration of a template's version-independent IRI**, a preset assignment or an FDO/SHACL profile that merely claims the type would otherwise be listed as a template and then fail to load — `MalformedTemplateException: Embedded template node must be in the nanopub's namespace`, 77 assertion + 1 provenance + 1 pubinfo rows network-wide. Nanodash points at the new versions from nanodash#826 on.)

**Template shapes (legacy vs embedded identity):** A template nanopub comes in two shapes:

- **Legacy**: the template node is the **assertion graph URI** (`sub:assertion a nt:AssertionTemplate ; …`) and the template is externally referenced by the **nanopub URI**. Still valid indefinitely.
- **Embedded identity** (preferred for new templates): the template node is a regular embedded IRI with any local name (`sub:my-template a nt:AssertionTemplate ; …`), declared **`npx:embeds sub:my-template`** in pubinfo — the embeds triple is required (type inference, listings, and governed resolution all key on it). External references (`nt:wasCreatedFromTemplate`, `template=` publish URLs) then carry the embedded IRI, not the nanopub URI. Optionally the node declares the template's **version-independent IRI** (`dct:isVersionOf <template>`, with `npx:introduces <template>` in pubinfo — same rules as for views: use the original full URI on later versions) and **`gen:governedBy <space>`** (see space-governed definition versions below). Same pattern applies to `nt:ProvenanceTemplate` / `nt:PubinfoTemplate`. Re-deriving a later version from a published one, keep that full URI rather than turning it back into a local `sub:` name: a later version with a local name mints a fresh identity that no space maintains, and with Nanodash up to 5.15.0 every nanopub created from such a governed template stays pinned to it (this happened to the view template `RApNBmFs…` on 2026-09-09).
- A **half-way** mix is legitimate and safe for consumers with older parsers: legacy node + version-independent IRI + `gen:governedBy` + `npx:embeds` pointing at the assertion URI — the template becomes governed without changing its identity.
- **Naming the two IRIs (convention since 2026-10-23).** The embedded, version-specific node is `sub:templateVersion` (`sub:viewVersion` for views) and the version-independent IRI carries the plain descriptive name (`<np>/template`, `<np>/my-header-view`). Until then it was the other way round — `<np>/template` for the version and `<np>/templateKind`, `<np>/…-view-kind` for the identity — and those ~700 minted IRIs stay as they are: nothing reads the suffix (identity comes from `npx:embeds` vs `npx:introduces`, and the resolver matches predicates only), so a mixed `…/templateVersion dct:isVersionOf …/templateKind` is normal and expected. In prose say "template" and "template version", not "kind"; the word survives only as the `kind=` wire parameter of `get-latest-governed-version`, in query names such as `get-template-kind-version-history`, and inside already-minted IRIs.

The current template-creation meta-template is `RAgeON_vGgJCt5E4DPMi0eOPaGwNv9tbfFTRZtBwdQL0w` ("Defining an assertion template (new version)", 2026-10-23, superseding `RATjy8gO…` → `RAr1Pklx…` → `RAYE43H5…` → `RASuN2BX…` → `RAWwJ-Tz…`); prefer replicating its statement shapes when hand-authoring a template. Its own node is `RATjy8gO…/templateVersion`: the two 2026-10-23 versions default the local-name field to `templateVersion` and apply that convention to themselves. The 2026-10-19 version adds `nt:NewUriPlaceholder` to the `sub:placeholdertype` choices and drops `nt:AdvancedStatement` from the `dct:isVersionOf` + `gen:governedBy` group (`sub:stA021`), so a template's version-independent IRI and governing space are now offered in the ordinary form rather than behind "advanced". **`nt:DatePlaceholder` is not among its placeholder-type choices yet** (see the date-placeholder note under *Important Notes*): such a field has to be hand-authored, and a template built in the Nanodash form cannot declare one. The two checker scripts here accept both new types. Its own identity node is `sub:template` while the placeholder for the template being created is `sub:newtemplate` — keep those two roles on distinct IRIs when a template's form creates another template, otherwise labels and descriptions of the two roles merge ambiguously on one node. **List every statement on the template node, members of grouped statements included** (`sub:template nt:hasStatement sub:st50, sub:st51, sub:st52, …` next to `sub:st50 nt:hasStatement sub:st51, …`). The meta-template only binds statements linked from the template node, so a member reachable only through its group leaves its own triples, and its placeholders' types and labels, unmatched. The template still works in Nanodash, which drops the redundant top-level links of grouped members, but it shows as non-compliant: the header-view template had 63 unmatched triples for this reason until 2026-09-24. **The provenance and pubinfo meta-templates** are `RA-yPZEYODCS39dWOWm7NA_ClOGFHzPi8iYhLzoZf19GI` ("Defining a provenance template") and `RA4o9JqSxNO2Z47itbAcxvpVfdR97t_7usxmdR90URXQs` ("Defining a publication info template"), both 2026-10-23 and both with their own node at `…/templateVersion`. **They are assertion templates**: a nanopub that *defines* a provenance or pubinfo template names them in `nt:wasCreatedFromTemplate`, and no nanopub names them in `nt:wasCreatedFromProvenanceTemplate` or `nt:wasCreatedFromPubinfoTemplate` — those name the templates its own provenance and pubinfo follow (defaults in the pubinfo comments of step 3), whatever the assertion is about, a new template included. Until 2026-10-23 they lagged behind the assertion meta-template (nanodash#787): they defined the template on `nt:ASSERTION`, i.e. the created nanopub's assertion URI, and offered no `dct:isVersionOf`, `gen:governedBy`, `dct:description` or language-tagged placeholders. They now mint an embedded node (defaulting to `templateVersion`) and carry the same identity, governance, description and placeholder-type statements as the assertion meta-template. **Nanodash does not yet act on them:** the publish form loads the provenance template and the fixed pubinfo templates through `TemplateContext` → `TemplateData.getTemplate(id)`, which resolves no version at all — neither governed nor `npx:supersedes` (the standing TODO at `PublishForm.java:293`). So a governed prov or pubinfo template stayed pinned until those two call sites went through a resolver — fixed in nanodash#826 (merged 2026-10-23) with `TemplateData.getGovernedTemplateId`, which floats a reference only when it declares both `dct:isVersionOf` and `gen:governedBy` and leaves every other one untouched, not even following `npx:supersedes`, so old and new instances agree during a rollout; the fill paths that reproduce an existing nanopub stay pinned on purpose. **All three meta-templates are themselves governed by `https://w3id.org/spaces/knowledgepixels/nanodash`** since 2026-10-23, each with a version-independent IRI at `<np>/template` (`RAgeON_v…`, `RA-yPZEY…`, `RA4o9JqS…`) listed as a maintained resource of that space: any of its members can publish the next version without the original signing key. That space rather than `knowledgepixels` or `nanopub`, because a meta-template's content tracks what Nanodash's template engine parses.

**A resource the template marks `nt:IntroducedResource` or `nt:EmbeddedResource` must not be a fixed foreign IRI.** Since 2026-10-19 (nanodash#749, builds newer than 5.19.1) `Template.getStatementErrors()` reports — and the publish form refuses — such a resource when it is neither a placeholder, nor an `nt:LocalResource`, nor an IRI carrying the `~~ARTIFACTCODE~~` marker (two tildes in the template; Nanodash normalizes it to `~~~ARTIFACTCODE~~~` when filling): every nanopub made from the template would otherwise declare the *same* resource as its own, while display and supersede take a resource to be introduced only once. Reported once per IRI, at the first statement it appears in, in subject, predicate or object position alike.

**Downloading all resource views locally:**

Run the [resource view download script](scripts/download-resource-views.sh) to fetch all resource view nanopublications into the [resource-views/](resource-views/) folder:

```bash
bash <skill-dir>/scripts/download-resource-views.sh
```

Resource views define how data is displayed on resource pages (user/space/maintained resource pages). They specify a query, view type (tabular, list, nanopub set, etc.), and optional action templates. When creating a new resource view, prefix its `dct:title` with a thematically matching emoji (e.g. "📢 My posts", "📚 My Papers", "🎤 Presentations"). Every resource view **must** include `gen:appliesToInstancesOf` with one or more of `gen:IndividualAgent`, `gen:Space`, or `gen:MaintainedResource` to specify which types of resource pages the view should appear on. If no specific type applies, use `gen:MaintainedResource` (and possibly `gen:Space`). They can be listed via the API:

```bash
curl -s "https://query.knowledgepixels.com/api/RAlUUQZdB79bh2lHZdoC21crPDV1SdR9k6ilkGrlRKm94/get-all-resource-views"
```

(`RAlUUQZd…` supersedes `RAcyg9La…`, which was pinned to `nt:wasCreatedFromTemplate` of the February 2026 view template and therefore listed **no** view made from the current generic template — including the docs views — and `download-resource-views.sh` used to prune every local file absent from this listing, which is why it now deletes only nanopubs it can confirm are superseded, invalidated or retracted. The new version keys on the nanopub type `gen:ResourceView`; verified 2026-09-15: 397 rows, none invalidated by its own key.)

The current view-creation template is `RAUjRuAqit4GDeQ71wPBAobvYeh09iSCn4L2p0EANmj_M` ("Declaring a resource view", 2026-12-09, in [assertion-templates/](assertion-templates/)); prefer replicating its statement shapes when hand-authoring a view. It has embedded identity, so reference it as `https://w3id.org/np/RAUjRuAq…/templateVersion`, and it is space-governed: version-independent IRI `https://w3id.org/np/RAnMcenHc46myXb_Yp-dPu62pywUIsqYJ5oJvSgV38XiQ/templateKind`, governed by `https://w3id.org/spaces/knowledgepixels/nanodash`, so any member of that space can publish its next version without `npx:supersedes` (resolve the current one with `get-latest-governed-version`). It is the **single** template for resource views since 2026-09-08: it carries `gen:governedBy` as an optional statement (so it covers space-governed views, see below), the full view-type list, and the three optional fill-query statements (see "Fill queries" under view actions). Since 2026-09-24 it also has an optional query-form statement and an optional `dct:description` statement (see "Query-form views" below), since 2026-10-19 `gen:NetworkView` among the view types (see "Network views" below), since 2026-10-23 a `viewVersion` default on the view's ID-suffix field and relabelled identity fields, since 2026-12-09 `gen:MapView` among the view types (pins on a map, nanodash 5.26.0; contract in [nanodash `docs/map-views.md`](https://github.com/knowledgepixels/nanodash/blob/master/docs/map-views.md)), and its guided choices (query, fill query, action template, visibility role, governing space) are also external URI placeholders, so the form no longer offers to mint a typed name locally. Its action group's target field, part field, query mapping **and `gen:isVisibleTo`** are optional statements — omit a triple when it does not apply; do not write the literal `"void"` (older views carry it, Nanodash still reads it as "absent", and a supersede through the form round-trips it verbatim unless the row is cleared). **History, for reading older views' `nt:wasCreatedFromTemplate`:** two chains existed until 2026-09-08 — the plain one (`RARLsTlq…` → `RA8_hijw…` → `RA7j_m2ml…` → `RAJ2Ssnt…` → `RA4QvSuNS…`, ~200 live views) and the governed-by variant (`RAr1Krh9…` → `RA7FuFF5…` → `RAK4W3mf…`, ~27). They are signed with different keys, so they could not be merged by `npx:supersedes`; the governed-by one became the generic template (it consumes every view the plain one does), and the plain head is now `RAXFrtnNYw2ns09arwNhIpA87WP3aNO2AIIckhjydKJGI` ("Declaring a resource view (deprecated)", `nt:UnlistedTemplate`): `template-version=latest` on the ~200 views made from that chain still resolves to it, so they remain updatable, but it is no longer offered for new views (`TemplateData.refreshTemplates` skips unlisted templates). `RAZqKZpa…` ("experimental") is unlisted likewise. Two heads still appear in the list and predate both chains: `RARLsTlq…` (Feb 2026, ~124 live views) and `RAtgc4BB…` ("with alternative viewType choices"); they are signed with Ashley Caselli's key, so only she can unlist them. The generic head itself is a fork collapse: two agents superseded `RAK4W3mf…` independently twenty minutes apart, and `RAfa1tHt…` supersedes both heads. It forked again on 2026-09-09, after `RAnMcenH…` had moved it to embedded identity: `RAeaavfb…` (Ashley Caselli, adds `ThreadView`, the governed winner of the maintained IRI) and `RApNBmFs…` (makes the action template optional, but declared `dct:isVersionOf sub:templateKind` and so minted a new version-independent IRI that no space maintains). `RA95oARE…` (2026-09-24) merged both and returned to the original IRI; `RAJfQoTn…` supersedes it, and `RAgMavFN…` (2026-10-19) supersedes that, adding `gen:NetworkView` to the view-type choices; `RApfaGkX…` and then `RALLhFXr…` (both 2026-10-23) add the `viewVersion` naming convention, and `RAUjRuAq…` (2026-12-09) supersedes `RALLhFXr…`, adding `gen:MapView`. Nanodash up to 5.15.0 keeps the 16 views created from `RApNBmFs…/template` on that version; from the next release on (nanodash#732), they follow its supersedes chain to the current head (see the notes under space-governed definition versions). **Before superseding any shared template, resolve the head with `get-latest-version-of-np` and check nobody else is mid-edit on the same chain.** Do not add `nt:hasDatatype xsd:integer` to `pageSize`: `ValueFiller` matches literal datatypes strictly, so the typed placeholder would reject the plain `"10"` every version has produced.

**Checking a nanopub against its templates and against the network:**

Two commands of the nanopub CLI do these checks, and two helper scripts remain for templates. All of them take TriG files, signed or unsigned, and fetch whatever they need from the network, so they work **before** publishing:

```bash
java -jar "$JAR" check-template [-v] [-t <template.trig>] <file.trig> [...]   # a nanopub vs. the templates it names, in all three graphs
java -jar "$JAR" check --network <file.trig> [...]                             # the plain check, plus the checks against other nanopubs
python3 <skill-dir>/scripts/show-template.py <artifact-code>                  # a template's statements, author-friendly
python3 <skill-dir>/scripts/check-template-conformance.py <template.trig>     # a template vs. the current meta-template
```

Both commands need **nanopub-java ≥ 1.98.1** (step 4 downloads the latest release, so `$JAR` is set as described there). `check-template` came with 1.97.0 and `check --network` with 1.98.0, but up to 1.98.0 neither can fetch a template that is named by its node (`…/RA…/templateVersion` or `…/RA…/template`), which is how every nanopub made from the current view template names it: `check-template` then reports `The assertion template <…> cannot be used: java.lang.IllegalArgumentException: Not a well-formed trusty URI`, and `check --network` only notes that the template "could not be retrieved, so its kind is not checked". Until 2026-11-26 four Python scripts did these checks (`check-nanopub-conformance.py`, `supersede_check.py`, `template_links_check.py`, `governance_check.py`); they are gone, and with them the `TPL_CACHE`, `TEST_REGISTRY`, `SPACES_REPOS` and `SKIP_…` variables.

`show-template.py` takes a published template's artifact code (`RAxxx…`, not a URI) and prints one line per statement with the placeholder types, their labels, and an `OPT` marker — the quickest way to see what a template expects before hand-authoring against it. It handles provenance and pubinfo templates as well as assertion templates. Both it and `check-template-conformance.py` find the assertion graph through the head graph, so they also read old `http://purl.org/np/…` templates, whose graph IRIs end in `#assertion` (before 2026-09-24 both failed on those).

**`check-template`** reads the template links in pubinfo (`nt:wasCreatedFromTemplate`, `nt:wasCreatedFromProvenanceTemplate`, `nt:wasCreatedFromPubinfoTemplate`), fetches each template at exactly the version named, and matches the triples of each graph against that template's statements — grouped, optional and repeatable statements included, in the order in which Nanodash fills a form from a nanopub. It is the same code (`org.nanopub.templates` in nanopub-java) that Nanodash runs, from 5.23.1 and for its log only, on every nanopub its publish form makes. For each nanopub it prints `COMPLIES: <uri>` or `DOES NOT COMPLY: <uri>`, then one line per finding, and a summary at the end; `-v` also lists the templates checked against:

```
COMPLIES: https://w3id.org/np/RA0PvhAD94Y9C88bPmOg-u_eFQ7IpifxNDeLPu0r2I0IE
  assertion template: https://w3id.org/np/RALLhFXriQjVFESflcok4WIpBW5W0Zh9horxrvcACD1Mw/templateVersion
  provenance template: https://w3id.org/np/RA7lSq6MuK_TIC6JMSHvLtee3lpLoZDOqLJCLXevnrPoU
  pubinfo template: https://w3id.org/np/RACJ58Gvyn91LqCKIO9zu1eijDQIeEff28iyDrJgjSJF8
  pubinfo template: https://w3id.org/np/RAoTD7udB2KtUuOuAe74tJi1t3VzK0DyWS7rYVAq1GRvw
  pubinfo template: https://w3id.org/np/RAukAcWHRDlkqxk7H2XNSegc1WnHI569INvNr-xdptDGI
Summary: 1 checked; 1 comply; 0 do not comply
```

- `- ERROR: …` — the nanopub does not comply, and the exit code is 1 (also when a file cannot be read): a statement that is not optional has no triple (`Nothing matches the statement st31 (?view … ?queryField) of the assertion template`); a triple of the assertion or the provenance belongs to no statement — what Nanodash shows as "unmatched statements" — where the message adds why the nearest statement did not take it (`… it does not fit the statement st11 because: … is not among the values to choose from`); a value breaks a constraint of its placeholder (`The value of 'number of elements/rows per page' is of type xsd:integer instead of xsd:string`); a template cannot be fetched, or is a template for another graph; a type the assertion template sets is missing.
- `- WARNING: …` — the nanopub still complies: a pubinfo triple that no pubinfo template has a statement for (the `rdfs:label` on `this:`, typically); a graph for which no template is named, which is then not checked; a resource the template calls introduced or embedded that pubinfo does not declare with `npx:introduces` or `npx:embeds`; a local name the nanopub keeps for one of its own parts (`assertion`, `provenance`, `pubinfo`, `Head`, `sig`) used as a value.

Three things it checks that the script it replaced did not:

- **Provenance and pubinfo, each against its own templates.** Name a provenance or pubinfo template only when its statements are there. Two errors that hand-authored files often have: a link to "Supersedes previous version" (`RAoTD7ud…`) on a first version, which has no `npx:supersedes` (`Nothing matches the statement st1 (nt:NANOPUB <http://purl.org/nanopub/x/supersedes> ?np) of the publication info template`; 41 of the 530 mirrored views on 2026-11-26), and a `prov:wasDerivedFrom` triple under "Attributed to myself/others", which has no statement for it.
- **Template nanopubs.** The grouped, role-restricted statements of the meta-templates are matched like any others, so a template is checked with the same command against the meta-template version it names. 595 of the 636 templates in [assertion-templates/](assertion-templates/) complied on 2026-11-26.
- **The exact template version named**, never a later one. A nanopub made from an older version of a template is checked against that version.

To check against a template that is signed but **not yet published**, give its file with `-t` (several times for several templates); nothing has to be copied into a cache:

```bash
java -jar "$JAR" check-template -t tmp/<template>-signed.trig tmp/<name>-signed.trig
```

On 2026-11-26, 436 of the 530 views in [resource-views/](resource-views/) complied, and on 2026-11-19, 378 of 380 nanopubs made with Nanodash's form. So when a hand-authored file does not comply, the file is the first suspect. If you still believe it is correct, run the command on a **published, working** nanopub of the same shape from another space before changing your own file — that is what tells a checker bug from a data bug.

**`check --network`** (or `-n`) runs the plain `check` and then compares each nanopub with what is on the network. A nanopub without findings gets no extra line. One with an error gets `CHECK AGAINST THE NETWORK FAILED: <uri>`, the summary line gains `; N failed the check against the network`, and the exit code is 1:

```
CHECK AGAINST THE NETWORK FAILED: https://w3id.org/np/RALeYg8FepF17V6jWDf-_M6uaP2kJtGPCscqJWuCKzBmo
- ERROR: The superseded nanopublication <https://w3id.org/np/RAd9qQWORQ8lZgMCru0DpCv85BYP1RgG0IXzV9zd8dyh8> introduces <https://w3id.org/np/RAd9qQWORQ8lZgMCru0DpCv85BYP1RgG0IXzV9zd8dyh8/space-preset-assignments-view-kind>, and this version introduces <https://w3id.org/np/RALeYg8FepF17V6jWDf-_M6uaP2kJtGPCscqJWuCKzBmo/space-preset-assignments-view-kind> instead, which is another resource. A new version keeps the IRI of what it introduces: write the earlier IRI in full, in the assertion and with npx:introduces
Summary: 1 trusty with signature; 1 nanopub with issues; 1 failed the check against the network
```

The errors:

- **A re-minted IRI** (above): an IRI the superseded version introduces is gone, and this one introduces a new IRI under its own URI instead — the `sub:` mistake described under *Introduced vs embedded resources*.
- **A template link of the wrong kind:** `The link to the provenance template names <…>, which is a template for the assertion`. `nt:wasCreatedFromTemplate` must name an assertion template, `nt:wasCreatedFromProvenanceTemplate` a provenance template and `nt:wasCreatedFromPubinfoTemplate` publication info templates; what gets named instead is typically one of the assertion templates that *make* provenance or pubinfo templates (see the warning under the meta-templates above). Since nanodash#909 Nanodash passes over a link of the wrong kind, so a form filled from such a nanopub falls back to generic templates; before that, it showed the whole template-making forms in the provenance and pubinfo sections. In November 2026 the five templates of `spaces/mvikg` (and 59 data nanopubs made from them, since superseded) carried exactly that mistake.
- **A new version signed with another key** than the nanopub it supersedes, while no space governs it: `npx:supersedes` has an effect only between nanopubs signed with the same key, so such a version does not take the place of the earlier one. None of the earlier scripts checked this.

Lines under `Notes from the check against the network: <uri>` never fail a check:

- An introduced IRI that is simply gone, which is fine when deliberate (moved to `npx:embeds`, or the resource dropped); a re-minted grlc query, which is version-specific by design and belongs under `npx:embeds`; a nanopub that introduces its own assertion, as templates in the old shape do.
- A missing provenance or pubinfo template link.
- **Governance without effect**, for every space-governed definition (a node declaring `gen:governedBy`): the space does not maintain its version-independent IRI (the note names any other space that does); the IRI is minted by this unpublished nanopub itself, which the space can only maintain after publishing; the IRI differs from that of the version it supersedes, which is a re-minted identity (see the governance notes under *Space-governed definition versions*); the node is not declared with `npx:embeds`, so Nanodash ignores its `gen:governedBy`; or it has no `dct:isVersionOf`. These stay notes because a governed version legitimately waits for an admin to list it as a maintained resource, for instance when a member or a bot published it.
- Anything that could not be checked: a superseded nanopub or a template that could not be fetched, no query instance answering for the governance lookup, and the key of a nanopub that is not signed yet.

**Where it looks.** Nanopubs and templates are fetched from the registries of the **live** network, and the governance lookup goes to the live query instances. For a test round, add the test registry, or a version whose predecessor exists only on the test server gets the note `The superseded nanopublication <…> could not be retrieved, so this version is not checked against it` (verified 2026-11-26; with the two registries below, that same version is checked):

```bash
NANOPUB_REGISTRY_INSTANCES="https://registry.knowledgepixels.com/ https://test.registry.knowledgepixels.com/" \
  java -jar "$JAR" check --network tmp/<name>-signed.trig
```

The variable takes a space-separated list and replaces the registries the CLI would discover; it serves `check-template` and `fill` in the same way. `NANOPUB_QUERY_INSTANCES` does the same for the query instances.

**`check-template-conformance.py`** is for templates only and asks another question than `check-template` does: whether the assertion fits the **current** meta-templates as Nanodash reads them, whatever meta-template version the template itself names. An assertion template is checked against "Defining an assertion template", a provenance or pubinfo template against "Defining a provenance template" or "Defining a publication info template". Those two lack several statements of the assertion meta-template, so the script reports the following on a provenance or pubinfo template, and the summary line names the kind:
- `nt:hasTag`, `nt:hasTargetNanopubType`, `nt:hasNanopubLabelPattern`, `nt:hasDefaultProvenance`, `nt:hasRequiredPubinfoElement`, `nt:hasTargetNamespace`, `nt:AdvancedStatement`, role-direction pins, and labels on default values;
- `nt:TransientTemplate` on a provenance template; it is offered only for pubinfo templates.

On the other hand, a grouped statement's members need not be listed on the template node there. A statement that neither the template node nor a group links to still matches the meta-template, but gets a note, because Nanodash never reads it. All 68 provenance and pubinfo templates listed on the network matched in full on 2026-11-17. The script looks at the assertion only and at nothing on the network (until 2026-11-26 it also ran the three network scripts).

Run **both** on a template you edit. On the 636 mirrored templates they agreed on 522 (2026-11-26): 85 older templates fit the meta-template version they name but not the current one, which only the script shows, and 29 pass the script and fail the command, mostly on provenance or pubinfo, which the script does not look at. The script also lets `nt:DatePlaceholder` through, which Nanodash supports but the meta-template does not yet offer among its placeholder types, while the command reports it as a value that is not among the choices. When changing templates in bulk, compare the *before* and *after* results for each template, so that problems the published version already had are not taken for new ones.

**For generated batches, these commands are the publish-time lint.** A generator that emits nanopubs from a template gets its shape check for free — data source, sample size and result statements that the template requires are reported when missing — so run `check --network` and `check-template` over every signed file before `publish`, and again over the files re-signed for the live network after a test round (step 7). Both take any number of files in one call, which saves a JVM start per file, and both end with exit code 1 if any file has an error. A generator that publishes new versions also has to carry each record's introduced IRI forward, which is what the re-mint error catches. What a template cannot express — numbers in labels agreeing with the structured values, cited identifiers resolving — is the project's own check, run next to these, not instead of them.


**View layout properties:** A view can declare `gen:hasDisplayWidth` with one of `gen:ColumnWidth01of12` … `gen:ColumnWidth12of12` (e.g. `gen:ColumnWidth06of12` renders the view half-width; omitted means full width), `gen:hasPageSize` (an integer literal; `"0"` means everything on one page — Nanodash treats any value below 1 as unlimited, and then also hides the filter box, which only appears when rows spill over a page), and `gen:hasStructuralPosition` (a sort-key string such as `"5.5.spaceRoles"` that orders views on the page). The same predicates can be set on a `gen:ViewDisplay` to override the view's own values for one specific resource. A view can also carry `dct:description`, an explaining paragraph Nanodash shows below its title — since 2026-09-24 for **every** view type, not only header views (nanodash#735), and a `gen:ViewDisplay` can override it with a `dct:description` of its own. The three display templates gained that optional statement the same day: **space** `RAj1MQhF9aN1J_B_wwIxmxx60BCLGVvATKATlpODOIw6M`, **resource** `RAHkdS3sPYCTC1Gal4AleU3gMeq4TN5rITqzDpZxdo7YE`, **parts** `RAnxyaWo1H62Wrr_Gp6mrWNui5TJzVrswXG5l3Pz1pWEI` (superseding `RANhRexJ…`, `RAmSrA_I…`, `RAUo83c7…`). The parts template has since moved on to `RATTw8C4_w7jHRb2xh_DvJcmkFTJVbFlRdNf0Uzw-5w3o` (2026-11-18, via `RAdlTQLK…`), which adds the optional `gen:hasPartDefinitionTier` (see *Who defines a part* below). Older Nanodash instances ignore the extra triple. **Leave that description out by default — most views should carry none.** It is interface text rendered under the title on every page load, not documentation, and on a view whose title and column headers already say what it shows it is pure clutter: a reader who can see a `claim` column next to `supporting` and `opposing` does not need a sentence saying so. Of 413 live views in September 2026 only 18 carried one, and the ones that read well are a single line (the home page's header views run 50–100 characters). Reserve it for the cases where the purpose genuinely is not evident from the title — a header view introducing a section, or a table whose rows need a caveat a reader could not infer — and then keep it to one line. Before #735 a description was invisible on every type but a header view, so a few grew to 300–400 characters of notes-to-self — all of which now show in full. Notes about how a view works belong in `skos:changeNote` or in the repository docs, not here.

**Putting a view on a page: view displays.** `gen:appliesToInstancesOf` only says where a view *may* appear. It shows on a page only once a `gen:ViewDisplay` attaches it there (or a preset does), published by an admin or maintainer of the page's space or resource (see the authority model below), with one of the display templates above. Four rules, each learned from a page that did not show what was expected:

- **`gen:isDisplayOfView` names the view's version node**, the IRI the view nanopub declares with `npx:embeds`: `<np>/viewVersion` under the 2026-10-23 naming, `<np>/my-view` in older views. Nanodash floats from there to the latest, or governed, version. It must not be the version-independent IRI the view `npx:introduces`, which under the new naming is `<np>/my-view`, the very shape that names the version node in older views, so copying from an older display picks the wrong node. Displays that named it never rendered: 2026-11-06 on `spaces/fair`, and all 11 scripted displays on `spaces/mvikg/r/kg` on 2026-11-09. Nanodash logged `Not a proper resource view nanopub` and `View not found`, while the display listing still marked the row as displayed. The tell is that its title and position are empty there, so check after publishing that the listing shows the view's title.
- **The newest display of a view wins**, per version-independent view IRI and whichever admin or maintainer signed it (the latest-wins rule of the authority model below). So you can re-place a view another admin attached, with a structural position or width of your own, or take it off the page with a `gen:DeactivatedViewDisplay`, without their key and without a retraction. On 2026-12-14, a display with `gen:hasStructuralPosition "3.3.maintainedTemplates"` moved another admin's 🧩 Maintained templates up beside ℹ️ Info (`"3.2.info"`, both half width) on `spaces/nps4nps`.
- **Deactivate the exact IRI the old display names.** The page goes by the version-independent IRI, so a deactivation naming any version of the view hides it. The display listing (`list-view-displays`, `RAWN61my…`) matches a deactivation only on the exact `gen:isDisplayOfView` IRI, and otherwise keeps showing the old row, at the latest version, as displayed.
- **Moving a view to another space takes its part views along.** The move itself is an activated display on the new page and a deactivated one on the old. The view's rows then link to part pages whose context is the *new* space, and a part page shows only the views its context space displays for its parts; Explore forwards to it only then (see *Who defines a part* below). So give the new space the part-view displays too, as copies of the old space's with their `gen:hasPartDefinitionTier`, or its links land on a bare Explore page. The old space keeps its own while its other views link to those pages. The views stay governed by the old space unless a new version names another. The natural-product tables moved this way from `spaces/biodiversity` to `spaces/nps4nps` on 2026-12-14.

**An empty view still shows its empty note, and that cannot be declared away.** A view whose query returns no rows renders its title and a "(nothing found)" line. Since 2026-10-20 (nanodash#819) a display *can* leave the page altogether when its result is empty — but that flag (`hideWhenEmpty`) is set in Java, on Nanodash's own built-in displays, where four such notes used to be the whole Explore page of a plain term; there is **no vocabulary term for it**, so a published view or `gen:ViewDisplay` cannot ask for it. Plan a view's query to say something in the empty case, or accept the note. (The same change gave a plain term a single Explore page instead of Content/Explore tabs — an old `?tab=explore` link lands on it and canonicalises to the tab-less URL — while nanopub pages keep both tabs.)

**Structural position format** (`gen:hasStructuralPosition`, [details in nanodash `docs/structural-position.md`](https://github.com/knowledgepixels/nanodash/blob/master/docs/structural-position.md)): a string literal of the **strict** form `<section>.<sub>.<label>`, regex `[1-9]\.[1-9]\.[a-zA-Z0-9._-]+`. The first digit (`<section>`) is the page section and is the **grouping key** — views sharing it render in one horizontal stripe. The second digit (`<sub>`) orders within the section. `<label>` is a free identifier that may contain letters, digits, hyphens, underscores, **and dots** (so siblings like `4.5.concepts.1` / `4.5.concepts.2` stay adjacent). Ordering is plain lexicographic over the whole string, so keep both leading components single digits (`1`–`9`, never `0`); zero-pad numeric label tails if exact numeric order across 10+ siblings matters. Section digits map to: 1 preamble, 2 header, **3 intro, 4 primary, 5 secondary, 6 tertiary, 7 outro**, 8 appendix, 9 footer — but **only 3–7 (intro…outro) are in use today**; 1, 2, 8, 9 are reserved. The default when unset is `"5.5.default"`. The format is a convention (not yet validated in code), so a malformed position still sorts — just not where expected.

**Header views** (`gen:HeaderView`, nanodash issue #572): a view that renders just a **section header** at its structural position — a title, an optional description text below it, and optional result-level actions — with **no query**. Use it to give a section stripe of views a heading (like the built-in "📐 Structure" headers on About pages). Shape (from the live example `RAUqJMjX0m3cwMl7gOdu9Ucese3JoEUeKjLRqT7k9mmsY/test-header-view`):

```turtle
sub:viewVersion a gen:ResourceView, gen:HeaderView ;
  dct:isVersionOf sub:my-header-view ;
  rdfs:label "My section header view" ;
  dct:title "🧪 My section" ;                    # the header text; leading emoji as usual
  dct:description "Text shown below the title." ; # optional
  gen:appliesToInstancesOf gen:Space ;
  gen:hasStructuralPosition "5.1.myheader" ;      # a low <sub> digit puts it above the section's views
  gen:hasViewAction sub:my-action .               # optional, gen:ViewResultAction only

sub:my-action a gen:ViewResultAction ;
  rdfs:label "➕ add thing..." ;
  gen:hasActionTemplate <template-np-uri> ;
  gen:hasActionTemplateTargetField "resource" ;
  gen:hasActionTemplatePartField "void" ;
  gen:isVisibleTo gen:EveryoneRole .
```

Rules that differ from regular views: **no** `gen:hasViewQuery`, `gen:hasViewQueryTargetField`, or `gen:hasPageSize`; actions are `gen:ViewResultAction` only (no per-row entry actions or query mappings — there are no rows); `gen:hasDisplayWidth` is usually omitted (defaults to full width, which is what a section header wants). The view **must keep `gen:ResourceView`** alongside `gen:HeaderView` — all listing/resolution queries (get-view-displays, find-views, latest-version and governed resolution) key on `gen:ResourceView` and never on the query, so header views need no server-side special-casing. Creation template: `RAF-YWZda1BidpDr8p33ezm7JhTOzZ7fJzeYbvSsc2I80` ("Declaring a header view", in [assertion-templates/](assertion-templates/)). Display/preset attachment works exactly as for any other view. Requires nanodash with header-view support (merged 2026-07-29, PR knowledgepixels/nanodash#573); **older instances skip header views silently** (a per-row "View not found" is logged server-side, the rest of the page renders normally), so sections relying on a header for context degrade to headerless on old instances rather than erroring.

**SVG views** (`gen:SvgView`, nanodash PR #590): a view whose query returns **ready-to-embed SVG markup**, which Nanodash sanitizes and renders inline — one figure per result row. Where other display types lay out the query's rows, an SVG view's query computes the *visual itself* (e.g. a diagram laid out in SPARQL from the underlying data, via `concat`/`group_concat` with coordinates from rank subqueries). The query API needs no changes; the SVG travels as an ordinary result-cell string. Declaration is exactly like any other view, with `gen:SvgView` as the display type next to `gen:ResourceView` (same rationale as for header views: resolution keys on `gen:ResourceView`); live example: view `RAny0o6sHKGFeqjNOBaatST2D-0FWf8Ib1O7P-3d3ktkI/fsr-typology-svg-view` ("🌳 FSR typology", in [resource-views/](resource-views/)) with query `RANH1s_swxo5c4w45nrew4OVXDX5xxnFpz_zlfOMcRKc0/get-fsr-typology-svg` (in [queries/](queries/)), displayed on the FIP-Ontology page.

- **Query contract**: an **`svg`** column holding the complete `<svg ...>...</svg>` markup (typically a single row); optional **`title`** column as the figure's heading; optional **`np`** column for the per-row source link. Entry actions and query mappings work per row as usual.
- **Sanitization** (`Utils.sanitizeSvg`, a static-SVG subset): elements `svg, g, defs, marker, title, desc, rect, circle, ellipse, line, polyline, polygon, path, text, tspan, a`; geometry/presentation attributes; `href` only on `a` with http(s) or relative URLs. Dropped: `script`, `style` (element and attribute), event handlers, `foreignObject`, `use`, `image`. XML-escape all data-derived text in both text content and attribute values.
- **Authoring rules (each violation found the hard way)**: write **explicit end tags** (`<rect ...></rect>`), never XML self-closing (`<rect .../>`) — inline SVG is parsed under HTML rules where the slash is ignored and following siblings would be swallowed into the shape (the sanitizer normalizes this as a safety net); use **camelCase** SVG attribute spellings (`viewBox`, `preserveAspectRatio`) — matching is case-sensitive; compute **absolute positions via rank subqueries** (count of same-group rows with a smaller sort key), never rely on `group_concat` preserving an inner ORDER BY (RDF4J does not); there is **no native text wrap** — split long labels into two `<tspan>`s in SPARQL (break at the last space in the first ~20 chars).
- **Links**: emit root-relative `href="/part?id=<encode_for_uri(iri)>"` so links resolve inside the rendering Nanodash instance — the component appends `&context=<page resource>` to internal links automatically. Link text takes the page's link/hover colors via CSS (which overrides the SVG's own `fill` attributes — keep those as the fallback for standalone rendering of the query output). The sanitizer entity-encodes `=` in hrefs as `&#61;`; harmless.
- **Sizing**: keep the `viewBox` at the diagram's natural coordinate system and scale the rendered `width`/`height` so diagram fonts match the page (e.g. ×1.5 puts 10px SVG text at ~15px against Nanodash's 12pt body); `.svg-view-content` CSS caps rendering at the panel width.
- **Testing**: the `_nanopub_trig` mechanism fails for large query nanopubs (the base64 URL exceeds nginx's limit); test the raw SPARQL against the target repo endpoint directly (`/repo/type/<hash>`), with single placeholders text-substituted the way grlc does.
- **Full-size toggle** (nanodash 5.18.0): a figure is fitted to its panel (`max-width:100%`), which keeps a wide one whole but shrinks its text with it — the rendered scale is `min(1.5*w, 1320)/w`, so anything past ~880 viewBox units shrinks (a 2346-unit conference schedule rendered its 10px type at under 6px). A figure that is actually being shrunk now gets a "full size" / "fit" control in its header, which lifts the cap and lets `.svg-view-content` scroll horizontally. Nothing to declare; it just means a wide figure no longer has to be designed around the panel width.
- Requires nanodash with SVG-view support (PR knowledgepixels/nanodash#590); an older instance shows a red "Unsupported view type" line in its place (see *Map views* below), and the document export shows a "(view type not supported in document export)" note.

**Network views** (`gen:NetworkView`, nanodash issue #792): a view whose query result is drawn as an **interactive node-link diagram** — nodes and edges laid out in the browser, hoverable, draggable, and clickable through to their resource pages. It is the counterpart to an SVG view: there the query computes the figure, coordinates and all, and Nanodash only embeds it; here the query reports *relations* and the layout is computed where it can be interactive. A graph whose exact arrangement matters is an SVG view; a graph whose structure is the point is a network view. Declaration is exactly like any other view, with `gen:NetworkView` next to `gen:ResourceView` (resolution keys on `gen:ResourceView`, as for header and SVG views); display/preset attachment, structural position, display width, governed versions and view-level actions all work as elsewhere. Live example: view `RAbrtseQbwGKsqBVuJqyhkAKSU86QSKSplBJotT08vVYI/space-network-view` ("🕸 Space network", in [resource-views/](resource-views/), governed by `knowledgepixels/nanodash`, `gen:appliesToInstancesOf gen:Space`, position `"5.5.network"`) with query `RAoB9DXaOFSDhylmTQgsgYOqI2g7lW-rhZRyWysyXmcqE/get-space-network` ("Get the network of a space, its sub-spaces and their members", in [queries/](queries/)):

```turtle
sub:space-network-view a gen:NetworkView, gen:ResourceView ;
  dct:isVersionOf <https://w3id.org/np/RAivJzJA…/space-network-view-kind> ;
  rdfs:label "Space network view" ;
  dct:title "🕸 Space network" ;
  gen:governedBy <https://w3id.org/spaces/knowledgepixels/nanodash> ;
  gen:hasViewQuery <https://w3id.org/np/RAoB9DXa…/get-space-network> ;
  gen:hasViewQueryTargetField "resource" ;
  gen:appliesToInstancesOf gen:Space ;
  gen:hasStructuralPosition "5.5.network" .
```

- **Query contract — one row per edge**, read by column name, with the edge columns *between* source and target so that a row reads the way the edge does (source, relation, target), which is also how the document export lists it:
  - **`source`, `target`** (**required**) — the two node IRIs. Nodes are deduplicated across rows, so a node reached by five edges is drawn once. A row naming only one of them describes no edge and is skipped.
  - **`source_label`, `target_label`** — the caption, and the hover box where no `_desc` gives one. The first non-empty value for a node wins, so a later row cannot rename it. An unnamed node falls back to the label Nanodash already knows for that IRI (a user's display name, a space's or a maintained resource's label), and then, for the caption only, to the IRI's short name.
  - **`source_desc`, `target_desc`** — the hover-box text, for what a caption has no room for; defaults to the label, and a node with neither gets no hover box.
  - **`source_type`, `target_type`** — group nodes by colour, with a legend under the diagram (colours assigned in order of first appearance); **`source_type_label`, `target_type_label`** name the type in the legend, defaulting to the type IRI's short name.
  - **`edge_type`** — the relation's IRI: named in the status line on hover, and the edge's caption where no `edge_label` is given. Edges are all drawn alike; only nodes are grouped by colour.
  - **`edge_label`, `edge_desc`** — the edge's caption and hover box, with the same defaulting as for nodes.
  - **`np`** — the nanopub asserting the edge, which is where a click on the edge leads. A relation asserted by several nanopubs is one edge, not a bundle, and links to the first one named for it.
- **Interaction**: the **status line** in the bottom-left corner names what the pointer is on — a node's own IRI, an edge's `edge_type`, or, over the legend, that entry's type IRI. That is how an IRI is read off the diagram, since the hover box carries words rather than identifiers; it is also the tie-breaker when a caption is ambiguous (two spaces of the same name). Clicking a node routes exactly as a link in a table cell would (part page, space, user, maintained resource, or Explore) and carries the navigation context, so the destination's back-link returns to the view; clicking an edge opens its nanopub. Dragging a node rearranges the layout and never navigates (a drag reports no click). The force simulation stops once the layout has settled.
- **Limits**: **no per-row entry actions** — a `gen:ViewEntryAction` needs a row to hang its menu on and a canvas has none, while `gen:ViewResultAction`s work as everywhere else; no CONSTRUCT queries (the query returns rows, not a graph); **`gen:hasPageSize` has no effect** — at most **1000 edges** are drawn and the view says so when a result was cut short. The document export lists the edges as a table instead of a diagram, with every column including the `_desc` ones, since a browser-computed layout cannot travel into RTF or PDF.
- **Authoring rules**: **keep the result small** — a force layout over a few hundred edges is already dense, so aggregate or scope in SPARQL rather than leaning on the 1000-edge cap, which is a backstop and not a setting. **Label every node the query can**: anything that is not a user, space or maintained resource falls back to its IRI's short name, which for many vocabularies is a code. **Type the nodes** when the graph mixes kinds of thing, and **type the edges** when the relation matters — captions on the lines are dropped above a few dozen edges, where they would overlap, so there the relation is a hover or status-line read away. Put the rest in the `_desc` columns: they are text, not markup, and keep the line breaks a description brings. Time the query like any view query (it runs on every page load), and keep `optional` **outside** a `graph ?g { … }` wrapper — an optional pattern inside one silently drops the whole row in RDF4J.
- Needs a Nanodash build newer than 5.19.1 (merged 2026-10-20, issue #792 / PR #793); **an older instance shows a red "Unsupported view type" line in its place**, as for SVG and map views (see *Map views* below). Nothing in the graph is markup — labels and tooltips are written to the page as text — which is also why a network cannot be delivered through a query's HTML cell: the sanitizer drops `script` elements and `data-*` attributes alike. Full details: [nanodash `docs/network-views.md`](https://github.com/knowledgepixels/nanodash/blob/master/docs/network-views.md).

**Map views** (`gen:MapView`, nanodash issue #971, released in 5.26.0 on 2026-12-09): the query result drawn as **pins on a geographical map**, one pin per thing and position, coloured by type and gathered into numbered bubbles where pins are too close to tell apart. Clicking a pin opens a box that names the thing and links to its page. It is the sibling of a network view: the query reports rows and the browser draws them, pannable and zoomable. Declaration is exactly like any other view, with `gen:MapView` next to `gen:ResourceView`; the view template offers it from `RAUjRuAq…` on. Live examples, both governed by `https://w3id.org/spaces/biodiversity` and in [resource-views/](resource-views/) and [queries/](queries/): **🗺️ Sample locations** `RAUIYO5Zy_J61TOrM4pdijwKE0vO0SZLfn83ApoTw52zM` (space page, `"4.4.sampleLocations"`) with query `RAa1avCIQd0yBP7mPziGS9JWfVsDuE4bHxRm4wNz5Nsas/get-sample-locations`, and the part-level **📍 Location** `RAgObWXPyZTlkfX6drDkMLsC5CdOe_D1El17djfcdFInI` (`gen:appliesToInstancesOf` the biodiversity ontology's `Sample`, target field `record`) with query `RAmcs6A-7xrbqhV3_dFsHUOOZ2McsWqE2VKIicrYkMTLM/get-sample-location`.

- **Query contract — one row per thing and position**, read by column name (GeoJSON's *feature* plus the house `_label` convention):
  - **`feature`** (**required**) — the IRI the pin stands for. Its box links to that IRI's page, routed like a link in a table cell and carrying the navigation context.
  - **`lat`, `lon`** (**required**) — decimal degrees (WGS84) as plain numbers (`-63.84`, `5.21E1`): latitude from -90 to 90, longitude from -180 to 180.
  - **`feature_label`** — the box's heading and the hover text. The first non-empty value for a feature wins; an unnamed feature falls back to the label Nanodash knows for the IRI, then to its short name, which for a record is usually a code.
  - **`feature_desc`** — the box's text, with line breaks kept. It is the only free text the box shows, so put there what a table would have in further columns: the date, the habitat, who collected it.
  - **`feature_type`**, **`feature_type_label`** — colour groups with a legend, from the same palette and in the same order as a network view's. There are only **eight** colours; later types share a grey "other", so order the rows so that the most common or most important types come first.
  - **`np`** — the nanopub the position was read from, linked from the box as the source.
- **Rows that do not fit**: a row without a usable position (no `feature`, an empty or non-numeric `lat`/`lon`, a value out of range) is not drawn, and the view says how many such rows there were; nothing is clamped or guessed. A feature reported twice at the same position is one pin; a feature at several positions gets a pin at each.
- **Parsing coordinates is the query's job.** The network holds them as `schema:latitude`/`schema:longitude` pairs, WKT points or ad-hoc strings. The biodiversity sample records give ISO 6709 strings (`biodiv:hasLocationCoordinates "-63.9658-57.8811+205"`), which `get-sample-locations` checks with `regex(?c, "^[+-][0-9]+([.][0-9]+)?[+-][0-9]+([.][0-9]+)?")` and splits with `replace(?c, "^([+-][0-9.]+)([+-][0-9.]+).*$", "$1")` (`$2` for the longitude) — no backslashes, so nothing to double inside the TriG literal.
- **Limits**: points only (areas and lines from WKT are the planned next step, as a `wkt` column); no per-row entry actions, while `gen:ViewResultAction`s work as elsewhere; **`gen:hasPageSize` has no effect** — at most **2000** pins are drawn, with a note when the result was cut short, so aggregate many positions that are really a few sites; the document export lists the rows as a table; the map projection ends at about 85° latitude.
- **The background tiles come from a third party by default**: the reader's browser loads them from OpenStreetMap's public tile server. An instance sets its own with `NANODASH_MAP_TILE_URL` (`none` draws the pins on a plain background) and `NANODASH_MAP_TILE_ATTRIBUTION`, and its privacy page names the server in use.
- **Publish the display only once the instances showing the page support map views.** A Nanodash instance shows a red "Unsupported view type" line in place of any view with a query whose type it does not know (`ViewList`, since 2026-01-28); it does not skip it. This holds for SVG and network views too. Header views were different: having no query, they were rejected when the view was read and so skipped silently. The view and its query can be published earlier, since a view without a display appears nowhere. An empty result still shows "(nothing found)" (see *An empty view still shows its empty note* above), which is why 📍 Location is displayed for samples only and not for strains or extracts, which mostly have no coordinates of their own.

Full details: [nanodash `docs/map-views.md`](https://github.com/knowledgepixels/nanodash/blob/master/docs/map-views.md).

**Query-form views** (`gen:QueryFormView`): on the resource page the view renders as a **form** for those query placeholders that the page context does not fill, and submitting it leads to a results page. `gen:QueryFormView` is not a view type but a flag orthogonal to it (`View.hasQueryForm()`): the view's actual view type decides how the results render, so a form whose results are shown as full nanopubs declares both, `a gen:ResourceView, gen:NanopubSetView, gen:QueryFormView`. A form view with no view type falls back to a plain table on the results page. Shape (live example `RAfa4Qn_OLHSyboW5GYrnfmTpFeoopxCqeN4Hz9gCkmos/basic-search-view`, "🔍 Basic Search", in [resource-views/](resource-views/), governed by `knowledgepixels/nanodash` and displayed on the Nanodash home page):

```turtle
sub:basic-search-view a gen:ResourceView, gen:NanopubSetView, gen:QueryFormView ;
  dct:isVersionOf <https://w3id.org/np/RAd-mlgIjUnhCV0r5Rn_T3CwaFxxGAGJLiTXsVfft-PkA/fulltext-search-view-kind> ;
  gen:governedBy <https://w3id.org/spaces/knowledgepixels/nanodash> ;
  dct:title "🔍 Basic Search" ;
  gen:hasViewQuery <https://w3id.org/np/RAam8gvPbmnebfqNydn73thVkRpINQeuzlzTBgQKaII2k/basic-search> ;
  gen:hasViewQueryTargetField "void" ;   # the query only takes ?_query, nothing bound to the page resource
  gen:appliesToInstancesOf gen:IndividualAgent, gen:MaintainedResource, gen:Space ;
  gen:hasDisplayWidth gen:ColumnWidth06of12 ;
  gen:hasStructuralPosition "5.5.search" .
```

Before 2026-09-24 the view template listed `gen:QueryFormView` among the single-choice view types, so a form view could not also declare how its results render and stay compliant. From `RA95oARE…` on, the template has a separate optional statement `?view a ?queryForm`, where `?queryForm` is a restricted choice whose **only** option is `gen:QueryFormView`: an optional statement needs a placeholder, otherwise Nanodash cannot tell whether it is filled, so a fixed object would not work. `gen:QueryFormView` is gone from the view-type choices, so the two statements never compete for the same triple. Form views typed only `gen:QueryFormView` (the FIP, FSR and FAIR-community search forms) have no view type; re-editing one adds the default `gen:TabularView`, which turns its results from the plain fallback table into the regular table. `dct:description` is an optional template statement too (shown below the view's title on every view type since nanodash#735; see *View layout properties*).

**Plain-paragraph views** (`gen:PlainParagraphView`, nanodash issue #328): a view that renders each result row as a heading plus a block of prose, rather than a table row. Its query contract is read by column name:

- **`title`** — the heading. Rendered as escaped text, so no markup in it.
- **`content`** — the body, rendered as **sanitized HTML** (`cellHtml`): app-internal links get the navigation context appended, and a `/publish` link is styled as a button. Plain text is fine too.
- **`np`** — the source nanopub, offered as an "↗︎ source" entry in a per-row menu alongside the view's entry actions.
- **`paragraph`** (optional, nanodash issue #701 / PR #703) — the row's **own** IRI. When present, the heading becomes a link to that resource's `/part` page and the per-row menu gains a "📄 open" entry; the body stays prose, never a link. The link is built from the page's navigation context, so a view rendered without one keeps a plain heading, and a query that does not project the column renders exactly as before.

`paragraph` is what makes a paragraph addressable — its part page is where per-paragraph material belongs, reached with a view carrying `gen:appliesToInstancesOf gen:Paragraph` displayed on the owning resource with the *parts* display template (`RATTw8C4…`, admin-signed; chain `RAUo83c7…` → `RAnxyaWo…` → `RAdlTQLK…` → `RATTw8C4…`). The Nanopublication Docs run three such views (all in [resource-views/](resource-views/) / [queries/](queries/)): **📜 Text** `RAA68Is2…/docs-paragraph-text-view` (the current text, `✏ edit…` override, `🗑 remove…`), **🧪 Examples** `RA3TWUUZ…/docs-paragraph-examples-view` — a `gen:NanopubSetView`, which renders one full nanopub per row from the **`np`** column, so its query puts the *example* nanopub in `np` and the linking nanopub in a hidden `override_target`; links are made with the template `RAaDYFI5…/template` as `<example> gen:isExampleFor <paragraph>` (a dedicated predicate: reusing `gen:isRelevantFor` would merge example links and topic declarations into one type repo via the single-predicate rule) — and **🕓 Version history** `RAIe9vIw…/docs-paragraph-history-view`, whose per-row `↩ restore this version…` is just `restore_target:@override` on an *older* row: override republishes that content as the newest version, i.e. cross-key undo from existing machinery (blank the target on the current row to hide the button there). Two things learned publishing them: **Nanodash caches a resource's display set for some minutes** — a render right after publishing showed no panels while `list-part-view-displays` already flagged them ✓; and an anonymous render never shows member-only entry actions, so verify those logged in. Two things make that resolve: the paragraph nanopub must `npx:introduces` its paragraph (the "Create a paragraph item" template does) and be signed by a member of the owning space, so `get-term-definitions` finds it. `ResourcePartPage` titles such a page from `rdfs:label`, falling back to `schema:title` in either scheme — which is what paragraphs carry — so no extra label triple is needed. Requires nanodash with PR #703 (merged 2026-09-10, **after the 5.14.0 release**); until an instance runs a build that includes it, the extra column is simply ignored. Live example: view `RAP7xJhJZcGfj44XSHor1kdNAZwFoj2QEbHZcIhAiTZSg/docs-wiki-view` with query `RAUm6gSQ7nTb6STnIfIHZa6WcMG0AEdyKv7BfhzaZZFlM/get-docs-paragraphs` (both in [resource-views/](resource-views/) and [queries/](queries/)), the Nanopublication Docs wiki.

**Thread views** (`gen:ThreadView`, nanodash 5.17.0): the query result rendered as discussion threads — each contribution a card with its author, date and a relation badge, and its responses nested below it. The query contract is read by column name (nanodash `DiscussionThread`):

- **`reply`** (required) — the contribution's IRI, and the key rows are deduplicated on (the first row per IRI wins).
- **`in_reply_to`** — what it responds to. A row whose `in_reply_to` is empty, or names nothing among the rows, is a thread root, so one query can return a whole forest: every thread of a space, not just one.
- **`relation`** — read by local name. `supports`, `disputes`, `answers`, `asks` and `replies` (or the nouns support/dispute/answer/question/reply) get their own badge and colour, reading "disputes this dispute" below the first level; any other value, such as `cito:agreesWith`, shows humanized ("agrees with"). An empty relation on a root shows "statement", and `asks` on a root question shows "asks".
- **`reply_label`** (the text; leading `·` stripped), **`by`** and **`by_label`** (blank → the name Nanodash knows for the agent), **`date`** (full dateTime) and **`np`**.
- Roots and responses are sorted **oldest first in Java**, whatever the query orders by, and every root renders: `gen:hasPageSize` is the number of responses shown per contribution before "show more" (default 5), not a page of threads. For a long list of threads, show their heads in a paginated table instead and let each link to the thread.
- **Per-contribution buttons**: an action whose `rdfs:label` word — after a leading emoji, before a trailing `...` — names a relation (`💬 reply...`, `👍 support...`, `👎 dispute...`, `❓ question...`) is offered on every card, entry or result action alike. Its `gen:hasActionTemplateTargetField` receives the card's `reply` IRI, not the page resource, and the button text comes from the relation (reply/support/dispute/ask), not the label. Query mappings are applied to the card's row, e.g. `support_stance:!stance` from a constant `?support_stance` column pre-fills and locks the stance. An empty mapped value hides a button only if the template field is required, so buttons cannot be offered per contribution type. A label that names no relation (`➕ start a discussion...`) stays a view-level result action and renders even with no threads. `gen:hasResponseRelation` declares the relation explicitly, but the view template has no statement for it.
- **Live examples** (Nanoarguments, 2026-11-18, governed by `knowledgepixels/nanoarguments`):
  - **🧵 Discussions** `RA7b12Jc…/viewVersion`, on a space or maintained resource, with query `RAD6fvmF…/get-threads-about-resource`: the threads whose first contribution is `schema:about` the page. A variant matching an about anywhere in the thread is published as `RAuWH-rK…/get-threads-involving-resource`, for a later view version.
  - **🧵 Thread** `RAWfG9JA…/viewVersion`, the part-level view, with query `RAFwMxXl…/get-thread-of-contribution`: the whole thread of the contribution whose page it is.
  - **🧵 All discussions** `RAvpBwPn…/viewVersion`: the heads of all threads as a paginated table, with query `RAOAle0d…/get-thread-heads`.

  The queries count `as:inReplyTo`, a rhetorical CiTO stance (supports, disputes, qualifies, agreesWith, …; not the citation properties such as `cito:citesAsEvidence`) or `na:tests` towards another `schema:Statement`/`schema:Question` as a response, also via the nanopub holding it. They take the latest version per contribution IRI and skip example nanopubs. The Nanoarguments templates "Discourse contribution" (`RAviXo8y…/templateVersion`) and "Question" (`RAzhuZcC…/templateVersion`) carry an optional, repeatable `schema:about` for anchoring a thread; the views' start buttons pre-fill it with the page resource.

**Who defines a part, and opening part views to anyone** (nanodash 5.23.0, PR #934). A part page (`/part?id=<part>&context=<space>`) takes the part's classes, its heading and its views' `…Np` parameter from the part's **defining nanopublication**, and accepts only one signed by a role-holder of the owning space: every role-holder by default, or those at the tier the space's root definition declares with `gen:hasPartDefinitionTier`. So a class-based part view never renders for a contribution by someone without a role there.

- **A view display can lower that bar for itself** with its own `gen:hasPartDefinitionTier`, an optional advanced statement of the parts display template `RATTw8C4…`. A tier at or above the space's rule counts as none.
- **`gen:EveryoneRole` means anyone**, as for `gen:isVisibleTo`. For an IRI minted inside a nanopublication (one carrying its artifact code) that introduces or describes it, that nanopublication defines it, in its latest same-key version. External IRIs such as DOIs gain nothing. The space templates `RAcugsVi…` (open-ended) and `RAXjF-aW…` (time-limited) offer "anyone" for the space-wide tier too.
- **The space's own rule is tried first.** A lower tier counts only where a display accepting it applies to the part, so the space's other part views, and the page's heading and About tab elsewhere, keep its rule. Displays declaring no tier, or applying by namespace or explicit target, behave as before.
- **Explore forwards to the part page only where a display would render.** Before 5.23.0 it read the classes off the minting nanopublication, whoever signed it, and so sent contributions by people without a role to a part page that showed nothing.
- **Live example:** the 🧵 Thread displays on `knowledgepixels/nanoarguments` (`RAFm4xjL…`) and its pilot (`RAXhhVSV…`). Details are in nanodash `docs/role-specific-views.md`.

**Removing a latest-wins entity is a *newer version*, not a retraction.** Retraction is nanopub-level and same-key: retracting the newest edit just resurrects the previous version, and a member cannot retract another member's nanopub at all. So a wiki entity is removed by publishing, as its newest member-signed version, a nanopub that types it with a *deactivation marker* and nothing else — `<paragraph> a gen:DeactivatedParagraph` (optional `rdfs:comment` reason), `<topic> a gen:DeactivatedDocumentationTopic` — the same idiom as `gen:DeactivatedViewDisplay` / `gen:DeactivatedPresetAssignment`. Templates `RA7IFropt…/template` (paragraph) and `RAHD8dmd…/template` (topic), wired as per-row `🗑 remove…` entry actions with a locked mapping (`paragraph:!paragraph`, or an aliased `remove_target:!paragraph` where the IRI is the page itself). Every consumer query must know the marker: the latest-wins `filter not exists` accepts a newer version typed *either* way (`values ?t2 { gen:Paragraph gen:DeactivatedParagraph }`), while the winning row still requires the live type — a removed paragraph then simply has no winning row (its own Text view shows a notice instead; History lists the version as `🗑 removed` with no restore on that row). Restoring is the existing `↩ restore this version…` override of an older row, which is newer again. Two rules: the removal nanopub must **not** `npx:introduces`/`npx:describes` the entity — `ResourcePartPage` takes a part's classes from the newest member nanopub that does, so a removal that introduced it would strip the page of its `gen:Paragraph` views, history included — and counts (the contents page's paragraph totals) must apply the same member gate + latest-wins, or removed and moved paragraphs stay counted. Verified live 2026-09-16 with a throwaway paragraph: create → remove (gone from topic and count, notice on its page) → restore (back, three history rows) → retract all three with the bot key (gone entirely).

**View actions:** A view can carry action buttons that open a pre-filled Nanodash publish form. Each action is an embedded node referenced via `gen:hasViewAction` (example from the live space-roles view):

```turtle
sub:add-role-action a gen:ViewResultAction ;  # view-level button; gen:ViewEntryAction = per-row button
  rdfs:label "➕ add role..." ;                # a leading emoji/symbol token renders as the menu icon
  gen:hasActionTemplate <template-np-uri> ;
  gen:hasActionTemplateTargetField "space" ;   # template field filled with the page's resource IRI
  gen:isVisibleTo gen:AdminRole .
  # gen:hasActionTemplatePartField / gen:hasActionTemplateQueryMapping: optional — omit when unused
  # (views made before 2026-09-07 carry the literal "void" there instead; still accepted)
```

- **Leading icon character:** a leading emoji/symbol token in `rdfs:label` becomes the menu icon. Write it as a **bare** character with **no U+FE0F variation selector**: `✏ edit...`, not `✏️ edit...`. U+FE0F forces emoji (colour) presentation, whereas U+270F alone defaults to text presentation and renders monochrome like the rest of the menu. Characters whose Unicode `Emoji_Presentation` is already `Yes` (e.g. `➕` U+2795, `🗑`) stay in colour regardless — that is the established house style for "add" actions, so do not fight it.
- **Order:** Nanodash lists a view's actions in the sorted order of their node IRIs. Signing re-serializes the assertion in sorted order, so the order written in `gen:hasViewAction` is lost. To control it, prefix the node names, e.g. `sub:01-list-action`, `sub:02-dismiss-action` (live examples: `sub:01addAction`, `sub:02declareSearchAction`).
- **`gen:isVisibleTo`** restricts the button to viewers holding a role **tier** (`gen:AdminRole` / `gen:MaintainerRole` / `gen:MemberRole` / `gen:ObserverRole` — matches that tier *or above* in the resource's governing space) or a **specific role IRI** (exact holders only). Multiple values are OR. Omission or `gen:EveryoneRole` means visible to everyone — `gen:EveryoneRole` is a Nanodash-side sentinel (never a grantable tier) and the template's default for this now-optional statement. On a user page the owner counts as sole admin. This is relevance-gating, not a security boundary — publishing authority is still checked server-side.
- **`gen:hasActionTemplateTargetField`** names the template field that receives the page resource's IRI; when the triple is absent Nanodash uses `resource`. There is **no way to say "pre-fill no target"**: the literal `"void"` seen on some derive/override actions is read as absent and therefore behaves exactly like `"resource"` (`param_resource` is set either way; harmless when the template has no such field). Just omit the triple.
- **`gen:hasActionTemplateQueryMapping`** maps query result columns to template fields. One literal can hold **multiple whitespace-separated `column:target` mappings**. A target is normally a template placeholder name (filled as `param_<target>`), `!target` fills *and locks* the field (nanodash issue #678: shown but not editable — for values the action determines rather than proposes), and with an `@` prefix it is a raw publish-URL key instead (e.g. `@derive-a`, `@supersede`, `@override`, `@partial`, or `@template` to let the row decide which template opens; see the fill-mode table above). On a **`gen:ViewEntryAction`** the mappings are applied per row from that row's values. On a **`gen:ViewResultAction`** the form re-runs the view's query and applies the mappings against *every* row, filling `field`, `field__1`, `field__2`, … — a way to seed a *repeatable* field from the listing; `@` keys cannot be used there (they are read before any query runs), and until nanodash PR #693 (2026-09-08) only a single mapping worked on result actions. Example from the introductions view: `"derive_target:@derive-a local_pubkey:public-key__.1 local_pubkey_short:key-declaration__.1 local_pubkey_short:key-declaration-ref__.1 site_url:key-location__.1"` (the same source column may feed several targets). `@override` opens the row's nanopub in Nanodash's **override** fill mode — like derive (records `prov:wasDerivedFrom`) but **keeps the source's introduced-resource IRIs and its root-definition nanopub**, i.e. an in-place re-edit of the same entity. Pair it with an entry action whose `gen:hasActionTemplate` is the *same* template used to originally create the row (e.g. the view's "add..." template); override fills every field from the source, so no target field is needed — omit it.
- **Fill queries — pre-filling from the target resource** (`gen:hasActionFillQuery`, nanodash issue #690, PR #693, 2026-09-08). The listing mapping above reads the view's *rows*, which is the wrong source for a **default inherited from the resource the page is about** — with no rows it fills nothing, and with *n* rows it fills the same value *n* times. A result action can instead carry its **own query, bound to the target**, whose **first row** pre-fills the form when it opens:

  ```turtle
  sub:ask-action a gen:ViewResultAction ;
    rdfs:label "❓ ask a question..." ;
    gen:hasActionTemplate <https://w3id.org/np/RAsqh6SzmNU8NJnxOZ-viynv0tCWi8n2GFMlZ59dWZpVY> ;
    gen:hasActionTemplateTargetField "target" ;
    gen:hasActionFillQuery <https://w3id.org/np/RA1MUappxs760hMyhQCjk_TEj-GxRx8ptCoBrdsjBP9m4/get-question-defaults> ;
    gen:hasActionFillQueryTargetField "resource" ;     # the fill query's placeholder that gets the target IRI; optional, default "resource"
    gen:hasActionFillQueryMapping "questionText:questionText evidence:!evidence" .
  ```

  - **`gen:hasActionFillQuery`** references a published query (by its embedded resource IRI `…/query-name` — see the convention below). The page resource's IRI is bound to the placeholder named by **`gen:hasActionFillQueryTargetField`** (`resource` if omitted; use `?_resource_iri` in the SPARQL), and the bound reference travels to the publish page as `fill-query`.
  - **`gen:hasActionFillQueryMapping`** uses the same `col:field` literal syntax as the query mapping; `col:!field` fills and locks. `@` keys are ignored here. The **first row only** is used, with no `__n` suffixes — these are defaults for single-valued fields. Zero rows is a no-op; a blank value is no default (the field is left as it was, and unlocked). Precedence on the form: fill query → listing mapping → explicit `param_` URL parameters.
  - **When it runs:** on the publish page, before the fields are built — not while the listing renders, so an empty listing is no obstacle and per-row rendering stays free of queries. Cached per target (`ApiCache`): cold blocks once, warm serves at once. A query that fails costs the pre-fill, not the form. Magic parameters (`_LOCALPUBKEY` etc.) are bound for the *user opening the form*.
  - **Provenance is the query's job.** A generic `<target> <p> ?v` over the whole store would let anyone's assertion become the default; scope the fill query (to the target's governing space, a signing key, …) as the case warrants, and be doubly careful with `!` — a locked field is the one the user cannot correct.
  - **Live example:** view `RAqsB5Zk7p7yj7JZCQslQ1DuLHayOAASF4ddhYv9FHO3U/qa-fill-demo-view` ("💬 Q&A (fill-query demo)", displayed on `https://w3id.org/spaces/test/group`) with fill query `RA1MUappxs760hMyhQCjk_TEj-GxRx8ptCoBrdsjBP9m4/get-question-defaults` (in [queries/](queries/)): "ask a question…" opens with the question text pre-filled from the space's label and the evidence pre-filled with the space's definition nanopub and locked.
  - **Real-world example:** the 🎤 Presentations view `RA9XhdHCsBGj12COKPEEVbzHHYlWrOM_u_r1gJV-zYGw8/presentations-for-event-view` (space-governed, made with the governed-by template) fills the new presentation's start date from the event's own `schema:startDate` via `RA7b5s9_6L7vjbGU81JgZ0bMO3Jcxh7hkEPf0LhxJsgCo/get-presentation-defaults` — a good model for scoping: it reads the date only from the event's *current defining nanopub* (validly signed, not invalidated, not superseded), so a third party cannot decide what the form suggests.
  - **Test the fill query through the published grlc API** (`https://query.knowledgepixels.com/api/<code>/<name>?resource=<iri>`), not only by hand-substituting the SPARQL against the repo endpoint: the two differ by TriG unescaping. The first version of that presentation query passed the hand test and then failed on the API with `Lexical error at line 19` — its regex `"\\.[0-9]+"` in the TriG became `"\.[0-9]+"` in SPARQL, where `\.` is not a valid escape. Avoid backslashes in regexes inside `"""…"""` (write `[.]` for a literal dot), and remember a query reference is pinned to the exact IRI: fixing a query means superseding every view that names it.
  - **Template support:** the view-creation template offers the three statements as optional rows of the action group (since 2026-09-08; current version `RAJfQoTn…`); the fill query is a guided choice over published queries. Requires a Nanodash with PR #693 (released 2026-09-08); older instances ignore the predicates (button without pre-fill).
- **Reference queries by their embedded resource IRI** (`https://w3id.org/np/RAxxx…/query-name`), never by the bare nanopub URI, in `gen:hasViewQuery` and `gen:hasActionFillQuery` alike. Both resolve (Nanodash normalizes them to one query instance), but the suffixed form is what the form's guided choice produces and what ~98% of published views use.
- **A mapping-source column is hidden from the table.** Every column named on the left of a `col:target` mapping (across all of a view's actions) is treated as action data and dropped from the rendered columns — including the `?np`/`^` source-nanopub link if you map `np:@…` directly. To keep a column visible *and* feed it to an action, **alias a duplicate in the query** (e.g. add `(?np as ?override_target)` to the SELECT and map `override_target:@override`). Since the view references a query by its versioned embedded IRI (query results do **not** auto-resolve to latest, unlike view references), adding such a column means superseding the query nanopub *and* repointing the view's `gen:hasViewQuery` at the new version.
- **Per-row visibility:** a per-row button is hidden when a mapped value is empty and its target is required (a non-optional template placeholder, or any `@` fill-mode key). Express row-level conditions in the query by binding the action's target column conditionally, e.g. `BIND(IF(?retractable, str(?np), "") AS ?retract_target)` — combined with magic parameters (see above), this hides owner-only actions from other viewers without any role check.

To browse the OpenAPI spec for a specific published query:

```
https://query.knowledgepixels.com/openapi/?url=spec/<ARTIFACT-CODE>/<query-local-name>
```

Where `<ARTIFACT-CODE>` is the trusty ID (e.g. `RAxxx...`) and `<query-local-name>` is the query's local name from the assertion.

**grlc query template syntax:**

Nanopub SPARQL templates use an extended version of the grlc syntax for placeholders:

- **Required placeholders** start with a single underscore: `?_name` (literal) or `?_resource_iri` (IRI, suffix `_iri`)
- **Optional placeholders** start with two underscores: `?__filter_iri` or `?__filtertext` — these don't need to be filled before running the query
- **Multi-value placeholders** have the suffix `_multi` (literal) or `_multi_iri` (IRI), e.g. `?_resource_multi_iri`. These accept 1 or more values and require a `values ?_resource_multi_iri {}` statement in the SPARQL to indicate where values are filled in
- **Optional multi-value placeholders** combine both: `?__resource_multi_iri` accepts 0 or more values

**API parameter naming:** The SPARQL variable name is stripped of its prefix and suffix to form the API parameter name. For example, `?_user_iri` becomes just `user` in the API, not `_user_iri`.

**Wire caveats (verified against the live service):** A *single* (non-multi) placeholder is text-substituted into the SPARQL — it cannot be tested with `bound(?_x)` (you'd get `bound("literal")`, which is malformed); guard comparisons with `coalesce(<comparison>, false)` instead. A *multi* placeholder is bound through its author-written `values ?_x_multi {}` block. When the parameter is absent, the API removes the block, so the variable is simply **unbound** and the query still runs (all rows returned, no error); that makes optional-multi the only form that is both bindable and absent-tolerant. Run by hand on `/repo/<name>`, the empty block instead yields no rows at all, so test the absent case through the API. An unbound variable is no anchor either: a pattern that is only selective with it bound, such as a zero-length path `?ref npx:introduces? ?__about_multi_iri` or a triple with it as subject, runs with both ends open and scans the repo (60 s timeout). Compare it inside a filter instead: `filter(!bound(?__x_multi_iri) || ?y = ?__x_multi_iri)` where absent means everything, `filter(bound(?__x_multi_iri) && …)` where it means nothing (`false && error` is false, so the guard holds even when the rest would raise an error). A filter that does more per row than compare costs every row, though, so a lookup that only works from the bound value needs a query of its own (see *Measure performance before publishing*). Each subquery scope needs its **own** `values` block — an outer block does not reach into subqueries. The `_multi_val` suffix is **not** recognized for placeholders (it is a result-column convention only, see below); use `_multi` for literals and `_multi_iri` for IRIs.

**Magic (session-bound) parameters in view queries:** A view query can declare placeholders with one of the reserved names `LOCALPUBKEY` (the viewer's signing public key), `SITEURL` (the Nanodash instance URL), or `CURRENTUSER` (the viewer's agent IRI). Nanodash fills these automatically from the browser session — no form field is shown — letting a view branch on session state (e.g. per-row "retract"/"derive" action targets on the introductions view, or an owner gate comparing `CURRENTUSER` against the page's `?_user_iri`). Conventions:

- Declare as **optional multi** with an explicit empty values block: `?__LOCALPUBKEY_multi`, `?__SITEURL_multi`, `?__CURRENTUSER_multi_iri`, each with its `values ?__NAME_multi {}` (one per subquery scope).
- When the session has no value (logged out, no key pair), the variable stays unbound and the query must degrade gracefully — so every comparison must be `coalesce`-guarded, e.g. `coalesce(str(?pubkey) = str(?__LOCALPUBKEY_multi), false)`, never `bound()`-tested.
- The names are SCREAMING_CASE by convention and **reserved**: an ordinary parameter that happens to use one of these names would be auto-bound by Nanodash.

**The `context` parameter — the page's context resource, filled for free:** A view query placeholder whose API param name is **`context`** (e.g. `?__context_multi_iri`) is filled automatically by Nanodash with the resource the page is about — no form field, no magic-param registration, no code change. On a resource's own page that is the resource itself; **on a `/part` page it is the owning maintained resource** named by the page's `context` URL param, while `gen:hasViewQueryTargetField` receives the *part* IRI. Both arrive in the same call, so a part-level query can see the part and its owning resource at once. Filled in two places that must stay in step: `ViewList` (page rendering) and `ViewDataFetcher.buildQueryRef` (document export); the same block also fills `<queryField>Namespace` and `<queryField>Np`.

This is the clean way for a **part-level** query to reach the page's space. The part IRI is often an external vocabulary IRI with no path back to a space, so a member gate would otherwise have to hardcode the space or chain through the data per row. With `context` bound, the `SERVICE` to `/repo/spaces` becomes a sub-select sharing **no** variables with the outer query (its own `values ?__context_multi_iri {}` block) and is evaluated once instead of per row — see the per-row-SERVICE timeout trap under the spaces repo. Use `?context npa:isMaintainedBy? ?space` so the query works whether the context is a maintained resource or the space itself. Live example: `RAUm6gSQ7nTb6STnIfIHZa6WcMG0AEdyKv7BfhzaZZFlM/get-docs-paragraphs` (in [queries/](queries/)), which gates the Nanopublication Docs wiki to space members.

**Date/time parameters:** Literal placeholders (e.g. `?_startDate`) are substituted as untyped string literals by grlc. When comparing against `xsd:dateTime` values (e.g. `dct:created`), always cast using `xsd:dateTime(?_startDate)` in the filter — otherwise the typed/untyped mismatch silently produces no results. The parameter value passed by the user must also be a full ISO 8601 datetime string (e.g. `2026-03-01T00:00:00Z`); bare date strings like `2026-03-01` will cause the cast to fail.

**Result column labels:** When a result column holds a URI, the UI renders it nicely if there is a companion `?<name>_label` variable. For example, a `?view` column with a `?view_label` variable will display the label text linked to the URI. For nanopub URI columns, use `("^" as ?np_label)` to show a short clickable symbol instead of the full URI. Always place `?np` and `?np_label` as the last two columns in the SELECT clause, in that order (`?np` before `?np_label`).

**Multi-value result columns:** Result columns (not placeholders) can use the `_multi`, `_multi_iri`, and `_multi_val` suffixes to hold concatenated values produced by `group_concat`:

- **`_multi_iri`** — all values are URIs, separated by any whitespace (spaces, newlines, or tabs). Example: `(group_concat(str(?item); separator=" ") as ?items_multi_iri)`
- **`_multi`** — all values are literals, separated by newlines, with escaping. Example: `(group_concat(replace(replace(?text, "\\\\", "\\\\\\\\"), "[\r\n]+", "\\\\n"); separator="\n") as ?texts_multi)`
- **`_multi_val`** — values can be a mix of URIs and literals, separated by newlines, with escaping. Each value is checked individually: URIs (matching `https?://`) are rendered as links, literals are rendered as text or sanitized HTML. Example: `(group_concat(replace(replace(str(?val), "\\\\", "\\\\\\\\"), "[\r\n]+", "\\\\n"); separator="\n") as ?values_multi_val)`

The escaping pattern `replace(replace(?val, "\\\\", "\\\\\\\\"), "[\r\n]+", "\\\\n")` should always be applied when concatenating literals with a newline separator: first escape existing backslashes (`\` → `\\`), then replace any sequence of CR/LF characters with the two-character escape `\n`.

The `_label` naming convention also applies to multi-value columns. For a `?things_multi_iri` column holding concatenated URIs, use `?things_label_multi` as its label companion holding the corresponding concatenated literal labels. For example: `?authors_multi_iri` (whitespace-separated ORCIDs) paired with `?authors_label_multi` (newline-separated names with escaping).

**`_noheader` column suffix:** A result column whose SELECT variable ends in `_noheader` still renders in a tabular view, but its header label is blanked; when no rendered column has a visible header left, the whole header row is dropped. The marker is stripped to form the logical column name, so type suffixes, `_label` companions, and action mappings keep matching the unmarked name (companions themselves stay unmarked).

**`_group` column suffix (grouped rows):** A result column whose SELECT variable ends in `_group` is not rendered as a column; instead Nanodash inserts a header row (bold, spanning the table, `tr.group-header`) whenever its value changes from one row to the next, so the query's `order by` defines the groups and their order. Clicking a column header then sorts **within** groups: rows are compared by group rank first (the order of first appearance in the query result), then by the clicked column, so the group order never changes, ascending and descending alike. Build the group value with `concat` so it is self-explanatory on its own (e.g. `"F1: What globally unique, persistent, resolvable identifiers …"`), and give every row of a group the *identical* string — a per-row variation (two wordings of the same question) splits the group into two headers. Exports strip the suffix for the header. Requires nanodash with PR knowledgepixels/nanodash#771 (merged 2026-10-09, after the 5.15.0 release; live on nanodash.knowledgepixels.com); on older instances the column renders as an ordinary column headed with its name, so a grouped view degrades to a plain sortable table rather than breaking. Live example: query `RAR2tmRsTo1DKmslCAu72Wmlzr8bIY1j5ZSexu82pMvnk/get-fip-declared-fsrs` with view `RAHRmf0w1dRVv0bbBLokZPO81aMnQSwsCHJFupAv_nYwU/viewVersion` (FAIR Implementation Space, shown on every FIP page; both in [queries/](queries/) and [resource-views/](resource-views/)), which groups the FSRs a FIP declares under their FIP question in FIP order.

**Calling a query via the API:**

```bash
curl -s "https://query.knowledgepixels.com/api/<ARTIFACT-CODE>/<query-local-name>?<param1>=<value1>&<param2>=<value2>"
```

Or through the CLI, which picks a healthy instance for you (see the head-resolution note under Important Notes for why that matters):

```bash
java -jar "$JAR" query "<ARTIFACT-CODE>/<query-local-name>" -p "param1=value1" -p "param2=value2"
```

- The response is typically CSV or JSON depending on the `Accept` header
- Add `Accept: text/csv` for CSV or `Accept: application/json` for JSON results

**Testing an unpublished query template:**

Before publishing a query template nanopub, you can test it by base64url-encoding the signed TriG and passing it as the `_nanopub_trig` parameter:

```bash
# Base64url-encode the signed nanopub
NP_B64=$(base64 -w0 tmp/<name>-signed.trig | tr '+/' '-_' | tr -d '=')

# Extract the artifact code from the signed file
ARTIFACT=$(head -1 tmp/<name>-signed.trig | grep -oP 'RA[A-Za-z0-9_-]{43}')

# Call the API with the encoded nanopub
curl -s "https://query.knowledgepixels.com/api/${ARTIFACT}/<query-local-name>?<param>=<value>&_nanopub_trig=${NP_B64}"
```

Or open the OpenAPI UI for interactive testing in the user's browser:

```bash
NP_B64=$(base64 -w0 tmp/<name>-signed.trig | tr '+/' '-_' | tr -d '=')
ARTIFACT=$(head -1 tmp/<name>-signed.trig | grep -oP 'RA[A-Za-z0-9_-]{43}')
xdg-open "https://query.knowledgepixels.com/openapi/?url=spec/${ARTIFACT}/<query-local-name>&_nanopub_trig=${NP_B64}"
```

**Previewing any signed nanopub in Nanodash:**

You can preview any signed (but unpublished) nanopub in Nanodash by base64url-encoding the signed TriG and passing it as the `_nanopub_trig` parameter:

```bash
NP_B64=$(base64 -w0 tmp/<name>-signed.trig | tr '+/' '-_' | tr -d '=')
xdg-open "https://nanodash.knowledgepixels.com/view?_nanopub_trig=${NP_B64}"
```

**Checking what a page renders, without a browser.** A Nanodash page's views load by Wicket AJAX after the page itself. A plain `curl` of a space or part page therefore shows each view section's anchor (`id="<slugified title>"`), which is enough to tell that a display is attached, but none of the views' content. To read the content:

1. Fetch the page with a cookie jar.
2. Collect its lazy-load callbacks, the `"u":"./part?…"` (or `./space?…`) URLs in the page's script.
3. Request each one with the headers `Wicket-Ajax: true`, `X-Requested-With: XMLHttpRequest` and `Wicket-Ajax-BaseURL: <the page's path and query>`, and strip the markup from the XML responses.

Whether Explore forwards a link to a part page is just the final URL of `curl -L` on `/explore?id=<iri>&context=<resource>&forward-to-part=true`. A page fresh from a cold start can answer before its display set has loaded, so repeat a check that comes back empty.

**Constructing a Nanodash publish URL with pre-filled values:**

You can construct a URL that opens a Nanodash publish form with a specific template and pre-filled placeholder values. This is useful for migrating nanopubs to a new template, or for sharing a ready-to-publish link with someone.

The URL format is:

```
https://nanodash.knowledgepixels.com/publish?template=<TEMPLATE-URI>&param_<placeholder1>=<value1>&param_<placeholder2>=<value2>&...
```

- `template` — the assertion template URI to use
- `param_<name>` — fills the template placeholder named `sub:<name>`. For example, `param_headline=Hello` fills the `sub:headline` placeholder
- Values should be URL-encoded (use `urllib.parse.urlencode` in Python or equivalent)
- For IRI placeholders (e.g. `sub:space` being a `GuidedChoicePlaceholder`), pass the full URI as the value
- Optional placeholders (like `sub:datePublished` or `sub:externalUrl`) can simply be omitted if empty
- The base URL can be any Nanodash instance (e.g. `https://nanodash.petapico.org/publish`, `http://localhost:37373/publish`)

**Fill modes** — instead of `param_*` values, the form can be seeded from an *existing* nanopub by passing its URI under a fill-mode key. The mode decides which identifiers are re-minted, what provenance link is recorded, and which nanopub becomes the new one's **root definition**:

| Mode | URL key | Provenance link | Introduced IRIs | Root definition |
|---|---|---|---|---|
| **Use** | `use` / `use-a` | none | re-minted | new nanopub |
| **Partial** | `partial` / `partial-a` | none | re-minted | new nanopub |
| **Supersede** | `supersede` / `supersede-a` | `npx:supersedes` | **kept** | **kept** (same resource, new version) |
| **Derive** | `derive` / `derive-a` | `prov:wasDerivedFrom` | re-minted (new resource) | new nanopub |
| **Override** | `override` / `override-a` | `prov:wasDerivedFrom` | **kept** | **kept** |

The `*-a` variant fills **only the assertion**, skipping provenance and pubinfo. The mode rides on the assertion context, so provenance/pubinfo templates are not mode-aware.

- **`partial`** (nanodash, merged 2026-08-27) is identical to `use` except that source content which does not match the target template is **discarded silently** instead of being listed under *"Some content from the existing nanopublication could not be filled in:"*. Use it when seeding deliberately **across** templates — e.g. a view action that opens an "assign" form from the nanopub that *reported* the issue, whose title/description/status have no counterpart in the assign template. Every other mode keeps reporting unmatched content, which is what you want when source and target are meant to line up. The distinction is explicit in the parameter, never inferred from a differing `nt:wasCreatedFromTemplate`. `partial` does not claim the source's identity, so it is exempt from the outdated-source check.
- **Transient pubinfo templates (`nt:TransientTemplate`)** (nanodash, merged 2026-08-25): a pubinfo template typed `nt:TransientTemplate` (`https://w3id.org/np/o/ntemplate/TransientTemplate`, declared alongside `nt:PubinfoTemplate` in the template's assertion) has its filled content bound to the one nanopub it was published with. When that nanopub is used as a fill source in *any* mode, those statements are consumed and discarded — they neither carry over into the new nanopub, nor surface in the unused-statement warning, nor fall through to the hand-coded-statements fallback. The flag is read from the **latest** version of the template, so flagging it also covers nanopubs made with older versions. The **Derived**, **Change note** and **Creator** pubinfo templates are published as transient. Related behaviour from the same change: a removable **change-note** field is now offered by default when superseding or overriding, and the hand-coded catch-all context is filled last and dropped when empty (an empty section used to block publishing).

Example — pre-filling a news article template:

```
https://nanodash.knowledgepixels.com/publish?template=https%3A%2F%2Fw3id.org%2Fnp%2FRAxxxxx&param_headline=My+News+Title&param_body=Article+body+text&param_datePublished=2026-01-15&param_space=https%3A%2F%2Fw3id.org%2Fspaces%2Fmy-space
```

#### Querying spaces and trust state (the admin repositories)

Nanopub Query computes **space-membership and authority state** server-side (since v1.11) into two dedicated repositories, `spaces` and `trust`. Every Nanopub Query repo can be queried two ways — pick based on whether the query is a one-off or something to keep:

- **Ad-hoc SPARQL** against the underlying RDF4J repo at `/repo/<name>` (GET or POST). Best for development and one-off questions; no nanopub to publish:

  ```bash
  curl -s -G "https://query.knowledgepixels.com/repo/spaces" \
    --data-urlencode "query=<SPARQL>" -H "Accept: text/csv"   # or application/json
  ```

- **A published grlc query template**, exactly like any other template — these repos are *not* special. Set the template's `grlc:endpoint` to the target repo, e.g. `<https://w3id.org/np/l/nanopub-query-1.1/repo/spaces>` (or `.../repo/trust`); the repo name is derived from that endpoint. Most existing templates default to `full`, `meta`, or a per-type `type/<hash>` repo, but the pointer-join patterns below are ordinary SPARQL and work fine inside a template.

Repos addressable either way include `full`, `meta`, `text`, `last30d`, the per-type `type_<hash>` / per-pubkey `pubkey_<hash>` repos, and the two **admin repos** `spaces` and `trust`. For ad-hoc `curl`, the instance host (`query.knowledgepixels.com/repo/...`) is fine; for a `grlc:endpoint` you publish, use the generic `w3id.org/np/l/nanopub-query-1.1/repo/...` prefix (rewritten to the in-cluster endpoint at query time), per the rules above.

**Use the Nanopub Router instead of a hard-coded host for ad-hoc calls, scripts and bots.** `https://router.knowledgepixels.com` ([nanopub-router](https://github.com/knowledgepixels/nanopub-router), 1.0.0) answers `/query/...` and `/registry/...` with a `307` to a *healthy* instance of that service type, appending the rest of the path and the query string unchanged — so `https://router.knowledgepixels.com/query/api/<queryId>/<name>?…`, `https://router.knowledgepixels.com/query/repo/<name>?query=…` and `https://router.knowledgepixels.com/registry/np/<code>` all work (`curl -L`; a 307 keeps method and body, so POSTed SPARQL survives the hop). It is a redirector, not a proxy: the chosen instance serves the request itself, so the router stays stateless. It polls a [Nanopub Monitor](https://monitor.knowledgepixels.com/.json) feed (knowledgepixels, with petapico and nanodash as fallbacks) and picks uniformly at random among the instances reported `status == "OK"`, skipping test instances and, for registries, any registry whose scope hash is outside the majority `consensus` group; `/status.json` prints the snapshot (2026-10-25: 3 query and 4 registry instances healthy out of 17 servers) and `/healthz` fails once it is older than 30 minutes, at which point routing returns 503. Two consequences: consecutive calls may land on **different instances**, so compare load counters, nanopub counts or checksums only against one host addressed directly (see the `HEAD /` headers below), and a brand-new nanopub can be visible through one hop and not the next. The `w3id.org/np/l/nanopub-query-1.1/…` prefix is *not* an alternative to this — `w3id.org/np/l/.htaccess` rewrites it with a fixed `307` to `query.petapico.org`, with no health check at all; it is a stable, instance-independent **identifier**, which is why it stays what goes into a published `grlc:endpoint` or any API URL persisted inside a nanopub. `np publish` needs no router: it ships its own registry list.

**Result formats and the browser.** The grlc API negotiates on `Accept` (`text/csv`, `application/sparql-results+json`, …) and defaults to `application/sparql-results+xml` when asked the way a browser asks — which most browsers render as a blank page, so a query URL pasted into the address bar looks like it returned nothing even though the rows are there. Append the format to the query name instead: `…/api/<queryId>/<name>.csv?…` or `.json?…` (`.html` does not exist). For ad-hoc SPARQL in a browser, each repo has a YASGUI at `/tools/<repo>/yasgui.html`, linked from `/page/<repo>`, with the repo index at `/` and `/types`, `/pubkeys`, `/spaces`.

A `HEAD /` reports instance state via response headers — `Nanopub-Query-Version`, `Nanopub-Query-Status`, `Nanopub-Query-Load-Counter`, `Nanopub-Query-Loaded-Nanopub-Count`, `Nanopub-Query-Loaded-Nanopub-Checksum`.

Common prefixes for both admin repos: `npa:` = `<http://purl.org/nanopub/admin/>`, `gen:` = `<https://w3id.org/kpxl/gen/terms/>`.

**The `spaces` repo.** The materializer maintains one *current validated state graph* and a pointer to it in the admin graph `<http://purl.org/nanopub/admin/graph>`. The state graph IRI (`npass:<trustStateHash>_<loadCounter>`) changes on every full rebuild, so **never address it directly across requests** — resolve the pointer and read the data in the *same* query (atomic across rebuilds):

```sparql
PREFIX npa: <http://purl.org/nanopub/admin/>
PREFIX gen: <https://w3id.org/kpxl/gen/terms/>
SELECT ?agent WHERE {
  GRAPH npa:graph { <http://purl.org/nanopub/admin/thisRepo> npa:hasCurrentSpaceState ?g . }
  GRAPH ?g {
    ?ri a gen:RoleInstantiation ; npa:forSpace <SPACE_IRI> ; npa:forAgent ?agent .
  }
}
```

The state graph carries each validated `gen:RoleInstantiation` with everything needed to classify it **directly on the `?ri` node** — no join back to `npa:spacesGraph` is required:

- `npa:forSpace`, `npa:forSpaceRef` (the space IRI and the space *ref*), `npa:forAgent`, `npa:viaNanopub` (the granting nanopub).
- **`npa:hasRoleType`** — the validated **tier**, one of `gen:AdminRole` / `gen:MaintainerRole` / `gen:MemberRole` / `gen:ObserverRole`. **This is the authoritative tier; read it straight off the node.**
- **`gen:hasRole`** — the specific role IRI granted (e.g. `…/projectLeadRole`). Present on maintainer/member/observer rows; **omitted on admin rows**, which use the built-in admin role.
- `npa:regularProperty` (agent→space) / `npa:inverseProperty` (space→agent) — the role *predicate* (e.g. `gen:hasAdmin`, `gen:hasObserver`, both INVERSE).

It also carries one canonical `foaf:name` per agent (mirrored in, so no cross-repo join is needed), and convenience relation triples: `npa:isSubSpaceOf` / `npa:hasSubSpace`, `npa:isMaintainedBy` / `npa:hasMaintainedResource`, `npa:sameAsSpace`.

> **Read tier/role off the node — do not re-derive it.** The materializer stamps `npa:hasRoleType` (and `gen:hasRole`) onto every validated instantiation (nanopub-query #125 + #127). Earlier consumer queries instead recovered the tier by matching the role *predicate* against `npa:RoleDeclaration` rows in `npa:spacesGraph` — but declarations are **global and unscoped**, so a predicate (e.g. `gen:hasTeamMember`) declared at different tiers by different spaces collides, and the same predicate-holder gets classified at the wrong tier everywhere (this leaked observer-tier members into the "approved members" listing; see nanodash#498). Match on `npa:hasRoleType` on the `?ri` in the **state graph** instead.

`npa:spacesGraph` (the add-only extraction graph) is still needed for two things only: (1) the role's **display label** — join `gen:hasRole ?role` → `GRAPH npa:spacesGraph { ?rd npa:role ?role ; npa:viaNanopub ?roleNp }` → that nanopub's assertion, where the canonical label is `schema:name` (roles published via the role template carry `schema:name`) — in **either scheme**: new roles carry `https://schema.org/name` (the nanopub-java ≥ 1.93.0 recommendation, see the schema.org note under Important Notes), older ones `http://schema.org/name`, and since 2026-09-11 the six role-listing queries Nanodash pins in `QueryApiAccess.java` read both (`schema:name|schemas:name`, nanodash commit `67c53905`); a role query that reads only one scheme shows the bare word "role" for the other; and (2) **unvalidated / self-declared** claims, which extract into `npa:spacesGraph` but never reach the validated state graph (these have no `npa:hasRoleType` stamp — tier must be inferred from the declaration, with the global-collision caveat above).

To list everyone associated with a space and whether each is approved, tag the extraction-graph universe against the state graph:

```sparql
PREFIX npa:  <http://purl.org/nanopub/admin/>
PREFIX gen:  <https://w3id.org/kpxl/gen/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT ?agent ?name ?status WHERE {
  GRAPH npa:graph { <http://purl.org/nanopub/admin/thisRepo> npa:hasCurrentSpaceState ?g . }
  GRAPH npa:spacesGraph {
    ?ri a gen:RoleInstantiation ; npa:forSpace <SPACE_IRI> ; npa:forAgent ?agent .
  }
  BIND(EXISTS { GRAPH ?g { ?v a gen:RoleInstantiation ; npa:forSpace <SPACE_IRI> ; npa:forAgent ?agent } } AS ?hasV)
  BIND(EXISTS { GRAPH ?g { ?a a npa:AccountState ; npa:agent ?agent } } AS ?hasA)
  BIND(IF(?hasV, "approved", IF(?hasA, "tier-mismatch", "agent-unknown")) AS ?status)
  OPTIONAL { GRAPH ?g { ?agent foaf:name ?name } }
} ORDER BY ?status ?agent
```

`approved` = at least one of the agent's role instantiations passed tier validation; `tier-mismatch` = the agent is in the trust state but no instantiation for this space validated (granted by someone whose tier didn't qualify); `agent-unknown` = the agent has no trust-state account at all (self-declarations from outside the trust radius extract but never validate).

**Pending (introduced-but-unapproved) accounts** (nanopub-query, merged 2026-08-24). An agent who has published a key introduction but is not yet trust-approved has no `npa:AccountState` row, so every self-signed path used to resolve to nothing — a self-attested observer role never materialized and the agent's own view displays were filtered off their profile page. `AuthorityResolver.mirrorPendingAccounts` now writes **`npa:PendingAccountState`** rows into the space-state graph for such agents, stamped `npa:trustStatus npa:seen`:

```sparql
# render "pending" with a one-triple OPTIONAL alongside the approved-account lookup
OPTIONAL { GRAPH ?g { ?p a npa:PendingAccountState ; npa:agent ?agent ; npa:trustStatus ?pendingStatus } }
```

The class is deliberately **not** `npa:AccountState`: that class is the pubkey→agent identity binding all authority joins resolve through, so a bare `AccountState` from a self-asserted introduction would let anyone claim the authority of an agent holding a role. `PendingAccountState` fails closed at every join site, including published queries that cannot be retrofitted. Only *authoritative* introductions count (the declared key must be the key that signed the introduction), self-retraction is honoured, and agents/pubkeys with an approved account are skipped. The one thing a pending agent gains is the observer tier's `PUBLISHER_IS_SELF_PENDING` pass — a self-attested observer instantiation and their own view displays — never admin, maintainer or member rows. Can be disabled with `NANOPUB_QUERY_ENABLE_PENDING_ACCOUNTS`; Nanodash surfaces these agents with a pending-approval banner and offers the approve action to every tier, not only admins.

The `/spaces` (HTML) and `/spaces.json` (JSON) routes list every known space ref with its `spaceIri` and `rootNanopub`.

**The `trust` repo.** Mirrors the registry's agent ↔ approved-pubkey mapping. Same pointer idiom with `npa:hasCurrentTrustState`. "Approved" means `npa:trustStatus` ∈ `{npa:loaded, npa:capped, npa:toLoad}` — **not** "anything that isn't skipped". `npa:capped` (approved since nanopub-query 1.30.2) is an account a quota-enforcing registry has stopped loading more nanopubs from; it is still approved, so a query that matches only `loaded` and `toLoad` drops it. `npa:toLoad` comes only from registries older than nanopub-registry#119; `npa:skipped` means *explicitly rejected* by the trust calculation, and there are several transient statuses in between.

```sparql
PREFIX npa: <http://purl.org/nanopub/admin/>
ASK {
  GRAPH npa:graph { <http://purl.org/nanopub/admin/thisRepo> npa:hasCurrentTrustState ?g . }
  GRAPH ?g { ?s npa:agent <AGENT_IRI> ; npa:pubkey "<PUBKEY_HEX>" ; npa:trustStatus npa:loaded . }
}
```

**SPARQL gotchas** when writing these queries (all of them bit real consumers):

1. `GRAPH ?x { OPTIONAL { ... } }` silently drops the *entire row* when the optional pattern is unmatched (RDF4J quirk). Pull the `OPTIONAL` outside the `GRAPH` wrapper: `OPTIONAL { GRAPH ?x { ... } }`, one block per optional triple.
2. Resolving the `hasCurrentSpaceState` / `hasCurrentTrustState` pointer inline is correct and atomic, but for *heavy* queries (multiple cross-graph joins plus a `UNION` under `GRAPH ?g`) RDF4J's planner can time out (504 after 60s) even though the same query with a hardcoded graph IRI returns instantly. Keep consumer queries simple; if one is heavy, resolve the pointer in a separate `SELECT ?g {...}` request and substitute the IRI as a constant (you give up atomicity across a rebuild during that window).
3. **An `||` chain of equalities inside a `SERVICE` join can drop rows.** `filter(?tier = gen:AdminRole || ?tier = gen:MaintainerRole || ?tier = gen:MemberRole)` inside `service <…/repo/spaces> { … }`, joined with outer bindings, returned **no** rows for member-signed templates while admin-signed ones were listed. The same filter run directly on `/repo/spaces` was right. Write such gates as `?tier in (…)` or with a `values` block. This hid the Consilience templates from 🧩 Maintained templates until 2026-12-02. Several published queries still carry the `||` form, so when a member-signed row is missing from a gated listing, try this rewrite first.
4. **An `OPTIONAL` joined on a variable that a row leaves unbound becomes a cross join.** `optional { service <…/repo/trust> { … ?signer foaf:name ?name } }` multiplied each row whose `?signer` was unbound (an old nanopub without `npx:signedBy`) by every named agent, about 683 times. Bind a value that is always there first, `bind(coalesce(?signer, <urn:no-agent>) as ?key)`, and join the optional on `?key`. The same happens without `SERVICE`: `optional { graph ?i { ?maybeUnbound nt:hasLabelFromApi ?l } }` binds the unbound variable to every labelled term, and `optional { { select ?k … } filter(?k = ?maybeUnbound) }` gave every row every row of the sub-select (300 × 23). Nest such a lookup inside the optional that binds the variable, or coalesce the variable as above.

Note: these repos materialize only from the **live** network — a nanopub published to the test server will not appear in the live `spaces`/`trust` state.

#### Creating space, role, membership, and maintained-resource nanopubs

Spaces, roles, and memberships are ordinary nanopubs created with the standard workflow below (write the TriG, sign, publish) — they just use the `gen:` vocabulary (`<https://w3id.org/kpxl/gen/terms/>`) in their assertions, and the live server materializes them into the `spaces` repo automatically once published. Existing assertion templates (tag **"Spaces"**) cover every case below and are already in [assertion-templates/](assertion-templates/); prefer replicating the template's assertion shape (or use the Nanodash publish-URL form above) over inventing triples. Pick a Space/role for IRI fields via the lookup API `find-things?type=<gen-type>` (the `RAom4OoQ…` endpoint, as for any `GuidedChoicePlaceholder`).

| To create… | Assertion shape | Template |
|---|---|---|
| **A Space** | `<space> a gen:Space, gen:<Type>` (Type ∈ `Alliance`/`Community`/`Division`/`Group`/`Organization`/`Outlet`/`Program`); `rdfs:label`; `dct:description`; `<space> gen:hasAdmin <agent>` (≥1, and name the agent who signs among them; see the authority model below); `<space> gen:hasRootDefinition <thisNP>` (self-referential for a new space — `this:` in the temp form; the original root's URI when superseding); optional `<space> owl:sameAs <altIri>`. Space IRI under `https://w3id.org/spaces/`; `npx:introduces <space>`. | `RAcugsVig8X6mndX3ATG5aQCLaD6ewi96ruMki8IMRQ4s` (open-ended, 2026-11-18 head of the chain `RAgrIys3…` → … → `RA0t4bKm…`; time-limited: `RAXjF-aWiva6tzrLFJq0hxMdF_uHAmb_jBHm9xq-OWQew`). Both offer an optional `gen:hasPartDefinitionTier`. |
| **An extra admin** | `<space> gen:hasAdmin <agent>` | `RAK6CEkIak9jrZeaUo9CBN7aOu7J4wx6ADX2Hjzdge_n0` |
| **A member role** | embedded role IRI: `<role> a gen:SpaceMemberRole` (+ optional tier subclass `gen:MaintainerRole` / `gen:MemberRole` / `gen:ObserverRole`; observer is the default when no tier is declared; `gen:AdminRole` is reserved for the built-in admin role); `rdfs:label`; `<role> gen:hasRegularProperty <prop>` (agent→space) and/or `gen:hasInverseProperty <prop>` (space→agent). Nanopub type `gen:SpaceMemberRole`. | `RAuUAdXWlPCa0EXwpUTwmGr81mE1O-mDYgUR0hW629UgM` (head; the older `RAJJ-AsT…` lacks the tier chooser and would yield observer-tier roles) |
| **Attach a role to a Space** | `<space> gen:hasRole <roleIri>` | `RAyYZDxk3OE4LiT2wLsQ_ubfNKth1CpZewJKMd4Ve1-zI` |
| **Grant a role to an agent** (role instantiation) | one triple using the role's *regular* property (agent→space, e.g. `<agent> <http://www.wikidata.org/entity/P463> <space>`) or *inverse* property (space→agent, e.g. `<space> gen:hasObserver <agent>`); **custom predicates additionally need a direction pin — see below** | membership `RA4eg0fGov3swvzHmDnKvDnydNezNwCH9g6uPsA9GJ2Mo`; observe `RAs3LMTf4JLXDUGCi1MjT2448aJQE3aatSgkapNwgdgHY` |
| **A maintained resource** | `<resource> a gen:MaintainedResource`; `rdfs:label`; `dct:description`; `<resource> gen:isMaintainedBy <space>`; optional `gen:hasNamespace`. | `RAw91C9LMpYXs1IJd3iAFOv-_x8XlkEOhWUbYtv8nNFmk/template` (embedded identity, derived from `RA4HQBKl…`; the one the space About tab's "add maintained resource" opens; its `resource` field mints under `~~SPACE~~/r/`. The older chain `RAadceLO…` → `RAuoIiBP…` is legacy, but `RAuoIiBP…` has no dynamic prefix, so it is the one to use for listing an existing IRI such as a view's or template's version-independent IRI, which a dynamic prefix won't take pre-filled) |
| **A sub-space link** | `<child> gen:isSubSpaceOf <parent>` (embedded in the Space nanopub or standalone single-triple assertion) | — |
| **Revoke a role from an agent** | embedded node: `<rev> a gen:RevokedRoleInstantiation ; gen:forSpace <space> ; gen:forAgent <agent> ; gen:hasRole <role>` (use `gen:AdminRole` to revoke adminship — the admin tier has no per-role IRI, so one shape covers every tier). Nanopub type `gen:RevokedRoleInstantiation`. **See the revocation rules below.** | `RAydltm6asCrT7-7DNHBG8_ZdLwcEpMAdXb-NivnFb4n8` |
| **Detach a role from a Space** | `<space> gen:detachedRole <role>` — the stative antonym of `gen:hasRole`, keyed on `(space, role)`. Admin-authored and latest-wins against **direct *and* preset-derived** attachments, so it removes the role's availability and cascades to every instantiation anchored on it. | `RALInvWoYfwoQM9p750NGsyMzWkpzRLpTYg6hHIfvT7aQ` |
| **A preset** (a reusable bundle of default views and roles) | `<preset> a gen:Preset`; `dct:isVersionOf <preset>` (embedded version + introduced version-independent IRI, exactly like resource views); `rdfs:label`; optional `dct:description`; `gen:appliesToInstancesOf` (≥1, same values as for views); bundled content (each optional, repeatable): `gen:hasTopLevelView <view>`, `gen:hasView <view>`, `gen:hasRole <role>`. | `RAn9HYIXoUoU3b_FeSjIxScERALZf2P-Y7zF3dc3cKew8` (supersedes `RAqIxIZfZ…`; a second "Publishing a preset" chain exists, head `RABpUJAx7-fLIj3VXwZdS_jRPFS-DVml8Brgfd5ls0mPU`) |
| **A preset assignment** | `<assignment> a gen:PresetAssignment` plus `gen:ActivatedPresetAssignment` (default) or `gen:DeactivatedPresetAssignment`; `gen:isAssignmentOfPreset <preset>` (a specific preset **version**); `gen:isAssignmentFor <resource>`. Identity is the `(preset, resource)` **pair**, *preset* meaning the version-independent IRI the assigned version declares with `dct:isVersionOf` — not the nanopub URI and **not the version** (changed in nanodash 5.14.0, #698; before that the pair keyed on the version itself, which let two versions of one preset sit on a resource at once). To deactivate, anyone authorized publishes a *new* nanopub re-describing the pair with the deactivated type (works across signing keys); latest-wins by publication time. Assigning a **different version of the same preset** now replaces the earlier assignment rather than competing with it, which is what makes "update to a newer preset version" expressible. Presets still never auto-update: the assignment pins a version, and adopting a newer one stays an explicit, admin-signed act. The listing queries surface whether a newer version of the assigned preset exists — restricted to versions published by the **same agent**, so an unrelated agent cannot advertise a version of someone else's preset — and the assigned-presets views carry an "update to latest version" entry action that pre-fills the assignment form with it. | `RAO-jqiKLz-U_NpAOmWncQ5SbBvlJPAo_suI3YTBZivvs` |

**Custom role predicates need a direction pin — grants are silently dropped without one.** Nanopub Query's `SpacesExtractor` processes each grant nanopub in isolation, so it must resolve the role predicate's direction (which side of the triple is the space and which the agent) from the nanopub alone. It knows the direction only for a **hardcoded set** of predicates (`gen:hasAdmin`/`hasObserver`/`hasGuest`/`hasHost`/`hasMaintainer`/`hasProjectLead`/`hasTeamMember`/`plansToAttend`, Wikidata P463/P710/P823/P1344, and the 3pff participation set — `BackcompatRolePredicates` in nanopub-query). A grant using **any other predicate** (e.g. `schema:organizer`, `seo#hasProgramCommitteeMember`) is **strictly dropped** — it never even reaches `npa:spacesGraph` — unless its **pubinfo** carries a direction pin:

```turtle
# in pubinfo of the grant nanopub
<http://schema.org/organizer> a gen:InverseRoleProperty .   # space→agent triple
# or: <pred> a gen:RegularRoleProperty .                    # agent→space triple
```

When authoring the **assignment template** for a custom role, declare the pin as an `rdf:type` on the predicate node in the template's *assertion* (e.g. `<http://schema.org/organizer> a gen:InverseRoleProperty ; rdfs:label "has organizer"`) and set `nt:hasTargetNanopubType gen:RoleInstantiation` on the template — Nanodash lifts the pin into each published grant's pubinfo and stamps the type (see the helper template `RAsqolfAXZDg8b7L4p9tsLIAvt2WCnIbhcK--3IOMDaZI` as the reference shape). When **hand-authoring** a grant in TriG, put both the pin and `npx:hasNanopubType gen:RoleInstantiation` in pubinfo directly. (The live helper template pins `http://schema.org/organizer` — the pre-2026-08-27 schema.org scheme; keep it, and see the schema.org note under Important Notes before choosing a scheme for a *new* predicate.) Grants published *before* the pin was in place stay invisible and must be republished. The pin only governs extraction; the role declaration's own `gen:hasRegularProperty`/`hasInverseProperty` remains the validation authority, so a wrong pin can surface only as an unvalidated row, never a validated one.

**Authority model — what actually takes effect.** A syntactically valid nanopub still has to pass an authority check before it appears in the validated state; otherwise it shows as `tier-mismatch`/`agent-unknown` in the query above. The grant rules form a downward chain (admin > maintainer > member > observer):

- The admin(s) named in a Space's **own root definition** are the trust seed — admins by construction. Any *additional* admin (`gen:hasAdmin` published separately) only validates if the publisher is already an admin of that space.
- **The signer of the root definition is a root admin too, named or not** (nanopub-query #290, merged 2026-12-16, in the first release after 1.31.2; an existing state graph picks it up with its next full build). The agent whose trust-approved key signed the root definition can retract it with that key and so always had the power over the space; the rule gives them the role that goes with it. Naming the signer with `gen:hasAdmin` stays the best practice, because the definition then says by itself who its admins are, also to an instance that runs an older release. What follows from the rule:
  - **Filling in a template that fixes the admins makes you a permanent admin of that space.** "Adding an Incubator office hour" (`RA45pL3A…`) names three admins and none of them need be the person at the form. To set a space up for others without staying its admin, have one of them sign the root definition.
  - **A key that is approved for nobody implies nobody.** A root definition signed with a pending or unknown key has only its named admins, as before.
  - **Only the root definition counts.** A later definition of the space (`gen:hasRootDefinition` pointing at the root) gives its signer nothing.
  - In the space-state graph the unnamed signer has an ordinary admin row (`gen:RoleInstantiation`, `npa:viaNanopub` the root definition) and a marker `<spaceRef> npa:hasImpliedRootAdmin <agent>`; a signer who is also named gets neither, the named row covers them. Nanodash reads admins from those rows and needed no change.
- A `gen:hasRole` attachment and a `gen:isMaintainedBy` declaration validate only when published by an **admin** of the space.
- A role grant (instantiation) validates when published by someone whose tier is at or above the role's tier: admin can grant any tier; maintainer can grant member/observer; member can grant observer; **observer is the default tier** and is the only one an agent may **self-attest** (publisher == the agent being granted).
- Authority is resolved via the signing **pubkey** mapped through the current `trust` state, not via the self-declared `npx:signedBy`. When superseding a Space definition, keep the same Space IRI (it is the space's identity).
- Preset assignments and view displays take effect on a page only when published by an agent with authority over the target: admins/maintainers for a space or maintained resource, the user themselves for a user page. Preset-supplied views and directly-attached view displays share **one pool** and override each other latest-wins in both directions — a later individual `gen:ViewDisplay` can deactivate a preset-borne view, and a later preset assignment can override an earlier standalone view display.

**Roles can be taken away — a grant is not permanent.** Revocation (nanopub-query #129, wired into Nanodash's space *About* tab as per-row "revoke role" / "detach role" actions on 2026-08-25) is **not** `npx:invalidates` — that stays for nanopub-level undo. It is a *key-level negative*, active by default and resolved by **authorization-scoped latest-wins** on `dct:created`, exactly like `gen:DeactivatedPresetAssignment`:

- A `gen:RevokedRoleInstantiation` negates the `(space, agent, role)` key **however the role was granted** — a different agent may revoke a grant they did not publish, and a revocation never materializes as a state row: it is consumed as a suppression filter in the tier where the key is bound.
- **Who may revoke** (the revoker must hold a tier *strictly higher* than the target, or be the target): admin revokes any non-admin; maintainer revokes member/observer; member revokes observer; the assignee may always revoke their own role (self-leave, any tier). Admin revocation additionally requires an admin of the same space, or self-leave.
- **Root admins are exempt.** An agent named in the space's own root definition (`npa:hasRootAdmin`), and from nanopub-query #290 on its signer (`npa:hasImpliedRootAdmin`), cannot be revoked at all — the exemption overrides even self-leave, so a space can never be left admin-less.
- Ordering is `dct:created`, tie-broken by IRI string, so a re-grant published *after* a revocation restores the role. Role IRIs are version-pinned, which is why revoking targets the exact role IRI the grant used.
- When **querying** roles, membership, or authority, remember that a raw `gen:RoleInstantiation` count over-reports: the validated space state already has revocations applied, but a query written directly against grant nanopubs does not.

**Space-governed definition versions (views & templates).** A definition's **version-independent IRI** (its `dct:isVersionOf` target) can be declared a maintained resource of a space (`<resource> a gen:MaintainedResource ; gen:isMaintainedBy <space>`, admin-gated, via the maintained-resource template above — a namespace is not needed). A version that then declares both `dct:isVersionOf <resource>` and `gen:governedBy <space>` resolves **space-based**: the canonical version is the newest non-invalidated one of that `(resource, space)` pair whose nanopub `npx:embeds` the instance and is signed by a **current member+** (admin/maintainer/member, not observer) of the governing space. Resolve it via:

```bash
curl -sL "https://w3id.org/np/l/nanopub-query-1.1/api/RAyB49tPLdgMjwmG9alOjtK2wSvxLGPunfncFk57elB-Q/get-latest-governed-version?kind=<KIND-URI>&space=<SPACE-URI>&pin=<PINNED-NANOPUB-URI>"
```

`pin` is the nanopub URI of the version a reference points at. The result has at most one row (`version`, `date`, `np`, `mode`); `mode` says which rule applied: `governed` (the space maintains the resource) or `supersedes` (it doesn't; see below). The query is type-agnostic (views, templates, and any future definition type following the embeds/isVersionOf/governedBy convention); its `kind=` parameter is a wire name for the version-independent IRI. Nanodash up to 5.15.0 uses its predecessor `RAPSWgzHef9bIJyCoLodFH-BWtlESf1jIstEb0kn4B5Cw`, which takes only those two. Notes:

- **No `npx:supersedes` needed**: governed versions float purely by publication time and space membership, so a *different* member can publish the next canonical version — the escape hatch for definitions whose original signing key is unavailable. If the space maintains the resource but no current member has a version, the result is empty and the caller keeps its pinned version (the pin is the floor).
- **`gen:governedBy` has no effect until the space maintains the resource**, and versions signed by non-members are skipped. Until then the pinned version resolves like an ungoverned one, along its own same-key supersedes chain, by the same rule as `get-latest-version-of-np` (a chain that has forked into several heads resolves to nothing). Making the space maintain it is what lets its members publish the next versions; it also lists it in the space's maintained templates and views and gives it a maintained-resource page. A space's About tab lists the version-independent IRIs of governed versions that it doesn't list as maintained resources yet at the top of its "📦 Maintained resources" list, marked "⏳ not listed yet" (view `RAtHC69tr1DcG-PprssLWag0ZyisFjlDqSdANo4IkkFVs`, query `RAO62l9Kq10F06ZqD6TG2sB20DDABCpkEfIzaGJTdGgmI/list-maintained-and-not-yet-listed-resources`, nanodash#734; that query mints the name a not-yet-listed resource is proposed under, so it is what keeps new maintained-resource names free of the word "kind"). An admin lists one with "✔ list as maintained resource...", which declares it a maintained resource of the space, or dismisses it with "✖ dismiss...", which records an `npx:disapprovesOf` verdict with the "Approving or disapproving of a nanopublication" template and only takes that version off the list (only admins' verdicts count, the latest wins). The space's "🧩 Maintained templates" and "🖼️ Maintained views" listings mark the same resources as "⏳ not listed yet" and offer the same list action. To pre-fill an existing IRI, such actions use the prefix-free "Defining a maintained resource" version `RAuoIiBPtkpMCALeI5AWNlQHoXdBfqZwqj_sVHiBGbfQo` with a locked `!resource` mapping: the governed version mints under `~~SPACE~~/r/`, and Nanodash ignores a pre-filled IRI for a field with a dynamic prefix. `check --network` notes a governed version whose version-independent IRI the space does not maintain (see *Checking a nanopub against its templates and against the network* above).
- **Governed resolution also needs a trust-approved signer.** A member whose key introduction is still *pending* (introduced, not yet approved with `npx:approvesOf` by an approved account) does not count: its governed versions are skipped and the older version by an approved member keeps winning, with no error anywhere. Seen 2026-09-11 with a freshly introduced bot that already held a member-tier role: have the owner publish an `npx:approvesOf` of the bot's introduction before relying on its governed versions, or sign that version with the owner key in the meantime.
- **Up to Nanodash 5.15.0, a resource the space doesn't maintain freezes the pin.** There, the predecessor query returns nothing for such a resource, and Nanodash then keeps the exact version referenced, ignoring even same-key `npx:supersedes`, for views and templates alike. nanodash#732 fixed this (merged 2026-09-24, in the first release after 5.15.0). The server-side view-display listing queries still show such a pin as is; rendering does not depend on them. So have the space maintain the resource before, or together with, publishing the first governed version.
- **Never re-mint the version-independent IRI on a later version.** A new version keeps it (and `npx:introduces` it again). A version with a new one starts a separate line that governed resolution of the earlier versions does not see. Having a space maintain that accidental IRI would then pin every reference to it, so republish with the original instead. `check --network` notes a governed version whose version-independent IRI differs from the version it supersedes.
- **Moving a maintained resource to another space** re-gates what is shown about it, and for templates it can drop views:
  - **Member-gated views go empty unless the contributors hold roles in the new space.** Such queries resolve the space through `npa:isMaintainedBy` in the current state, so a new maintained-resource declaration naming another space re-gates every row to that space's member+ keys at once. The page keeps its panels, because the displays were signed by admins of the new space, but their rows disappear. When `spaces/biochementity/r/vocabulary` moved to `spaces/peh-vocs` on 2026-11-18, 🏷 Classes dropped from 965 rows to 0: the classes were signed by a bot whose roles existed only in the old space. It came back to 932 rows once the auto-approved helper role was attached to the new space and granted to the bot, with a direction pin. Before moving, tally the signers on the type repo by public key and give them roles in the target space first.
  - **List a template with "Listing a template as a maintained resource"** (`RA8x10ZUeKboFh1DpTeAWXuzGY5RoukonyzLa2rqqMPtA`), not with the plain "Defining a maintained resource". The listing embeds a preset assignment of the maintained-template preset (`RAsfqb0N…/maintained-template-preset`: 📋 Template info, 🕓 Version history and the latest nanopubs made from the template), which gives a template page its views and its "Use this template" link. A plain re-listing carries none, and retracting the old listings retracts their preset assignments with them. That is how Mitja Zdouc's five natural-product templates lost those views when they moved from `spaces/zdouclab` to `spaces/nps4nps` on 2026-12-11; standalone preset assignments restored them on 2026-12-13.
- Governance is opt-in per version; versions without `gen:governedBy` keep the ordinary supersedes/same-key resolution.

### 2. Check the user's profile

Before creating the TriG file, read `~/.nanopub/profile.yaml` to get the user's ORCID:

```bash
cat ~/.nanopub/profile.yaml
```

If `orcid_id` is missing or empty, warn the user: with no ORCID in the profile and no `-s` on the command line, `sign` has no signer to record and aborts with `No valid signer specified. Use either: -s or --profile !`. Ask the user to add their ORCID to the profile before proceeding (or pass the intended signer explicitly with `-s`).

### 3. Create the TriG file

Write the nanopub directly as a TriG file in `tmp/`. Use a placeholder base URI with a trailing slash — the `sign` command will replace it with the trusty URI everywhere.

Get the current UTC timestamp by running:

```bash
date -u +"%Y-%m-%dT%H:%M:%SZ"
```

Template:

```turtle
@prefix this: <http://purl.org/nanopub/temp/np001/> .
@prefix sub: <http://purl.org/nanopub/temp/np001/> .
@prefix np: <http://www.nanopub.org/nschema#> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix npx: <http://purl.org/nanopub/x/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix orcid: <https://orcid.org/> .
@prefix prov: <http://www.w3.org/ns/prov#> .
# ... add any domain-specific prefixes needed for the assertion ...

sub:Head {
  this: a np:Nanopublication ;
    np:hasAssertion sub:assertion ;
    np:hasProvenance sub:provenance ;
    np:hasPublicationInfo sub:pubinfo .
}

sub:assertion {
  # ... assertion triples ...
}

sub:provenance {
  # Use one or both depending on the origin of the assertion content:
  # If content was derived/extracted from an external source:
  # sub:assertion prov:wasDerivedFrom <source-url> .
  # If the user authored the content:
  # sub:assertion prov:wasAttributedTo orcid:USER-ORCID .
  # If both (e.g. user modified content from an external source), include both triples.
}

sub:pubinfo {
  this: dct:created "TIMESTAMP"^^xsd:dateTime ;  # ← replace with current UTC time
    rdfs:label "short human-readable label" ;  # can be omitted if an introduced resource already has an rdfs:label in the assertion
    dct:creator orcid:USER-ORCID ;
    dct:license <https://creativecommons.org/licenses/by/4.0/> .
    # only if the nanopub supersedes an earlier one *on the network it is published to* (same signing key as the original; see step 7):
    # npx:supersedes <original-nanopub-uri> .
    # only if the nanopub introduces a concept/resource as its main element:
    # npx:introduces <main-element-IRI> .
    #   first version: sub:name. A version that supersedes: the full IRI the earlier version
    #   introduces, here and in the assertion, never sub:name again (see "Introduced vs embedded resources").
    # only if created at a specific tool instance (e.g. nanodash):
    # npx:wasCreatedAt <https://nanodash.knowledgepixels.com/> .
    # Always add template links (do NOT skip these):
    # nt:wasCreatedFromTemplate <assertion-template-uri> .
    # nt:wasCreatedFromProvenanceTemplate <provenance-template-uri> .
    # nt:wasCreatedFromPubinfoTemplate <pubinfo-template-uri1>, <pubinfo-template-uri2> .
    #   For provenance and pubinfo like the ones above, unless a more specific template fits, these are:
    #   provenance  https://w3id.org/np/RA7lSq6MuK_TIC6JMSHvLtee3lpLoZDOqLJCLXevnrPoU  "Attributed to myself/others"
    #   pubinfo     https://w3id.org/np/RACJ58Gvyn91LqCKIO9zu1eijDQIeEff28iyDrJgjSJF8  "License"
    #               https://w3id.org/np/RA-N4_kFxcruvBTlo1yJv29E4SLOXsx5KO_th69PprMrA  "Creator"
    #     plus, when used: RAoTD7udB2KtUuOuAe74tJi1t3VzK0DyWS7rYVAq1GRvw "Supersedes previous version",
    #     RAKc76yHLDbloE6ObluzYQsfX37v6qrZXbYeIKpe8-YUo "Change note", RA7NZ9N1vb-mbTo6pOyR14fdbQ8PpFtJHTY3UBPb6vMh4 "Derived".
    #   Never RA-yPZEY… or RA4o9JqS…: those are assertion templates for making templates.
}
```

**Filling a template instead of writing the TriG by hand** (`fill`, nanopub-java ≥ 1.98.1). When the nanopub is an instance of a published assertion template — a view, a query, a record of a project's own template — the CLI can build it from the template and the values of its placeholders, as Nanodash's publish form does. The request has the parameters of a Nanodash publish link, given as a JSON object (or as the link itself):

```bash
java -jar "$JAR" fill -o tmp/<name>.trig tmp/<name>-request.json
```

```json
{
  "template": "https://w3id.org/np/RAUjRuAqit4GDeQ71wPBAobvYeh09iSCn4L2p0EANmj_M/templateVersion",
  "param_view": "question-answers-view",
  "param_viewKind": "question-answers-view-kind",
  "param_viewType": "https://w3id.org/kpxl/gen/terms/TabularView",
  "param_label": "Answers to a question",
  "param_title": "💬 Answers",
  "param_query": "https://w3id.org/np/RAyY2JeWnqAmSioEThYeWoxuH3Mq2y0sCOnV4IOi9otOA/get-answers",
  "param_appliesToClasses": "http://schema.org/Question",
  "param_appliesToClasses__1": "https://schema.org/Question",
  "param_structuralPosition": "4.2.answers",
  "creator": "https://orcid.org/0000-0000-0000-0000",
  "creator-name": "Example Person"
}
```

- `param_<name>` is the value of the placeholder with that local name (`show-template.py` prints the names). A placeholder with a value of its own in each repetition of a statement takes `param_<name>` for the first, `param_<name>__1` for the second, and so on. `prtemplate` with `prparam_<name>`, and `pitemplate1` with `piparam1_<name>` (then `pitemplate2` …), name other provenance and pubinfo templates. Without them the nanopub gets what the form gives by default: attribution to the creator (`RA7lSq6M…`), the creator and the CC BY 4.0 license. Without `creator` the ORCID of `~/.nanopub/profile.yaml` is used. The full parameter list is in nanopub-java's [`docs/quick-start/cli.md`](https://github.com/Nanopublication/nanopub-java/blob/master/docs/quick-start/cli.md).
- The result is an **unsigned** nanopub under a temp URI with everything the templates call for: the template links, `npx:introduces` and `npx:embeds`, the nanopub types and the label. Continue with step 4 as for a hand-written file.
- **A new version starts from the request of the current one:** `fill --request-of <nanopub-uri-or-file>` prints it as JSON. Change the values, add `"supersede": "<nanopub-uri>"`, and fill. The IRIs the earlier version introduces are kept, so the re-mint mistake cannot happen this way. With `"derive"` instead, nothing is kept and the result is a nanopub of its own, linked with `prov:wasDerivedFrom`. Nothing else is read from the earlier version: a value that is not in the request is not in the new version. A nanopub that does not comply with its templates has no request: `--request-of` then lists what `check-template` finds instead. For one that complies it prints that check's warnings to standard error, since they can point to content the templates say nothing about, which is then not in the request either.
- A request that cannot be filled gives `CANNOT FILL: <request>` with the reasons, one per line (`The statement st21 of the assertion template lacks a value for 'param_title' (title to be shown as table header)`), writes nothing, and ends with exit code 1. Parameters that would have the form read values from elsewhere (`use`, `fill-query` and the like) are refused.
- **No lookups.** The form fetches labels for terms picked from an API and writes them into the nanopub (`nt:hasLabelFromApi`) and into its label; `fill` does neither, so a label built from such a term has the IRI's short name in it. Fix it in the file before signing where it matters.

Whatever a template does not cover is still written by hand, and a filled file can be edited before signing like any other; run `check-template` on it afterwards.

**When the user supplies a schema, every assertion triple must be an edge in it.** This applies to nanopubs and assertion templates alike, whatever form the schema takes: a diagram, OWL, SHACL, LinkML, or an existing template. Treat it as a closed list of allowed links: each triple's *(subject class, predicate, object class)* must match a link the schema draws or declares *between those classes*.

- **Never shortcut a path.** If the schema links A → B → C, do not add a direct A → C triple, even when a predicate with a fitting name exists. Keep the intermediate node. Example (nanopub-skill#6): the schema had `Gene ← sosa:hasFeatureOfInterest — Sample — sosa:isSampleOf → Dataset`, and the generated template added `Dataset biolink:has_gene Gene`, which the schema never drew.
- **A property being declared in the ontology does not let you use it anywhere.** OWL files built from large vocabularies (Biolink, schema.org, SIO) declare far more properties than the model uses, and many have no `rdfs:domain`. In OWL a missing domain means "unconstrained", not "allowed between any two classes of this model". `has_gene` above has no domain and appears only in a restriction on `SequenceVariant`. If the user gave a diagram or a written model as well, that is the spec, and the OWL file is only where its terms are defined.
- **Before writing the TriG, list the links you will use** in a short table (subject class | predicate | object class | where in the schema), and show it to the user for a non-trivial model. Drop any row you cannot point to a source for, or ask about it.
- **If the data seems to need a link the schema lacks, ask.** Don't add it on your own: once the nanopub is published the link can't be edited away, and it reads as part of the user's model.

### 4. Validate and sign

First, ensure the nanopub CLI jar is available. If not already present, download the latest release from Maven Central into `~/.nanopub/lib/`, the folder nanopub-java's own installer uses, so one copy serves every project:

```bash
NP_VERSION=$(curl -s "https://repo1.maven.org/maven2/org/nanopub/nanopub/maven-metadata.xml" | grep -o '<release>[^<]*</release>' | sed 's/<[^>]*>//g')
JAR="$HOME/.nanopub/lib/nanopub-${NP_VERSION}-jar-with-dependencies.jar"
if [ ! -f "$JAR" ]; then
  mkdir -p "$HOME/.nanopub/lib"
  curl -fL -o "$JAR.part" "https://repo1.maven.org/maven2/org/nanopub/nanopub/${NP_VERSION}/$(basename "$JAR")" && mv "$JAR.part" "$JAR"
fi
```

Shell variables may not carry over from one command to the next; if `$JAR` is unset in a later command, set it again with the first two lines.

**Validate** the TriG file before signing to catch structural errors early:

```bash
java -jar "$JAR" check tmp/<name>.trig
```

**Refresh the timestamp, then sign** with the default user key (from `~/.nanopub/profile.yaml`). Always run both commands together, every time a file is signed, including when re-signing a file after edits:

```bash
java -jar "$JAR" udtime -o tmp/<name>-dated.trig tmp/<name>.trig
java -jar "$JAR" sign -o tmp/<name>-signed.trig tmp/<name>-dated.trig
```

To sign with a **specific key** (e.g. for a bot identity):

```bash
java -jar "$JAR" udtime -o tmp/<name>-dated.trig tmp/<name>.trig
java -jar "$JAR" sign -k ~/.nanopub/<bot>_id_rsa -s <bot-IRI> -o tmp/<name>-signed.trig tmp/<name>-dated.trig
```

`udtime` sets the nanopub's own `dct:created` (on `this:` in pubinfo) to the current time and leaves everything else alone, including any `dct:created` in the assertion. The timestamp written in step 3 goes stale as soon as the file is edited and signed again later, and the nanopub then goes out backdated (nanopub-skill#8). Running `udtime` as part of signing makes refreshing it automatic instead of something to remember. Keep editing `tmp/<name>.trig`: `udtime` rewrites its output without comments, which is why it goes to a separate `-dated` file. **Never give `udtime` the same file as input and output**: up to nanopub-java 1.95.1 that empties the file.

**Batch form.** Both commands take several files in one call, which saves a JVM start per file. Without `-o`, `udtime a.trig b.trig` writes `updated.a.trig` and `updated.b.trig`, and `sign updated.a.trig …` writes `signed.updated.a.trig` …; read each signed file's trusty URI off its own first line. Neither command has a help flag: `udtime -h` takes `-h` for a file name and leaves an empty `updated.-h` behind. A file published more than an hour after it was signed gets "Nanopub creation time is older than one hour" from `publish`. That is informational, and the nanopub is published; run `udtime` and `sign` again first if the timestamp should be the time of publication.

From **nanopub-java 1.94.0** `sign` no longer creates or truncates the `-o` file before signing, so a run that fails (an unparseable SPARQL, an ill-typed literal, a missing signer) leaves any previous output intact instead of replacing it with an empty file. On older jars a zero-byte `-signed.trig` is the tell-tale of a failed sign; on 1.94.0 a **stale** one is, so check the timestamp rather than the existence of the file when a sign command errors.

`-s` sets the signer IRI recorded as `npx:signedBy`; without it, `sign` uses the `orcid_id` from the profile, which would attribute a bot-key-signed nanopub to the profile owner. The signer is usually an ORCID or a published agent IRI, but it may also be a sub-IRI of the nanopub being signed, given under its temp URI — see [self-signed introductions](#sign-and-publish-the-introduction).

**After signing, always verify** that `npx:signedBy` is present **and is the expected signer** before publishing — the user's ORCID by default, or the agent IRI when signing as an agent with `-s`:

```bash
grep "signedBy" tmp/<name>-signed.trig
# Compare against the expected ORCID (the sign command copies it verbatim from profile.yml):
grep "orcid_id" ~/.nanopub/profile.yaml
```

If `npx:signedBy` is absent, no signer reached the signature. Stop, add the ORCID to `~/.nanopub/profile.yaml` (or pass `-s`), and re-sign.

If `npx:signedBy` is present but is a **placeholder or wrong ORCID** — in particular the all-zeros `orcid:0000-0000-0000-0000` (the value the Python `nanopub` library writes when it installs its "Python test" profile, which silently overwrites `~/.nanopub/profile.yml`) — **stop, do not publish.** The `sign` command stamps `npx:signedBy` from `profile.yml`'s `orcid_id`, so a bad profile produces correctly-key-signed but mis-attributed nanopubs. Restore the profile (the correct values are kept in `~/.nanopub/profile.yml.bak` and the ORCID alone in `~/.nanopub/orcid`), then re-sign.

**Then check the signed file against its templates and against the network**, every time, also after re-signing:

```bash
java -jar "$JAR" check-template tmp/<name>-signed.trig
java -jar "$JAR" check --network tmp/<name>-signed.trig
```

Both have to end with exit code 0 before the result is presented to the user (step 7); pass on their warnings and notes with it. What they report, how to check against a template that is not published yet (`-t`), and the registry list a file for the test server needs are described under *Checking a nanopub against its templates and against the network*. Both also run on the unsigned file, which gives the same findings earlier, apart from the comparison of signing keys.

### 5. Test query template nanopubs before publishing

If the nanopub contains a grlc query template (i.e. has a `grlc:sparql` predicate in its assertion), **always test it before publishing** using the unpublished query testing method described in the "Querying nanopubs via Nanopub Query" section above. Verify the results look correct before proceeding to publish.

**The SPARQL must parse, or the nanopub cannot be signed** (nanopub-java 1.94.0, 2026-09-01). A nanopub cannot be edited after the fact, so a grlc query whose SPARQL is broken is broken permanently. `sign` and `publish` now run the same `SPARQLParser` that executes the query and **refuse** the nanopub — `Nanopub has invalid SPARQL and cannot be signed: …` — while `check` reports it as an issue (a `WARNING: TRUSTY NANOPUB WITH INVALID SPARQL` for one already signed). On **1.93.0 and older the whole check is absent**: the nanopub signs and publishes fine and only the query API rejects it, so verify which jar you are running before trusting a clean `sign`.

Two things follow:

- This finally catches the **TriG double-backslash trap**: the SPARQL lives in a `"""…"""` literal, so every backslash must be doubled, and `group_concat(…; separator="\n")` written with a single backslash becomes a *real* newline in the stored query. A raw newline inside a SPARQL `"…"` literal is a lexical error (`Encountered: '10' (10), after prefix "\""`), so from 1.94.0 signing stops it instead of the API rejecting it after publication.
- Where the parser lands on a **non-ASCII character** the message names it, because these queries are broken more often by a character picked up from a word processor or a web page than by a hand-written syntax error — a non-breaking space is reported as `Encountered: '160' (160)`.

The check is **syntax only**. A query that parses can still return the wrong rows, join nothing, or time out, so it does not replace running it against the API first.

**Measure performance before publishing, not after.** The raw `/repo/<name>` SPARQL endpoint cuts off at about 10 s and the grlc API at 60 s, and a view query runs on every page load, so time it through the API with `_nanopub_trig` on realistic parameters, two rounds each (the server produces single outliers of several seconds on any query; compare the typical value, and compare against the current version through the same route). Rules learned on the live RDF4J repos (FAIR Implementation Space views, 2026-09/10):

- An `optional { { select … } }` is re-evaluated **per outer binding** — a 2 s subselect became a 60 s timeout. Join the subselect as a plain pattern instead, or aggregate inside it and join on the key. A `filter` on outer variables inside such an optional subselect was ignored outright (every row matched).
- **Filtering on an optional parameter row by row makes every call pay for every row.** A filter like `filter(!bound(?__about_multi_iri) || ?x = ?__about_multi_iri || exists { …a chain of lookups… })` makes each row resolve its chain and compare at the end. The cost then grows with all the data, not with what the page shows. The 🧪 Dereplications part view took 4–7 s with 49 dereplications on the network on 2026-12-14 and answered 502 on 45 of 61 pages under load. Start from the bound value instead: a `select distinct` sub-select of the rows connected to it, one `union` branch per way of being connected, walking from `?_about_iri` towards the rows and joined with the rest of the query. That took 0.4 s with identical rows on all 61 pages (`RAM5rgGo…/get-natural-product-dereplications-about`). Such a walk needs the value bound, so a parameter that is sometimes absent gets two queries: the page that always has the value uses a required `?_about_iri`, and the listing without it keeps the old query, which is fast when nothing is to be matched.
- Rank without a window function: join the row set with a renamed copy as a plain pattern, `filter(?keyR <= ?key)` at group level, then `count(*)` — never count inside an optional.
- Join order: start from the most selective bound pattern (e.g. a FIP's declaration index, `?index npx:includesElement ?dnp`) and check types afterwards; starting from `npx:hasNanopubType fip:FIP-Declaration` scans 24 k nanopubs.
- A `values` block on a type is not free: replacing a constant `npx:hasNanopubType fip:X` by `values ?t { fip:X fip:Y fip:Z }` added ~0.4 s per call (0.7 → 1.1 s), while `?np npx:hasNanopubType ?t . filter(?t in (fip:X, fip:Y, fip:Z))` ran at the original speed.
- Materialize closures in data when a query needs `rdfs:subClassOf*` per row: a separate nanopub with `skos:broaderTransitive` links to the roots turned 20 s into 0.9 s. Graph-free property paths (`?c rdfs:subClassOf+ fip:FAIR-Supporting-Resource`) do work on `full` (its default graph is the union of all graphs) when the closure is small.

### 6. Publish an example nanopub for new types

When creating a new assertion template that introduces a new nanopub type (e.g. `wd:Q604733` for presentations), the nanopub registries only set up a type-specific triple store once the first nanopub of that type is published (see the list at https://query.knowledgepixels.com/types). Until then, queries targeting that type will not work (the `full` repo could be used but doesn't scale).

To bootstrap a new type, publish an **example nanopub** that follows the template:

- Create a nanopub with realistic sample data following the template's structure
- Mark it with `npx:hasNanopubType npx:ExampleNanopub` in pubinfo so it is excluded from real result listings
- Prefix the `rdfs:label` with "Example: " and mention it's an example in the description
- Include `nt:wasCreatedFromTemplate`, `nt:wasCreatedFromProvenanceTemplate`, and `nt:wasCreatedFromPubinfoTemplate` references in pubinfo to link it back to the templates it was created from

This ensures the type-specific triple store is created and queries for that type start working immediately.

### 7. Wait for explicit publishing instruction

Do **not** publish automatically. After signing and testing, **stop and present the results to the user**. Wait for the user to explicitly ask you to publish. Do not interpret positive feedback about test results as a publishing instruction. When the user explicitly asks to publish, ask: **test server or live network?**

```bash
# Test server
java -jar $JAR publish -u https://test.registry.knowledgepixels.com/ tmp/<name>-signed.trig

# Live network
java -jar $JAR publish tmp/<name>-signed.trig
```

**Supersede the previous version on the same network.** When publishing a new version to the test server, supersede the previous version on the test server; when publishing to the live network, supersede the previous version on the live network. If that network has no previous version, add no `npx:supersedes`. Three things follow:

- **The target network is decided before signing, not after.** `npx:supersedes` is part of the signed content, so as soon as a previous version exists on either network, the "test server or live network?" question belongs to step 3, and a file signed for one network is not the file to publish on the other. One signed file can go to both only while the right supersedes triple is the same for both — a first version, or a chain that has so far been published identically to both. Otherwise the live copy is re-signed from the test copy and is a **different nanopub with its own trusty URI**: diff the two signed files before publishing and expect them to differ only in the trusty URI, `dct:created`, `npx:supersedes` and the signature.
- **Resolve the previous version on the network you publish to.** For the live network, `get-latest-version-of-np` through the CLI `query` command (see *Important Notes*). That command has no instance option and dispatches to the **live** query instances only, so for a test-side chain it returns an **empty** result — indistinguishable from "no newer version", which is how a chain gets forked or a link left dangling. The test network has its own query instance, `https://test.query.knowledgepixels.com/` (`Nanopub-Query-Test-Instance: true`, loading from `test.registry`), serving the same grlc API, so resolve a test-side head there with `curl` — `https://test.query.knowledgepixels.com/api/RAiRsB2YywxjsBMkVRTREJBooXhf2ZOHoUs5lxciEl37I/get-latest-version-of-np.csv?np=<uri>` — after checking its `Nanopub-Query-Status` header, as for any direct `curl` (verified 2026-10-30: a nanopub superseded on the test server only resolves to its successor there and to nothing through the CLI). Nothing stops the link for you: neither plain `check` nor `publish` looks at the `npx:supersedes` target, and the registry stores what it is given, so a link into the other network goes through silently. `check --network` (nanopub-java ≥ 1.98.0) does fetch the target, from the live registries unless told otherwise, so on a file meant for the live network its note `The superseded nanopublication <…> could not be retrieved, so this version is not checked against it` is the sign of a link into the test network; it is a note, and the exit code stays 0. The damage is quiet too: a live version that supersedes the *test* copy of its predecessor leaves the live predecessor unsuperseded, so latest-version resolution, listings and Nanodash keep showing the old version as current.
- **Record every publication.** Nothing on the network says which nanopub is the test counterpart of which live one, or which local file became which trusty URI, so keep a publication record in the project and append to it right after each `publish` (step 10): one entry per published nanopub with the registry (`test` or `live`), the trusty URI, the date, what it supersedes, the local file or logical name, and the signer. A JSON object keyed by logical name (`nanopub`, `registry`, `published`, `supersedes`, `signer`, a free `note`) is enough; what matters is that test and live entries are kept apart, and that a test batch republished to live gets new entries rather than updated ones. The record is where the supersedes target is read from for the next version, and the only history of the test server that is under your control.

**Large batches: publish in the background.** Each `publish` is a JVM launch of a few seconds; 40+ files exceed the two-minute foreground window, so run the loop with `run_in_background` (or split it) from the start rather than losing the tail of a batch to a timeout.

**Protected nanopubs never reach the live network.** A nanopub whose **pubinfo** types the nanopub itself `npx:ProtectedNanopub` (`<this> a npx:ProtectedNanopub`, an `rdf:type` on the nanopub URI — *not* an `npx:hasNanopubType`) is accepted, stored and served only by a **local/private Nanopub Registry** running with `REGISTRY_LOCAL_INSTANCE=true`; the public network refuses it, and Nanopub Query's loader drops it on any non-local instance. From nanopub-java 1.94.0, `publish` evaluates this per registry: a protected nanopub skips every registry that does not report `isLocalInstance` and fails with `Can't publish protected nanopublication: … None of the available registries is a local instance` if none is left — raised **before** the `--dry-run` branch, so a misconfiguration is not hidden behind "Nanopub NOT published: --dry-run". Older jars rejected any protected nanopub outright, with no way to publish one at all.

So the "test server or live network?" question has a third answer for these: a configured local instance, addressed with `publish -u <local-registry-url>`. In Nanodash (5.14.0) the marker comes from a dedicated unlisted pubinfo template driven by its own checkbox, offered only where the main registry reports itself local; the form **refuses to build** a nanopub that merely looks protected via `npx:hasNanopubType`, since registries check the `rdf:type` and such a nanopub would have gone to the public network. Protection cannot be switched off when the fill source or one of the templates is itself protected. Whether it is on by default is a deployment setting (`NANODASH_PROTECTED_BY_DEFAULT`).

### 8. Retract a nanopub (if a bad version was published)

```bash
# Retract using the default user key:
java -jar $JAR retract -i <nanopub-uri> -p

# Retract using a specific key (e.g. for bot nanopubs) — requires -s <signer-IRI>:
java -jar $JAR retract -i <nanopub-uri> -k ~/.nanopub/<bot>_id_rsa -s <signer-IRI> -p
```

The `-p` flag publishes the retraction immediately. When using a specific key (`-k`), you must also specify the signer IRI (`-s`), which can be an ORCID or a bot IRI.

### 9. Create a nanopub index

A nanopub index groups multiple nanopubs under a single entry point:

```bash
java -jar $JAR mkindex -o index.trig -t "Index title" file1.trig file2.trig ...
```

To supersede an existing index:

```bash
java -jar $JAR mkindex -x <old-index-uri> -o new-index.trig -t "Index title" file1.trig file2.trig ...
```

The `-x` flag automatically adds the `npx:supersedes` link. After creating, sign and publish as usual.

### 10. Report result

Show:
- The new nanopub trusty URI
- If supersedes: confirm the `npx:supersedes` link
- If introduces: note the introduced resource

Then append the publication to the project's record (step 7): registry, trusty URI, date, superseded URI, local file or logical name, signer.

## Important Notes

- **CRITICAL: Never publish unless explicitly instructed to do so.** After signing and testing, always stop and wait for the user to explicitly ask you to publish. Do not publish automatically as part of the workflow. Do not publish just because the user says the results "look good" — only publish when the user gives a clear, unambiguous instruction to publish (e.g. "publish it", "go ahead and publish"). This applies to all nanopubs: queries, views, templates, retractions of previous versions, etc.
- **Never write a Java class** for one-off nanopub creation. Always create the TriG file directly and use the CLI jar.
- Download the CLI jar from Maven Central if not present (see step 4). It is kept in `~/.nanopub/lib/` and reused across projects and invocations; don't download it into the project.
- Nanopubs use **trusty URIs** — the `sign` command computes and replaces the placeholder URI everywhere in the file.
- The temp URI must end with `/` so sub-resources are correctly derived and transformed.
- Never copy the original nanopub's author ORCID into `dct:creator`/`prov:wasAttributedTo` — always use the current user's ORCID from their profile.
- Always get the current UTC time by running `date -u +"%Y-%m-%dT%H:%M:%SZ"` for `dct:created` timestamps. Never use a date-only or zeroed time. Before every `sign`, run `udtime` (step 4): it sets the timestamp to the signing time, so a file revised and re-signed later is not published with the time it was first written.
- **Correcting what is already published: supersede, retract or derive.** *Supersede* (`npx:supersedes`, same key, same network) when the thing continues as a new version — a wrong provenance link under a correct assertion, a changed label, an updated query: the old version stays resolvable and is marked outdated, latest-version resolution and listings move to the new one, and nothing else is needed — do not retract it as well. *Retract* (`retract -i <uri> -p`, same key) when the nanopub should not have been published at all — a missing or wrong `npx:signedBy`, a duplicate, test content that reached the live network — and publish the corrected version, if there is one, afresh rather than as a supersede of the retracted one. *Derive* (`prov:wasDerivedFrom`) when the key that signed the original is not available, with the space-governed route of the next bullet as the alternative for governed definitions. In every case the old nanopub stays on the network — immutability is the point — so an error that reached the live network always costs a new nanopub; that is what the test server is for.
- **Superseding requires the same signing key**, and the superseded version must be on the network the new one is published to (step 7): `npx:supersedes` is only valid when the new nanopub is signed with the same key (same public key hash) as the original. Before adding `npx:supersedes`, verify that the current signing key matches the original nanopub's public key. If the keys differ (e.g. the original was signed via Nanodash with a different key than the local `~/.nanopub/id_rsa`), do **not** use `npx:supersedes` — instead use `prov:wasDerivedFrom` to link to the original. For **space-governed definitions** (views/templates with `gen:governedBy` whose version-independent IRI the space maintains), there is a third option: publish the new version with the same `(resource, space)` pair and no `npx:supersedes` at all — it becomes canonical via space membership (see space-governed definition versions above).
- Provenance should reflect the actual origin of the assertion content: use `prov:wasDerivedFrom` when content comes from an external source, `prov:wasAttributedTo` when the user authored it, or both when the user modified external content.
- **Introduced vs embedded resources**: Nanopubs can declare resources in pubinfo with `npx:introduces` and/or `npx:embeds`, which serve different purposes:
  - **`npx:introduces`** declares a stable identity for a resource, whatever kind of thing it is: the version-independent IRI of a view or template, a class, a space, and just as much a data record that other nanopubs link to (a sample, a variant, a claim). When the nanopub is superseded, every resource it introduces **must keep the same IRI**: the new version writes the IRI of the version it supersedes in full (e.g. `<https://w3id.org/np/RAxxxxx/my-resource>`), in the assertion and in `npx:introduces` alike, never `sub:my-resource` again. `sub:` takes each new version's trusty URI, so the next version would introduce a *different* resource: links from other nanopubs stay on the old one and every edit forces them to be republished, and a query that picks the latest version per resource sees each version as a resource of its own. Only the first version writes `sub:my-resource`, so a script that supersedes has to read the IRI from the version it supersedes and carry it forward, the same way it carries that version's URI into `npx:supersedes`. `check --network` fails a version that re-mints one (see *Checking a nanopub against its templates and against the network*). Nanodash's supersede form keeps introduced IRIs, so the mistake comes from hand-authored and generated TriG, and it is common: on 2026-11-10, 1,334 of the 4,914 same-key new versions on the live network whose predecessor introduces something had re-minted an IRI, every new version of the `mvikg` variant records among them.
  - **If versions have already drifted**, keep the IRI that live links point at from the next version on — usually the newest — rather than going back to the first one, which would mean republishing everything that links to the current IRI. For a space-governed definition, return to the version-independent IRI the space maintains instead (see *Space-governed definition versions*).
  - **`npx:embeds`** declares a concrete instance that is contained in this specific nanopub. Each time the nanopub is superseded, the embedded resource naturally gets a new IRI (since it lives under the new nanopub's trusty URI via `sub:`). Use this for the version-specific content.
  - Most nanopubs use only one. Choose by whether the resource outlives the version, not by what kind of thing it is: `npx:introduces` for anything referred to across versions — templates, classes and other definitions, and equally instance data that other nanopubs link to; `npx:embeds` for what belongs to this one version, such as a query (views reference its exact version; older query nanopubs that `npx:introduces sub:…` instead simply re-mint it on every version).
  - **Resource views and embedded-identity templates use both**: the embedded resource is the concrete instance (the view with query/type/actions, or the template node with its statements) and the introduced resource is the version-independent IRI, the view or template itself. They are linked in the assertion with `dct:isVersionOf`. That IRI is only declared via `npx:introduces` in pubinfo — do **not** add a type triple (e.g. `sub:my-view a gen:ResourceView`) in the assertion. When superseding, the embedded resource (`sub:viewVersion`) naturally gets a new IRI, but the introduced resource must use the **original full URI** so it stays stable:
    ```turtle
    sub:assertion {
      sub:viewVersion a gen:ResourceView, gen:TabularView ;
        # For a new view, use sub:my-view here.
        # When superseding, use the full URI from the original nanopub:
        dct:isVersionOf <https://w3id.org/np/RAoriginal.../my-view> ;
        dct:title "📊 My View" ;
        gen:hasViewQuery <query-np-uri> ;
        gen:appliesToInstancesOf gen:IndividualAgent .
      # No type triple for the version-independent IRI here!
    }
    sub:pubinfo {
      this: npx:embeds sub:viewVersion ;
        npx:introduces <https://w3id.org/np/RAoriginal.../my-view> .
    }
    ```
- Always add an `rdfs:label` on `this:` in pubinfo with a short human-readable label for the nanopub. This can be omitted only if the nanopub has an introduced resource (via `npx:introduces`) that already has an `rdfs:label` in the assertion graph. Do not prefix labels with "Template: " or similar prefixes — just use the plain name.
- Only add `npx:wasCreatedAt` if the nanopub was actually created at that specific tool instance. Do not add it by default.
- The temp URI **must** use the `http://purl.org/nanopub/temp/` prefix (e.g. `http://purl.org/nanopub/temp/np001/`). Using `https://w3id.org/np/temp` instead causes the signed trusty URI to be malformed.
- A signer IRI passed to `sign -s` may itself live under the temp URI (e.g. `http://purl.org/nanopub/temp/np001/my-bot`): from nanopub-java 1.92.0 it is rewritten to the trusty sub-IRI like any other reference, which is what makes a self-signed agent introduction possible. On older jars the raw temp IRI survives into `npx:signedBy` — check the signed file before publishing.
- **Personal information policy**: Only include personal information (names, emails, affiliations, ORCIDs) in a nanopub if it is already permanently and openly published (e.g. in a published paper or made available by the person under an open license).
- When it seems likely that a similar nanopub may already exist on the network (e.g. for well-known resources, popular DOIs, or common assertions), consider checking for duplicates before creating a new one. DOIs are case-insensitive but the nanopub network treats different cases as separate URIs.
- Always validate a TriG file with `check` before signing to catch structural errors early.
- **Always include template links in pubinfo — no exceptions**: Every nanopub (including assertion/provenance/pubinfo template nanopubs themselves) must include `nt:wasCreatedFromTemplate`, `nt:wasCreatedFromProvenanceTemplate`, and `nt:wasCreatedFromPubinfoTemplate` links in pubinfo, even when the nanopub is not generated through the template forms. Determine the matching templates by looking at recently published nanopubs with a similar structure; the defaults for plain attribution and license are listed in the pubinfo comments of step 3. Each link must name a template **of its kind** — a provenance template in the provenance slot, publication info templates in the pubinfo slot — which `check --network` checks, while `check-template` checks each graph against the templates named for it (see *Checking a nanopub against its templates and against the network*). Never skip these links — they make nanopubs discoverable, derivable, and updatable via the template UI.
- **`npx:hasNanopubType`** can be set explicitly in pubinfo, but it is not necessary if it can be inferred — e.g. from the types of introduced (`npx:introduces`) or embedded (`npx:embeds`) resources. See [nanosession 8 slides](https://github.com/knowledgepixels/slides/blob/main/nanosession8-typeslabels/slides.md) for the full type/label determination rules.
- **Keep a nanopub under 1200 triples**: `check` flags larger ones (nanopub-java verifier), so split big content across nanopubs — a 435-term class hierarchy with labels and its materialized transitive links went into two (FAIR Implementation Space research domains, 2026-09-11).
- **Superseding referenced nanopubs**: When superseding a query template that other nanopubs reference (e.g. a view's `gen:hasViewQuery`), also supersede those referencing nanopubs so they point to the new query version. The reverse does not apply to views: view displays, presets, and Nanodash's built-in view references resolve a view to its **latest version** automatically, so superseding a view does not require republishing the nanopubs that reference it.
- **Resolve the actual head(s) before superseding, via the CLI — not `curl`**: A known IRI may not be the latest version of its chain. Resolve it with `get-latest-version-of-np` and supersede the head it returns:

  ```bash
  java -jar "$JAR" query "RAiRsB2YywxjsBMkVRTREJBooXhf2ZOHoUs5lxciEl37I/get-latest-version-of-np" -p "np=<uri>"
  ```

  This resolves on the **live** network only. For a chain on the test server, ask the test query instance instead (step 7).

  **Use `query` rather than `curl` for anything a supersede depends on.** `QueryCall` reads each instance's `Nanopub-Query-Status` header and dispatches only to `READY` / `LOADING_UPDATES` instances, evicting the rest for a cool-down; if every instance is evicted it throws rather than returning nothing. From nanopub-java 1.96.0, an instance that refuses with `503`/`429` and a `Retry-After` header is not asked again, and if no other instance answers, `query` fails with `QueryRefusedException: … try again after <time>`: wait until then and rerun the same query, rather than retrying in a loop or falling back to `curl`. A hand-rolled `curl` to one host has no such guard: an instance that is rebuilding (`LOADING_INITIAL`) answers `200` with an **empty or stale** result, which is indistinguishable from "no newer version" — and superseding on that answer **forks the chain**. (Verified 2026-08-31: while `query.nanodash.net` was at 33770/89024, `curl` resolved a chain anchor to a version seven weeks old and returned empty for others.) Note the query returns the nanopub *itself* when it already is the head, so a genuinely empty result always means the instance could not see it. If you must use `curl`, check `curl -sI https://<host>/ | grep -i nanopub-query-status` first and cross-check a second instance. Note it only follows same-key supersedes chains — for a space-governed definition, resolve the canonical version via `get-latest-governed-version` instead (see above). If the chain has **forked** into two heads (this happens when a republish was built on a stale base), publish one new version with `npx:supersedes` triples for **both** heads to collapse the fork — with two heads, latest-version resolution is ambiguous and consumers may pick either.
- **One predicate per statement in templates**: Each template statement should use only one predicate for a given piece of information. Do not duplicate the same value under multiple predicates (e.g. don't use both `schema:name` and `rdfs:label` for the same title). When in doubt, prefer `rdfs:label` as the default predicate for labels/titles.
- **Prefer DCTERMS and RDFS predicates over schema.org equivalents**: Use `dct:isPartOf` rather than `schema:isPartOf`, `rdfs:label` rather than `schema:name`, etc. DCTERMS and RDFS are the standard vocabularies in the nanopub ecosystem.
- **schema.org: use `https://schema.org/` for anything new.** From **nanopub-java 1.93.0** (2026-08-27) the soft blacklist in `NanopubVerifier` flags **`http://schema.org/`**, having previously flagged the `https://` form — the recommended namespace is now the `https://` one. The two are distinct IRIs in RDF with separate type repos, so mixing them fragments data and breaks joins: pick one **per family** and keep it consistent, and say which you are using when starting a new family.
  - **New nanopubs, templates and queries: `https://schema.org/`.** This matches the tooling and the newer families (nanoarguments Q&A, nanosuggestions issue tracker).
  - **Existing `http://schema.org/` families stay as they are** — news-article, paragraph-item, the FAQ machinery, and the `<http://schema.org/organizer>` role-direction-pin example in the spaces section all predate the flip. Do **not** rewrite a published family to the other scheme just to silence the warning: that re-keys its type repo and orphans everything already published. Match whatever scheme the family you are extending already uses.
  - **What the blacklist actually does**: `check` reports each offending triple as `Unallowed uri: …`; `PublishNanopub` logs a warning and **still publishes** (it only refuses under `--strict`); the registry does not run the check at all. So a warning here is informational — report it once and keep the family's chosen scheme. The same blacklist covers `http://orcid.org` and the `https://www.wikidata.org/wiki/` + `/entity/` forms.
- **Use `nt:AgentPlaceholder` for people/agents in templates**: When a template field refers to a person, user, or agent (e.g. author, presenter, creator), always use `nt:AgentPlaceholder` rather than `nt:ExternalUriPlaceholder`. This provides proper agent lookup and selection in the UI. Add `nt:ExternalUriPlaceholder` next to it (`sub:admin a nt:AgentPlaceholder, nt:ExternalUriPlaceholder`) wherever the agent must already exist, which is nearly always: a bare agent placeholder offers a typed plain name as a locally minted IRI, just as a bare guided choice does (see the guided-choice rule below). Leave it off only where the form is meant to describe a new agent, typically a field that is also the subject of statements about that agent. 35 templates were fixed for this on 2026-11-13; templates signed with other keys still lack it.
- **Date fields in templates — fix the precision only when it really is fixed**: where the template decides the precision, use `nt:LiteralPlaceholder` with `nt:hasDatatype xsd:date` (date only) or `nt:hasDatatype xsd:dateTime` (date and time), which renders a date picker instead of a free-text field; no regex is needed. For a point on the calendar **coarser than a day**, Nanodash also supports the Gregorian datatypes `xsd:gYear`, `xsd:gYearMonth`, `xsd:gMonth`, `xsd:gMonthDay` and `xsd:gDay` (nanodash 5.14.0, #674): these render as parts to pick — a year spinner, month/day dropdowns — rather than a date picker, so a template needing just a publication year should say `xsd:gYear` instead of an unconstrained literal with a `[0-9]{4}` regex. Older instances fall back to a plain text field.
- **Where the precision is the author's to decide, use `nt:DatePlaceholder`** (nanodash#726, merged 2026-10-19, builds newer than 5.19.1). A fixed datatype makes an author who only knows "Tuesday afternoon" invent a time, or stops one who knows the day from recording it — and a nanopub cannot be edited afterwards. One field offers every part up to the finest precision the template takes (year, month, day, time of day, timezone) and the literal is **typed by what was entered**: `"2026"^^xsd:gYear`, `"2026-11"^^xsd:gYearMonth`, `"2026-11-16"^^xsd:date`, `"2026-11-16T09:00:00+01:00"^^xsd:dateTime`.

  ```turtle
  sub:date a nt:DatePlaceholder ;
    nt:hasDatatype xsd:date, xsd:dateTime ;   # optional: the precisions accepted; all four when omitted
    rdfs:label "Date of the talk" .
  ```

  It is a literal placeholder, so `nt:LiteralPlaceholder` is not needed next to it. On this one type `nt:hasDatatype` **lists the accepted precisions** instead of fixing one (a listed datatype outside the four is ignored and logged); the parts the **coarsest** accepted precision needs are required and the finer ones optional, so `xsd:date, xsd:dateTime` asks for year, month and day and leaves time and timezone open. The precision is only checked on submit, so parts can be filled in any order; `nt:hasRegex` is checked against the lexical form that would be published; a supersede/derive/override form takes a value of any accepted precision and keeps a timezone (or its absence) as the old value had it. In queries and result tables mixed precisions sort sensibly (`2026` < `2026-11` < `2026-11-16`). Not covered: `xsd:gMonthDay`/`gMonth`/`gDay` and a time without a date (keep a plain literal placeholder with that datatype), a date-time without a timezone for new values, durations (#799), a "now"/"today" default (#800, not planned) and from/to ranges across two placeholders (#801). Older instances fall back to a plain text field. Details: [nanodash `docs/date-placeholder.md`](https://github.com/knowledgepixels/nanodash/blob/master/docs/date-placeholder.md).
- **`nt:CREATOR` as default value**: For agent/person fields where the current user is the most likely value (e.g. presenter, author), use `nt:hasDefaultValue nt:CREATOR` to pre-fill with the logged-in user. Useful for templates where the creator is typically the subject.
- **Use `nt:GuidedChoicePlaceholder` for lookup fields in templates**: When a field should let users search and select from existing resources, use `nt:GuidedChoicePlaceholder` with `nt:possibleValuesFromApi` pointing to a search API. Common sources:
  - **Wikidata**: `"https://www.wikidata.org/w/api.php?action=wbsearchentities&language=en&format=json&limit=5&search="` — general entity search, good for topics/subjects. Note: Wikidata search cannot be restricted by type, so avoid it when only a specific type (e.g. events) is needed.
  - **Nanopub things by type**: `"https://w3id.org/np/l/nanopub-query-1.1/api/RAom4OoQ8U2K6A629YRXKo9-XU-ZJM7-KZs1h11OD6c1w/find-things?type=<TYPE-URI>"` — full-text search over the things introduced, described or embedded by nanopubs of a given type. **Name this version in new templates**: it is the current one (2026-10-20, nanodash#797) and the first to add `order by desc(?date)` before its `limit 10`, so the ten rows it returns are the ten *newest* rather than whichever ten came first — in practice the oldest, which is why a Spaces search for `knowledge*` used to offer 2025 Spaces while this year's ISWC 2026 workshops stayed invisible entirely. The ~128 published templates naming an older version are not left behind: Nanodash reads seven superseded IDs as the current one (`RAyMrQ89…`, `RAVEmFh3…`, `RAbMpqeF…`, `RAz6f1v8…`, `RARSKb2y…`, `RARqGauU…/find-valid-things` and `RA99xFu2…`, the last two published beside that chain rather than into it), since a template names a query by exact artifact code and most are signed with keys nobody here holds. The sort costs a full pass where the query could previously stop at ten: a broad `a*` search over all types roughly doubled (0.87s → 2.06s), typed searches stay at ~0.4–0.5s.
  - Multiple sources can be combined by listing multiple `nt:possibleValuesFromApi` values.
- **Add `nt:ExternalUriPlaceholder` to a guided choice whose value must already exist**, which covers nearly every guided choice (a space, query, template, role, class, project, event…):

  ```turtle
  sub:space a nt:ExternalUriPlaceholder, nt:GuidedChoicePlaceholder ;
    rdfs:label "choose the space" ;
    nt:possibleValuesFromApi "https://w3id.org/np/l/nanopub-query-1.1/api/RAom4OoQ8U2K6A629YRXKo9-XU-ZJM7-KZs1h11OD6c1w/find-things?type=https://w3id.org/kpxl/gen/terms/Space" .
  ```

  Since nanodash 5.13.0 (issue #652) a guided choice only *suggests* values: a typed plain name is offered as a locally minted IRI ("local:foo (mint locally)"), created under the field's `nt:hasPrefix` or else under the nanopub's own namespace. For a field that refers to something existing, such a name is always a dangling reference, e.g. a `gen:governedBy` space that does not exist. With `nt:ExternalUriPlaceholder` added (issue #676), the form no longer offers the name and the validator rejects one with "Not an external IRI". The field still renders as a guided choice, because `ValueItem` checks for guided choices before plain URI fields. Leave the type off only where the field is meant to create a new resource. Agent placeholders offer local names in the same way and take the same extra type. Restricted choices are unaffected. Templates published before September 2026 almost never carry it: a sweep on 2026-09-24 found it on only 6 of 664 guided choices across the 689 listed templates. All templates signed with keys available in this repo were fixed that day, including the Wikidata and external-registry lookups (ROR, OpenAIRE, EBI OLS, GBIF, vodex…), which were made external as well; it can be reverted case by case where minting a new resource from such a field turns out to be intended. Templates signed with other keys still lack it.
- **Add `nt:NewUriPlaceholder` to a field that names a resource that does *not* exist yet** (nanodash#646, 5.16.0) — the counterpart of the rule above, and worth having on any field that mints under an `nt:hasPrefix`:

  ```turtle
  sub:space a nt:ExternalUriPlaceholder, nt:NewUriPlaceholder ;
    nt:hasPrefix "https://w3id.org/spaces/" ;
    rdfs:label "Space identifier" .
  ```

  An identifier minted under the nanopub's own namespace picks up the artifact code and is unique by construction; one built from a prefix is not, so filling "Defining an open-ended Space" twice with the same name makes the second nanopub quietly become *further statements about the first one's space* — and a nanopub cannot be edited afterwards. With the tag, Nanodash asks before publishing whether any nanopub already introduces the resulting IRI and refuses, naming the identifier. The tag is the only trigger: an untagged field is never checked (most fields legitimately point at something that exists), and a tagged one is checked however the value was formed (prefix-minted or typed out in full). Exempt even when tagged: IRIs under the nanopub's own namespace (they still carry the `~~~ARTIFACTCODE~~~` marker at check time) and the identifiers a superseded or overridden source already carries — but note that is an exemption of the *identifier*, not of the fill mode, so **editing a prefix-minted name while superseding can still collide**, since nothing re-mints it. An unreachable query service answers "not taken": publishing does not depend on the query fleet being up. Details: [nanodash `docs/new-uri-placeholder.md`](https://github.com/knowledgepixels/nanodash/blob/master/docs/new-uri-placeholder.md).
- **What a guided choice shows, and what that means for the API a template names** (nanodash#765, #817, #763, builds newer than 5.19.1): each entry now carries, under its label, its URI shortened the way a link is, plus a note saying **where the value comes from** — the space that governs it (`gen:governedBy`, or a maintained resource of a space, or a thing in a space's namespace) or else the user who signed the introducing nanopub — and **when it was published**, as a relative date ("3 days ago"). Values the template names itself with `nt:possibleValue` get the same note, read from their nanopubs (at most 25 per list); template-named and looked-up values go into **one** list ordered newest first, and the same thing is listed once even when the lookup returns several versions or forks of a chain. Two consequences for templates: the note is only as good as what the value's nanopub says, so a thing meant to be offered in such a field is best introduced by a nanopub that declares its governing space; and the lookup API itself is now reported in a **status line** under the field, but **only when it cannot be reached** (#815) — red, with a retry button; nothing is said while a check runs or once every API has answered. The same status line sits under the `nt:possibleValuesFromApi` field of the template-definition form, so an author sees immediately whether the API being entered answers, including one filled in by deriving from another template.
- **AIDA sentence URIs encode spaces as `+`**: An AIDA sentence (type `<http://purl.org/petapico/o/hycl#AIDA-Sentence>`, prefix `http://purl.org/aida/`) is represented as a URI where each space is replaced with `+` and the trailing full stop is kept — e.g. "Malaria is transmitted by mosquitoes." → `http://purl.org/aida/Malaria+is+transmitted+by+mosquitoes.` This is the canonical AIDA representation (see https://github.com/tkuhn/aida). The AIDA templates use an `nt:AutoEscapeUriPlaceholder` that performs this substitution automatically in the UI, but when hand-authoring TriG, do the `+`-for-space substitution yourself (do not use `%20` or literal spaces).

  **When superseding, deriving or overriding, copy an existing IRI's escaping verbatim** rather than re-deriving it from the sentence. Both `+` and `%20` decode to a space, so a re-derived IRI can differ from the published one by a character and then refer to a resource nothing else does (its `/explore` page shows no references at all). Nanodash had exactly this bug until 2026-10-21 (nanodash#821): `Utils.urlEncode`/`urlDecode` are form codecs, and encoding only ever gives back `+`, so a value filled from a source nanopub that wrote `%20` was republished respelled. `TemplateContext` now remembers the escaped postfix a value was filled from (in `componentModels` under `__autoescape-source`, like `__lang`) and hands it back verbatim as long as it still decodes to the current text; only text the user actually changed is escaped afresh. Related cosmetic fix the same day: an auto-escaped sentence IRI is a single unbreakable 250-character "word", so URI links now wrap at any width and their labels are cropped at 120 characters (the href and what "copy" copies stay the full URI).
