# Functional Requirements

1. Customers should be able to query availability of items, deliverable in 1 hour, by location (i.e. the effective availability is the union of all inventory nearby DCs).
2. Customers should be able to order multiple items at the same time.

# Non - Functional Requirements

1. Availability requests should be fast (<100ms) to support use-cases like search.
2. Ordering should be strongly consistent: two customers should not be able to purchase the same physical product.
3. System should be able to support 10k DCs and 100k items in the catalog across DCs.
4. Order volume will be O(10m orders/day)

# Data Entities

![[Pasted image 20261211104817.png]]

# API Interface

![[Pasted image 20261211104854.png]]

# Architecture

![[Pasted image 20261211105436.png]]