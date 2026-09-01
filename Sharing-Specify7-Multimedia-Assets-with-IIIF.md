# Sharing Specify7 Multimedia Assets with IIIF

This document describes an implementation pattern for publishing multimedia assets from internally hosted Specify7 collection databases through public IIIF endpoints. Specify7 remains the collection-management system and source of record. Public access is provided by a separate image and manifest infrastructure built around Darwin Core Archive exports, a normalization ETL, generated IIIF Presentation 3 manifests and Cantaloupe image server.

Specify7 stores collection records and associated image attachments inside internally managed collection databases and attachment folders. The public service layer does not expose the Specify7 application directly. Instead, selected public attachments are described in Darwin Core Archive exports and served through an IIIF-compatible asset service at `https://assets.nrm.se/`.

This design uses standards familiar to biodiversity informatics and digital collections:

- Darwin Core Archive for occurrence and extension data.
- Audubon Core / GBIF Multimedia extension terms for media metadata.
- IIIF Image API 3 for image service access.
- IIIF Presentation API 3 for object-level manifests.
- HTTPS, CORS, and hosted viewers for browser and machine access.

## Architecture

The publication workflow starts with Specify7 and ends with public IIIF resources:

```text
Specify7 collection records and image attachments
        |
        | Nightly Darwin Core Archive export
        v
DwCA occurrence core + Multimedia extensions
        |
        | ETL download, extract, parse, normalize
        v
occurrence.txt + media_image.txt + media_iiif.txt
        |
        | IIIF manifest generation
        v
Per-object IIIF Presentation 3 JSON manifests
        |
        | nginx + Cantaloupe
        v
Image API:   https://assets.nrm.se/iiif/3/...
Manifests:   https://assets.nrm.se/manifest/...
Viewers:     https://assets.nrm.se/viewer/...
```

The key design choice is to use Darwin Core Archive as the handoff between Specify7 and the IIIF publication layer. The archive carries both specimen metadata and multimedia access metadata. The same export that supports biodiversity data publication also tells downstream systems where images, manifests, and viewers will be available.

## Implementation Components

The implementation is represented by four GitHub repositories:

- [specify-setup-configs](https://github.com/Naturhistoriska/specify-setup-configs): Specify7 app-resource configuration for Darwin Core Archive exports.
- [specify_darwincore_etl](https://github.com/Naturhistoriska/specify_darwincore_etl): ETL pipeline for downloading, parsing, and normalizing Darwin Core Archive output.
- [specify-iiif-manifest](https://github.com/Naturhistoriska/specify-iiif-manifest): generator for IIIF Presentation 3 manifests.
- [cantaloupe-docker-deployment](https://github.com/Naturhistoriska/cantaloupe-docker-deployment): Ansible deployment for Cantaloupe and the nginx public front end.

### Specify7 Darwin Core Archive Configuration

The [specify-setup-configs](https://github.com/Naturhistoriska/specify-setup-configs) repository contains the Specify7 app-resource files used for Entomology and Geosciences Darwin Core Archive exports. The relevant configuration types are:

- `DwCA.xml` resources that define the occurrence core and extension queries.
- `DataObjFormatters.xml` resources that format image, manifest, and viewer URLs.
- `ExportFeed.xml` resources that publish archive links through Specify7 export feeds.
- `DwCA_metadata.xml` files that provide EML dataset metadata.

The export includes two Multimedia extension outputs:

- `media_image.csv` for image resources.
- `media_iiif.csv` for generated IIIF manifest resources.

Both extensions are linked to collection objects through occurrence identifiers derived from Specify GUIDs. Catalog numbers are exported as stable operational identifiers for manifest filenames and viewer URLs.

### Darwin Core Archive ETL

The [specify_darwincore_etl](https://github.com/Naturhistoriska/specify_darwincore_etl) repository provides a configurable ETL pipeline. It downloads zipped Darwin Core Archives, extracts them, parses `meta.xml`, applies term and header mappings, handles defaults, and writes normalized delimited text files.

For the IIIF workflow, the important outputs are:

- `occurrence.txt`
- `media_image.txt`
- `media_iiif.txt`

This stage isolates the manifest generator from archive layout details and gives the workflow a repeatable point for normalization, encoding control, deduplication, and validation.

### IIIF Manifest Generation

The [specify-iiif-manifest](https://github.com/Naturhistoriska/specify-iiif-manifest) repository generates IIIF Presentation API 3.0 manifests from the normalized ETL output. Collection-specific YAML configuration defines the Image API base URL, input files, output directory, rights, attribution, provider information, and metadata fields to include.

The generator:

- Loads occurrence, image media, and IIIF media rows.
- Converts exported image access URLs into Image API `info.json` URLs.
- Groups images by `occurrenceID`.
- Fetches Cantaloupe `info.json` responses to obtain dimensions and confirm image availability.
- Builds one manifest per collection object.
- Writes deterministic JSON files named with the collection object's `catalogNumber`.

Each manifest uses the URL exported in `media_iiif.csv` as its `id`. Its canvases reference the live IIIF Image API service, so derivatives remain dynamically served by Cantaloupe rather than being pre-rendered into the manifest store.

### Cantaloupe Image Server

The [cantaloupe-docker-deployment](https://github.com/Naturhistoriska/cantaloupe-docker-deployment) repository deploys Cantaloupe as a Docker service using Ansible. Cantaloupe serves the IIIF Image API endpoint used by both direct image URLs and generated manifests.

The deployment uses Cantaloupe's `FilesystemSource` with a delegate script, `delegates.rb`, to resolve requested identifiers across multiple image roots. This matters because Specify7 stores attachments in collection-specific folders. The delegate-based lookup allows Cantaloupe to serve Entomology, Geosciences, and mixed image roots without forcing all files into a single directory.

### nginx Public Front End

The same deployment repository configures nginx for the public `assets.nrm.se` service. nginx:

- Terminates TLS.
- Serves static manifests from `/manifest/`.
- Serves static viewer pages from `/viewer/`.
- Adds CORS headers for manifest reuse.
- Applies cache-control headers.
- Proxies IIIF Image API requests to Cantaloupe.

This gives external users and systems one public domain for image services, manifests, and viewers.

## Public URL Design

The Specify7 formatters generate predictable public URLs:

| Resource | URL pattern | Basis |
| --- | --- | --- |
| Image derivative | `https://assets.nrm.se/iiif/3/{attachmentLocation}/full/max/0/default.jpg` | Specify attachment location |
| Image service info | `https://assets.nrm.se/iiif/3/{attachmentLocation}/info.json` | Specify attachment location |
| IIIF manifest | `https://assets.nrm.se/manifest/{catalogNumber}.json` | Collection-object catalog number |
| Viewer | `https://assets.nrm.se/viewer/{catalogNumber}` | Collection-object catalog number |

The URLs are predictable from Specify data. They should be treated as durable operational URLs, not as permanent identifiers, unless redirect, alias, or tombstone policies are added for changed catalog numbers, moved attachments, or withdrawn records.

## Darwin Core Multimedia Mapping

The Darwin Core Archive export uses Multimedia extension rows to advertise both image resources and IIIF manifests.

Image rows include:

- `dcterms:identifier`: catalog number.
- `ac:accessURI`: IIIF image URL.
- `ac:associatedSpecimenReference`: object viewer URL.
- `dcterms:title`: attachment title.
- `dcterms:format`: `image/jpeg`.
- `dcterms:type`: `StillImage`.
- `ac:serviceExpectation`: `JPEG`.
- `dcterms:license`: `CC BY 4.0`.

Manifest rows include:

- `dcterms:identifier`: catalog number.
- `ac:accessURI`: IIIF manifest URL.
- `ac:associatedSpecimenReference`: object viewer URL.
- `dcterms:title`: catalog number.
- `dcterms:format`: `application/ld+json`.
- `dcterms:type`: `InteractiveResource`.
- `ac:serviceExpectation`: `IIIF`.
- `dcterms:license`: `CC BY 4.0`.

The export logic filters out non-public and unsupported attachment types. This keeps the IIIF publication layer focused on assets intended for public image access.

## Manifest Content

Generated manifests conform to IIIF Presentation API 3.0. Each manifest includes:

- A manifest `id` from the exported `media_iiif` row.
- A label built from catalog number and scientific name where available.
- Provider metadata for the Swedish Museum of Natural History.
- Rights and attribution metadata configured for the collection.
- Selected Darwin Core metadata fields, such as catalog number, scientific name, type status, class, order, family, and country.
- One canvas per image.
- A painting annotation on each canvas with an Image API 3 service reference.

Because manifests are static JSON files, they are simple to serve and cache. Because images are referenced through Cantaloupe services, derivative size, region, rotation, and format requests remain IIIF-compliant and dynamic.

## Operational Workflow

The operational sequence is:

1. A collection object and its public image attachments are managed in Specify7.
2. Specify7 generates a Darwin Core Archive on the configured schedule.
3. The archive includes occurrence records plus Multimedia extension rows for image and manifest resources.
4. The ETL downloads and normalizes the archive into tabular outputs.
5. The manifest generator joins occurrence and media data and validates images through Cantaloupe `info.json`.
6. One manifest JSON file is written per catalog number.
7. nginx serves generated manifests and viewers.
8. Cantaloupe serves image pixels and Image API service metadata from read-only Specify attachment roots.

This separation keeps responsibilities clear: Specify7 manages collection data, DwCA publishes structured metadata, ETL normalizes the export, the manifest generator creates Presentation API resources, Cantaloupe serves images, and nginx exposes the public web routes.


## Governance and Risk

The publication model depends on the export and serving layers exposing only media intended for public access. Current controls include DwCA filters for public and supported attachments, read-only image mounts, static manifest deployment, and infrastructure-level controls around the public asset service.

Important limitations remain:

- Manifest URLs depend on catalog numbers; changed catalog numbers require redirects or aliases to preserve continuity.
- Attachment-location-based image URLs depend on stable source paths or redirect handling.
- Cantaloupe delegate authorization currently treats requested files as public, so restricted media must be excluded from public image roots or handled by stricter delegate logic.
- Manifest generation depends on Cantaloupe availability because image dimensions are fetched from `info.json`.
- Static manifests must be regenerated when source metadata, rights, or image associations change.
- The manifest body is delivered as JPEG even when source files may have other internal formats.

## Recommended Improvements

The current architecture is functional and standards-aligned. Long-term reliability would be strengthened by:

- A documented identifier policy for manifests, image URLs, renamed catalog numbers, and withdrawn records.
- Redirect, alias, or tombstone behavior for changed or removed public resources.
- Automated IIIF Presentation validation for generated manifests.
- Provenance metadata recording source archive version and generation timestamp.
- Monitoring for Cantaloupe `info.json`, nginx manifest availability, and failed generation runs.
- A publication checklist for restricted, sensitive, or embargoed media.
- Optional collection-level IIIF Collections in addition to per-object manifests.

## Future Work

A more tightly integrated future approach would be to generate IIIF manifests from within Specify7 itself, using Specify7 app resources, stored queries, and attachment metadata. That option is assessed separately in [Specify7-native-IIIF-manifest-generation-proposal.md](Specify7-native-IIIF-manifest-generation-proposal.md). The short conclusion is that the idea is feasible, but should be implemented as asynchronous cached publication rather than synchronous manifest generation during record editing.

## Conclusion

This implementation provides a pragmatic way to publish internally managed Specify7 images as FAIR digital assets. Darwin Core Archive exports carry both occurrence data and multimedia access points; the ETL produces stable normalized inputs; the manifest generator creates object-level IIIF Presentation resources; Cantaloupe serves Image API requests; and nginx exposes manifests, viewers, TLS, CORS, and proxy routing.

The architecture works because it builds on existing institutional systems. Collection staff continue to manage records and attachments in Specify7, while scheduled exports and downstream automation turn selected public assets into standards-based resources. External users receive interoperable image services, manifests, and viewer links without direct access to the internal collection-management system.


