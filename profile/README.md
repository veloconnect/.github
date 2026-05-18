# Veloconnect

Veloconnect is an XML-based interoperability standard for the exchange of product, availability, ordering, receipt and sales data between bicycle retailers, manufacturers, distributors and ERP systems.

The standard defines structured interfaces for digital business processes in the bicycle industry and is widely used across ERP systems, suppliers and service providers in the European bicycle industry.

Veloconnect is maintained and coordinated by DiBike – Digitize Bike Business Group together with ERP providers, manufacturers, distributors, associations and technical partners.

## Official Documentation

- Overview of modules: https://www.veloconnect.de/dokumentation
- German Documentation: https://veloconnect.atlassian.net/wiki/spaces/DOKUMENTAT/overview
- English Documentation: https://veloconnect.atlassian.net/wiki/spaces/DocEN/overview

## GitHub Organization

This GitHub organization provides:

- Official XSD schemas
- Technical resources
- Bruno/Postman collections
- Example API requests
- Developer resources for implementation and testing

The XSD schemas published in this repository are the authoritative technical definitions of the Veloconnect standard.

## Supported Versions

Currently maintained versions and modules:

| Version | Module | Purpose |
|---|---|---|
| VC 1.1 | Core B2B | Product data, availability, ordering |
| VC 1.3 | Receipt | Order confirmations, delivery notes, invoices |
| VC 1.4 | Stock B2B / B2C | Retailer stock reporting |
| VC 1.5 | Catalog | Extended product and media data |
| VC 1.6 | Sales B2B / B2X | Sales data transmission |

## Repositories

| Repository | Description |
|---|---|
| veloconnect-standard | Official XSD schemas and standard documentation |
| postman | Bruno/Postman collections with example requests |

## Getting Started

### Requirements

To work with Veloconnect you typically need:

- Veloconnect server access
- BuyersID
- Password
- XML-capable client or ERP system
- Bruno or Postman for testing

### Typical Workflow

1. Retrieve server profile (`GetProfileRequest`)
2. Authenticate against the Veloconnect server
3. Execute business requests
4. Process XML responses according to the official XSD schemas

### Example Modules

| Module | Example Request |
|---|---|
| Profile | GetProfileRequest |
| Search | TextSearchRequest |
| Item | GetItemDetailsRequest |
| Order | CreateOrderRequest |
| Receipt | ReceiptRequest |
| Stock | StockTransmitRequest |
| Sales | SaleTransmitRequest |

## Implementation Notice

Veloconnect implementations should follow the official XML schemas and documentation as closely as possible.

Interoperability between ERP systems, suppliers and service providers depends on consistent implementation of the standard.

Receiving systems are encouraged to implement tolerant XML processing and should avoid unnecessarily strict validation against XSD schemas in productive environments whenever reasonable and technically safe.

## Testing & Certification

DiBike and its technical partners support interoperability testing and certification of Veloconnect implementations.

The official Veloconnect testsuite and interoperability resources are available at:

- https://dibike.org/testsuite

## Governance

Veloconnect is governed and coordinated by:

DiBike – Digitize Bike Business Group GmbH & Co. KG

The standard is developed together with:

- ERP providers
- manufacturers
- distributors
- retail organizations
- industry associations
- technical implementation partners

## Feedback

Technical feedback and implementation issues may be submitted via GitHub Issues.

Official changes to the Veloconnect standard are coordinated through the Veloconnect technical board and governance process.

## License

The Veloconnect XML schemas are published under the OASIS UBL License.
Veloconnect itself is an independent industry standard for the bicycle industry.

Copyright © DiBike Digitize Bike Business Group GmbH & Co. KG
