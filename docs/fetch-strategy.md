# AutoLoc – Fetch Strategies and Cascade Choices

## 1. Introduction

This document explains the fetch strategies and cascade configurations used for the JPA relationships in the AutoLoc application.

LAZY fetching is used for relationships to avoid loading unnecessary data and improve application performance.

## 2. Relationship Configuration

| Association | Fetch Strategy | Cascade | Justification |
|---|---|---|---|
| Agence – Vehicule | LAZY | None | Vehicles should remain independent of the agency lifecycle. |
| Agence – Employe | LAZY | None | Employees should not be automatically deleted when an agency is deleted. |
| Vehicule – Equipement | LAZY | None | Equipment can be shared between vehicles, so independent lifecycle management is required. |
| Client – Reservation | LAZY | PERSIST | Reservations can be persisted when a new client is created. |
| Reservation – Vehicule | LAZY | None | Vehicles have an independent lifecycle from reservations. |
| Reservation – Contrat | LAZY | ALL | The contract follows the reservation lifecycle. |
| Vehicule – Maintenance | LAZY | PERSIST | Maintenance records can be persisted with a vehicle. |

## 3. Contract and Payment Relationship

The Contract–Payment relationship uses:

- FetchType.LAZY
- CascadeType.ALL
- orphanRemoval = true

Payments depend on their contract. Therefore, persisting, updating or deleting a contract can propagate to its payments. Removing a payment from the contract collection also removes it from the database.

## 4. LAZY versus EAGER

LAZY loading retrieves associated data only when it is accessed. This reduces unnecessary database queries and improves performance.

EAGER loading retrieves associated data immediately when the parent entity is loaded. Although convenient, it can increase query costs and load unnecessary information.

For this reason, LAZY is preferred for the AutoLoc relationships.

## 5. Conclusion

The selected fetch and cascade strategies ensure efficient data loading and appropriate entity lifecycle management. They also help maintain consistency between related entities while avoiding unnecessary database operations.