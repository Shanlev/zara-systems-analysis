# Zara Information System – Systems Analysis & Design

Academic project in systems analysis and design (B.A. in Management Information Systems).
The project models the information system of a fashion retail chain, covering online and in-store sales, inventory, returns, workforce and management reporting.

## Project scope

- **Requirements:** 50 use cases across customers, store staff, warehouse, HR, marketing and management
- **Use case specification:** full specification of UC002 – online item return, including alternative flows, exceptions and business rules
- **Architecture:** three-layer package diagram (Presentation, Domain, Technical Services)
- **Domain model:** class diagram with 40+ classes, associations, multiplicities and enumerations
- **Behavior:** sequence diagram for the online item return flow

## Diagrams

### Use case diagram – customer side
![Use case diagram – customer side](diagrams/usecase_1_customer.png)

### Use case diagram – internal operations
![Use case diagram – internal operations](diagrams/usecase_2_internal.png)

### Package diagram
![Package diagram](diagrams/package_diagram.png)

### Class diagram
![Class diagram](diagrams/class_diagram.png)

### Sequence diagram – UC002 online item return
![Sequence diagram](diagrams/sequence_return_item.png)

## Key design decisions

- **Order lines instead of items inside orders:** an `Order` is composed of `OrderLine` objects that reference catalog `Product` entries, so the same product can appear in many orders.
- **Stock per branch:** `StockLevel` holds the quantity of a product in a specific store, instead of a single stock field on the product.
- **Returns and refunds as first-class objects:** `Return`, `Refund` and `Shipment` support the return process from request to refund.
- **Layered architecture:** the user interface depends only on the domain layer, and only the technical services layer talks to the database and to external systems (credit clearing, shipping provider).
- **No card data in the system:** payments go through an `IPaymentGateway` interface, so card details stay with the clearing company.

## Repository structure

```
diagrams/          PNG exports of all diagrams
diagrams/source/   Editable draw.io files (open at app.diagrams.net)
docs/              Use case list and the UC002 specification
```

## Tools

UML · draw.io · requirements analysis · use case modeling · process mapping
