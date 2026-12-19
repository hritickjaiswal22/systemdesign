# Bitly

- Redis as a single source of truth
- Redis as a counter generator
- ID generation for the core deep dive of generating short codes
- Horizontal scaling of stateless read and write service for tackling scaling
- Simple but effective architecture using API Gateway (also Load Balancer , Rate Limiter, Common Middleware), separate Services , simple caching with invalidation, one DB with simple Database Replication and backup for backup and maybe a CDN 
- No complications of using Leader follower architecture, DB Sharding because simply they were not required.
- Consistency < Availability

# Dropbox

- Efficient , scalable and low latency with pause/resume asset upload using S3 Multipart Data Upload using Pre-Signed URLs
- Usual scaling via Horizontal scaling of stateless read and write services
- Scaling of reads via DB indexes (Metadata), Caching (Metdata) and CDN (Metadata and Assets) , Direct download from S3 or CDN and use of range headers for asset download
- Scaling of writes via use of pre-signed URLs, and direct upload.
- For security HTTPs, asset/file encryption at storage
- Client side compression
- Consistency < Availability

# Local Delivery Service

- For this problem the core focus was proper schema design and nearby Delivery Center calculation using DB values of latitudes and longitudes and POSTGIS
- Simple but effective architecture using API Gateway (also Load Balancer , Rate Limiter, Common Middleware), separate Services , simple caching with invalidation, one DB with read replicas
- Consistency > Availability

# FB News Feed

- Feed service via handling Fan Out on Read by making use of Fan Out on Write
- Async workers for writing post ids to feed of each follower
- Hybrid strategy for celebs (large follower counts)
- Use of DynamoDB
- Scaling of reads via DB indexes, Caching , CDN , Leader - Follower architecture with async data syncing and above and Cursor based pagination
- Scaling of writes via DB sharding using consistent hashing, async workers and hybrid strategy 
- Complicated architecture and advanced patterns are used.

# References

- https://gemini.google.com/app/e8346733e74a8661?hl=en-IN