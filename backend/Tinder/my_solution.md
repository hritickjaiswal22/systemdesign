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

