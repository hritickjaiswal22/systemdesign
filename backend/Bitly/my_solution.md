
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

# Mistakes of my solution 

1. Not thinking simple enough. Why directly jump to complicated concepts like sharding ???
2. Way too complicated using - Sharding, Consistent Hashing , etc where there was absolute no need for it. **Note - Do a quick calculation of the size of the tables like** :
	   Each row in our database consists of a short code (~8 bytes), long URL (~100 bytes), creationTime (~8 bytes), optional custom alias (~100 bytes), and expiration date (~8 bytes). This totals to ~200 bytes per row. We can round up to 500 bytes to account for any additional metadata like the creator id, analytics id, etc. If we store 1B mappings, we're looking at 500 bytes * 1B rows = 500GB of data. The reality is, this is well within the capabilities of modern SSDs.
3. Did not account for shading key another complication.
4. Not using DB indexes.
5. **Note for scaling reads you can also horizontally scale the read service**.

# Core patterns for this problems

1. Scaling Reads - Solutions are using DB Indexes , Caching and CDNs
2. **Redis as a global counter**. 