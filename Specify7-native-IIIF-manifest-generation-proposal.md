# Specify7-Native IIIF Manifest Generation

A Specify7-native approach for publishing IIIF Presentation API manifests for approved collection-media records is outlined below. It builds on existing Specify7 functionality to add manifest generation as a publication capability. It would publish stable, machine-readable IIIF manifests for selected images held in a Specify7 collection-management system. Each manifest would assemble the descriptive and rights metadata needed to present one or more images as a coherent digital object, while a separate IIIF Image API service would continue to deliver the image content and derivatives.

## Context

[Specify7](https://github.com/specify/specify7) already has much of the metadata and supporting functionality needed to add IIIF manifest generation. Its collection and attachment records can include attachment locations, MIME types, publication status, titles, rights information, and in some cases image dimensions. Its administrator-managed application resources, stored queries, data-object formatters, management commands, generated-file storage, and Celery-based background processing can be reused to add manifest generation as a new publication capability.

[Cantaloupe](https://cantaloupe-project.github.io/) is an open-source, high-performance image server that implements the IIIF Image API. It generates and serves image-level metadata through `info.json` for each published image, alongside dynamic image derivatives. The proposed Specify7 functionality would generate the collection-object-level IIIF Presentation manifest, bringing the related image resources together with their descriptive and rights metadata.

## Why a native approach is plausible

Specify7's existing configuration and data-access patterns are relevant to manifest generation: administrative configuration can define mappings, the query engine can resolve fields, and backend processes can write generated output. Data-formatting functions can derive formatted values and URLs from database fields. These mechanisms offer extension points for a manifest generator without introducing ad hoc SQL or a separate data-access layer.

Attachment records contain useful inputs for IIIF publication. The attachment location can be mapped to a Cantaloupe image identifier; public-release status and media type can contribute to public-media selection; and titles, credits, rights information, and image dimensions can contribute to manifest metadata when they are populated. Their presence does not by itself establish that an asset may be published: the implementation must apply explicit public-media and rights rules.

## Proposed Architecture

The proposed design is a dedicated Specify7 backend module. Each collection or discipline would have an administrator-defined manifest-configuration resource that declares the mapping and publication policy.

The configuration resource should define:

- The primary record type, normally a collection object.
- Query fields and labels to expose as manifest metadata.
- Attachment relationship paths, ordering, and selection filters.
- Public-media rules, including public-release status, supported media types, embargo or withdrawal conditions, and treatment of missing rights data.
- Templates for canonical manifest identifiers, image-service identifiers, thumbnails, and viewer URLs.
- Rights statements, required attribution, provider information, and default language.
- The source of image dimensions: Specify attachment attributes, Cantaloupe `info.json`, or a defined fallback.
- The output mode: static generation, on-demand generation with caching, or a hybrid approach.

The module should reuse Specify7's stored-query and data-formatting infrastructure where that is sufficient. A new mapping language should be introduced only if the existing application-resource model cannot express the required IIIF configuration.

## IIIF Publication Contract

The generator should produce valid [IIIF Presentation API 3.0](https://iiif.io/api/presentation/3.0/) JSON. For each publishable collection object, it should create a Manifest with a stable HTTP(S) `id`, descriptive metadata, rights and provider information where available, and one Canvas for each selected visual attachment.

Each Canvas should include an Annotation Page containing a painting Annotation whose body identifies the image resource. That body should include a IIIF Image API service pointing to Cantaloupe. The generator should use known image width and height where available; if they cannot be established reliably, the manifest should not silently claim inaccurate dimensions. The pilot should define whether such images are withheld, generated after asynchronous `info.json` validation, or published with a documented fallback.

Manifest identifiers and Cantaloupe image-service identifiers must be canonical public URLs. They should not depend on temporary storage paths, internal hostnames, or unversioned deployment details. If public URL patterns change, the institution should preserve redirects or aliases for previously issued manifest and image-service URLs.

## Generation and Publication Lifecycle

The recommended model is asynchronous and cache-based:

- An administrator defines a collection-specific manifest mapping and publication policy.
- A management command, protected administrative endpoint, or Celery task generates manifests for a collection, record set, or individual collection object.
- Generated JSON is written to a publication directory or another location served by nginx, at the canonical public route.
- A relevant record or attachment change marks the associated manifest as stale; it does not generate a manifest during the interactive save.
- A background queue regenerates stale manifests and records successful generation, retryable failures, and terminal failures.
- Public routes serve cached JSON and never execute a live Specify7 query for each request.
- Cantaloupe continues to provide the public IIIF Image API independently of manifest delivery.

The stale-state record should identify the affected collection object, the triggering change, generation time, status, error information, and retry count. Deleting or withdrawing an attachment must invalidate or regenerate the relevant manifest. If regeneration fails, the service should retain the last known valid manifest only where its referenced media remain public and accurate; otherwise it should withdraw the affected public representation rather than expose stale or restricted content.

## Cantaloupe Integration

Cantaloupe remains a separate service responsible for image delivery. Specify7 generates references to that service but does not proxy image bytes or make normal editing dependent on Cantaloupe availability.

Integration configuration should cover:

- The Cantaloupe IIIF Image API base URL.
- Identifier mapping between the stored attachment location and the Image API identifier.
- Public URL templates for image services, thumbnails, and derived images.
- An optional asynchronous `info.json` validation policy, including timeouts, retries, and failure handling.

Image availability validation must not block record saves or other staff-facing workflows. A failed validation should result in a clear publication status that administrators can review and retry.

## Governance, Security, and Operations

Public IIIF publication must be governed separately from staff access to Specify7. A staff-visible attachment is not automatically a public attachment. Before publishing any manifest, the generator should enforce collection-defined rules for public status, rights or licence requirements, media type, embargoes, and withdrawn records.

The design also needs operational controls for cache invalidation, queue monitoring, audit logging, backup of generated output, and access control for configuration and regeneration actions. Tests should cover publication filters, rights metadata, manifest validity, image-service reachability, attachment changes, cache invalidation, failure recovery, and URL persistence.

## Benefits and Constraints

Potential benefits include more timely manifest updates, less duplicated metadata-mapping logic outside Specify7, collection-specific administrative control, and generation for individual records or selected record sets.

The trade-offs are tighter coupling between public IIIF publication and Specify7, new maintenance and testing responsibilities, and the risk of a long-lived local fork if the feature is not accepted upstream or packaged as an extension. Cantaloupe-related failures are also a consideration during validation or generation, which is why the publication process must remain asynchronous and isolated from interactive collection editing.

## Recommended Pilot

A staged pilot should evaluate a native generator for one bounded collection or record set. The pilot should:

- Implement the backend module or management command and one collection-specific manifest-configuration resource.
- Generate cached IIIF Presentation API 3 manifests asynchronously.
- Define and test public-media rules before any public endpoint is enabled.
- Validate generated manifests against the IIIF Presentation API 3 requirements and verify their Cantaloupe image-service references.
- Measure update latency, generation failures, and recovery behaviour following metadata, attachment, and withdrawal changes.
- Review generated manifests for a representative sample against the defined metadata and publication requirements.
- Be structured for upstream contribution or extension-style packaging where possible.

A Specify7-native implementation is viable when it is designed as an asynchronous, cached publication service with explicit governance rules and stable public identifiers. It can bring IIIF publication closer to collection and attachment metadata without making public-image delivery or normal record editing depend on the same application process.
