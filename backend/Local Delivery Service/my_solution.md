# Functional Requirements

1. Customers should be able to query availability of items, deliverable in 1 hour, by location (i.e. the effective availability is the union of all inventory nearby DCs).
2. Users should be able to order multiple products

# Assumptions

1. There is no concept of loose items i.e. there are bags of potatoes, packets of milk, oil etc.

# Non - Functional Requirements

1. Consistency > Availability 
2. Low latency for products query

# Data Entities

1. users
2. distribution_centers
3. products
4. inventory
5. orders
6. order_items

# API interface

1. GET /products?lat={val}&long={val}
2. POST /orders {
   items : {productId, quantity}[]
   }

# Architecture

![[1796959900546.jpg]]

# Optimizations 

1. Use of POSTGis and indexes and concept of cities for smaller search spaces
2. Use of Redis for caching of distribution centers , users, products
3. Use of column constraints and pessimistic row locks

# Mistakes
1. (Not a mistake but...) Missed a part of core requirement the availability 
2. Forgot pagination
3. Missed availability lookups incorporate traffic and drive time
4. Missed mentioning horizontal scaling of services
5. Missed scaling of reads via Read replicas
6. Missed scaling of writes via db sharding 