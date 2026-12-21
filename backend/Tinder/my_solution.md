# Functional Requirements

1. Users can create a profile with preferences (e.g. age range, interests) and specify a maximum distance.
2. Users can view a stack of potential matches in line with their preferences and within max distance of their current location.
3. Users can swipe right / left on profiles one-by-one, to express "yes" or "no" on other users.
4. Users get a match notification if they mutually swipe on each other.

# Non - Functional Requirements

1. Highly scalable 
2. Low latency for swipes

# Data Entities

1. users
2. user_preferences
3. user_interests
4. matches
5. notifications

# API Interface

1. POST /users {
   email 
   password
   }
2. POST /user_preferences {
   min_age
   max_age
   gender_preference
   lat
   long
   city
   }
3. POST /matches {
   user_id
   value : T/F
   }
4. GET /search?max_dist={val} 

# Architecture


# Mistakes

1. Over-complicating requirements
2. **When thinking about scale or scalability think - think only Daily Active Users (DAU) , number of reads in a day and number of writes in day**.
3. While listing Non-Functional requirements be specific **which operation should be low latency , highly consistent , etc**.
4. Lack of knowledge of Geospatial data working using PostGres - https://youtu.be/agFsGDJxjwA, https://supabase.com/docs/guides/database/extensions/postgis
5. Unaware of limits of PostGres in terms of number of optimal reads and writes - https://gemini.google.com/app/b8964a51cfca01c9?hl=en-IN (So basically for reads <= 7k QPS no read replicas required. And for writes above 4k QPS will require sharding , or async processing or cache gating)
6. Unaware of limits of PostGres in terms of memory and size (~1–10 TB)
7. **Remember Shard-Key can be a Compound Key with logic**.