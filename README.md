# Arkivum EDEN Wrapper

The Arkivum EDEN Wrapper connects partners in the [EOSC EDEN project](https://eden-fidelis.eu/) to selected digital preservation and file analysis capabilities provided by Arkivum.

It provides a common, partner-facing interface to Arkivum's existing processing services. Partners can submit requests, monitor processing and retrieve results without needing to integrate directly with Arkivum's internal application interfaces or individual processing tools.

The Wrapper coordinates requests and collects and presents the resulting information. Arkivum performs the underlying file analysis and preservation processing.

## Services

Each service has its own documentation covering its purpose, availability, usage, output and applicable EDEN specifications.

| Service | Description | Availability | Documentation | Repository |
| --- | --- | --- | --- | --- |
| **Data Quality Assessment (DQA)** | Reports selected technical quality evidence, including file attributes, checksums, virus scan results, file format identification and available metadata. | Available | [DQA documentation](https://eosc-eden.github.io/arkivum-dqa/) | [arkivum-dqa](https://github.com/EOSC-EDEN/arkivum-dqa) |
| **File Format Identification Service (FFIS)** | Identifies file formats using multiple tools and signature sources, returning candidate identifiers and available identification provenance. | Available | [FFIS documentation](https://eosc-eden.github.io/arkivum-ffis/) | [arkivum-ffis](https://github.com/EOSC-EDEN/arkivum-ffis) |
| **Metadata Extraction Service (MES)** | Provides a separate service for metadata extraction, aligned with the EDEN MES specification as far as practicable. | Under development | [MES documentation](https://eosc-eden.github.io/arkivum-mes/) | [arkivum-mes](https://github.com/EOSC-EDEN/arkivum-mes) |
| **SIP2AIP Factory** | Generates Archival Information Packages (AIPs) from submitted material and enables their retrieval through the Wrapper. | Under development | [SIP2AIP documentation](https://eosc-eden.github.io/arkivum-sip2aip/) | [arkivum-sip2aip](https://github.com/EOSC-EDEN/arkivum-sip2aip) |

File format identification and some metadata extraction are also available as part of DQA. DQA currently covers selected technical quality evidence rather than all aspects of data quality assessment.

The Wrapper is being developed to expose the services through individual service-specific paths. Consult each service's documentation for its current or planned location and supported interface.

## Request access

Access is provided to authorised EDEN partners.

**[Request access to the Arkivum EDEN services](https://docs.google.com/forms/d/1kDabnoyT7LsNsdNxCotgrQDlDQqAfmTzhy4WEnIgPxM/viewform)**

Complete the registration form to request access. Arkivum will arrange access and provide the relevant service location and authentication instructions. Organisations are provisioned with their own tenant to separate their data, and service accounts are provided for programmatic API access.

Do not include credentials in requests for support, shared examples or public repositories.

## Using the Wrapper

The Wrapper supports programmatic access through its API and interactive use through its web interface, where available. The general workflow is:

1. Request access and authenticate.
2. Upload or stage the files or dataset to be processed.
3. Submit a request for the desired service.
4. Monitor the request until processing completes.
5. Retrieve the available results.

Consult the relevant service documentation above for service-specific instructions, request options, supported outputs and limitations.

## About this repository

This repository is the shared documentation entry point for the Arkivum EDEN services. Service-specific documentation is maintained in the separate EOSC EDEN repositories linked above.

The underlying Arkivum application and preservation infrastructure are operated by Arkivum. This repository does not provide a standalone installation of the Arkivum platform.
