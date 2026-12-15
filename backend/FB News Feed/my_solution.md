# Functional Requirements

1. Users should be able to create posts.
2. Users should be able to friend/follow people.
3. Users should be able to view a feed of posts from people they follow, _in reverse chronological order_ (newest first).
4. Users should be able to page through their feed.

**Below the line (out of scope):**

- Users should be able to like and comment on posts.
- Posts can be private or have restricted visibility.

# Non - Functional Requirements

1. Availability > Consistency (CAP) , Highly Available (99.999%)
2. Highly Scalable (2B DAU)
3. Users posts should contain text and images
4. Low latency operations (100 - 300 ms)

# Data Entities

- users
- posts
- follows
- comments

# API Interface

1. GET /feed?cursor={val}
2. GET /users/{userId}
3. GET /posts/{postId}
4. GET /comments/{postId}
5. POST /posts {
   content
   mediaIds []
   }
6. POST /follows {
   followeeId 
   }

# Architecture

![[1797299999300.jpg]]

- Scaling writes by use of shards 
- Scaling of reads by read replicas and secondary indexes or lookup tables
- Horizontal scaling of servers
- CDN for caching of public posts and static assets
- Cache for well caching of queries and secondary indexes
- Async sync for eventual consistency 
- Idempotency and retries and dead letter queues


# Mistakes

1. There was no problem with the original Functional Requirements very very close just off by a few things.
   ![[Pasted image 20261215062428.png]]
2. **Its good that you are thinking about shard key but also remember that secondary indices and their sharding and their optimized write also needs to be thought of**. (https://gemini.google.com/app/e40d6e5ef57bcfb0?hl=en-IN)
3. 

