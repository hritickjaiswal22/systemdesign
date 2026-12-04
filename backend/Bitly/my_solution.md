
# Functional Requirements

- Accounts should be able to shorten a url
- Users on visiting the shortened url should be redirected to original url source

# Non - Functional Requirements

- Low latency (200 -  300ms)
- High Availability (99.999% Uptime)
- High Scalability
-  Read heavy system

# Architecture

![[Bitly Architecture.jpg]]
## Write path concepts

- Request reaches the write service 
- The service generates UUID v7 key
- Then for that key finds the shard using **Consistent Hashing**
- And use that uuid as the primary key for storage 
- Stores it in that shard 
- Returns success with that code

## Read path concepts

- Request along with shortened code or id 
- Use consistent hashing for finding out the shard 
- Visit the shard query the PK
- Get the original url source
- Redirect to the original url source with status code 302 or 301

# Data Entities

1. accounts
2. mappings

# Interface

POST /shorten
body =  {
url 
}

GET /visit?code={code}

# Optimizations

- Consistent Hashing
- 1 Master n Slave Shards 
- Caching 
- CDNs
- Async data synchronization
- Will have to manage cache invalidation 
- Will have to manage CDN data storage and invalidation

## Trade offs

- Stale data because of async data sync
- Will have to handle hot nodes for consistent hashing