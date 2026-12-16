
**This is a classic system design problem dealing with fan-out and data management**.

**The hard part of this design is going to be dealing with the potential of users who are following a massive number of people, or people with lots of followers (a problem known as "fan out")**.

# Functional Requirements

1. Users should be able to create posts.
2. Users should be able to friend/follow people.
3. Users should be able to view a feed of posts from people they follow, _in reverse chronological order_ (newest first).
4. Users should be able to page through their feed.

# Non - Functional Requirements

1. The system should be highly available (prioritizing availability over consistency). We'll tolerate up to 1 minute of post staleness (eventual consistency).
2. Posting and viewing the feed should be fast, returning in < 500ms.
3. The system should be able to handle a massive number of users (2B).
4. Users should be able to follow an unlimited number of users, users should be able to be followed by an unlimited number of users.

# Data Entities

1. **User**: A user in our system.
2. **Follow**: A uni-directional link between users in our system.
3. **Post**: A post made by a user in our system. Posts can be made by any user, and are shown in the feed of users who follow the poster.

# API Interface

```
POST /posts 
{
    "content": { }
}
// -> 200 OK
{
    "postId": // ...
}
```

```
PUT /users/[id]/follow
{ }
// -> 200 OK
```

```
GET /feed?pageSize={size}&cursor={timestamp?}
{
    items: Post[],
    nextCursor: string
}
```

# Architecture

![[Pasted image 20261216113908.png]]
