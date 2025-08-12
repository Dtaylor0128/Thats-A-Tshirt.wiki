# Backend API Routes

---
## Authentication 
| Method         | Endpoint                 | Description              | Expected Response Example (JSON)
|----------------|--------------------------|--------------------------|----------------------------------------------------|
| POST           | /api/auth/signup         | Register a new user      | { "user": {"id": 1, "email" : "user@email.com", "first-name": "Bobby", "last-name": "Bee"}}
| POST           | /api/auth/login          | Log in a user            | { "user": { "id": 1, "email": "user@email.com", "first_name": "Bobby", "last_name": "Bee" } }
| POST           | /api/auth/logout          | Logout of current user   | { "message": "Successfully logged out." }
| GET            | /api/auth/me              | Get session user         | { "user": { "id": 1, "email": "user@email.com", "first_name": "Bobby", "last_name": "Bee" } }



## Users
| Method         | Endpoint            | Description                             | Expected Response Example (JSON)
|----------------|---------------------|-----------------------------------------|-------------------------------------------|
| GET            | /api/users/:id      | Get user profile                        | { "user": { "id": 1, "username": "Bobby", "avatar_url": "...", "bio": "..." } } 
| PUT            | /api/users/:id      | Update user profile                    | { "user": { "id": 1, "avatar_url": "...", "bio": "Designer", "created_at": "...", "updated_at": "..." } }


## Designs
| Method         | Endpoint                             | Description                         | Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |---------------------------------------------|
| GET            | /api/designs     | List all designs for current user     | { "designs": [ { "id": 1, "title": "Sunset Tee", "created_at": "...", "updated_at": "..." }, ... ] }
| POST           | /api/designs     | Create a new design             | { "design": { "id": 2, "title": "Sunset Tee", "shirt_color": "#FF5733", "created_at": "...", "updated_at": "..." } }
| GET            | /api/designs/:id | Get a design by id (one)        | { "design": { "id": 2, "title": "Sunset Tee", "created_at": "...", "updated_at": "..." } }
| PUT            | /api/designs/:id | Update design                   | { "design": { "id": 2, "title": "Sunrise Tee", "created_at": "...", "updated_at": "..." } }
| DELETE         | /api/designs/:id | Delete a design                     | { "message": "Design deleted." }



## Posts
| Method         | Endpoint                             | Description                         |Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |--------------------------------------------------------|
| GET            | /api/posts                           | List all posts for current user     | { "posts": [ { "id": 1, "caption": "...", "created_at": "...", "updated_at": "..." }, ... ] 
| POST           | /api/posts                           | Create a post                       | { "post": { "id": 2, "design_id": 5, "caption": "Check this out!", "created_at": "...", "updated_at": "..." } }
| GET            | /api/posts/:id                       | Get post Details                    |{ "post": { "id": 2, "design_id": 5, "caption": "...", "created_at": "...", "updated_at": "..." } } |
| PUT            | /api/posts/:id                       | Update a post                       | { "post": { "id": 2, "caption": "Updated caption", "created_at": "...", "updated_at": "..." } }
| DELETE         | /api/posts/:id                       | Delete a post                       |{ "message": "Post deleted." }




## Comments
| Method         | Endpoint                             | Description                         |Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |------------------------------------------|
| GET            | /api/posts/:postId/comments          | List all comments for a post        | { "comments": [ { "id": 1, "content": "...", "created_at": "...", "updated_at": "..." }, ... ] }
| POST           | /api/posts/:postId/comments          | Add comment to a post               | { "comment": { "id": 2, "content": "...", "created_at": "...", "updated_at": "..." } }
| GET            | /api/comments/:id                    | Get a single comment                |{ "comment": { "id": 2, "content": "...", "created_at": "...", "updated_at": "..." } }
| PUT            | /api/comments/:id                    | Update comment                      | { "comment": { "id": 2, "content": "Fixed typo", "created_at": "...", "updated_at": "..." } }
| DELETE         | /api/comments/:id                    | Delete a comment                     | { "message": "comment deleted." }



## Likes
| Method         | Endpoint                             | Description                         | Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |-------------------------------------------|
| POST           | /api/likes                           | like a post                         | { "like": { "id": 1, "post_id": 2, "user_id": 5, "created_at": "...", "updated_at": "..." } }
| DELETE         | /api/likes/:id                       | Remove like               | { "message": "Like removed." }


## Follows
| Method         | Endpoint                             | Description                         |Expected Response Example (JSON)
|----------------|--------------------------------------|-----------------------------------  |------------------------------------------|
| GET            | /api/follows         | List all followers and following      | { "follows": [ { "id": 7, "follower_id": 1, "following_id": 11, "follow_tag": "Friend", "follow_comment": "Met at hackathon", "created_at": "...", "updated_at": "..." }, ... ] }
| POST           | /api/follows         | follow a user( tag + comment)              | { "follow": { "id": 7, "follower_id": 1, "following_id": 11, "follow_tag": "Collaborator", "follow_comment": "Built project together", "created_at": "...", "updated_at": "..." } }
| GET            | /api/follows/:id                    | Get a follow record                |{ "follow": { "id": 7, "follower_id": 1, "following_id": 11, "follow_tag": "Friend", "follow_comment": "Met at hackathon", "created_at": "...", "updated_at": "..." } }
| PUT            | /api/follows/:id                    | Update tag/comment                    | { "follow": { "id": 7, "follow_tag": "Inspiration", "follow_comment": "Love your shirt designs", "created_at": "...", "updated_at": "..." } }
| DELETE         | /api/follows/:id                    | unfollow a user                   | { "message": "Unfollowed successfully." }





---
# *Bonus Features*
## Filtering and Searching
| Method         | Endpoint                                | Description                       | Expected Response Example (JSON)
|----------------|-----------------------------------------|-----------------------------------|-------------------------------------|
| GET            | /api/posts?user=...                     | Filter post by user               | { "posts": [ ... ] }
| GET            | /api/posts/search?q=...                 | Search post by keyword            | { "posts": [ ... ] }
---
## Things to note
- All routes require authentication and are scoped to the current user.
- Lists return arrays (e.g., "posts": [...]); single resources return objects (e.g., "post": {...}).
- Error responses: { "error": "...", "message": "..." } with proper http status codes
- For follows, both a selected tag (string, e.g. "Collaborator") and a short optional comment are supported.
- Follows include both a selected tag (follow_tag) and an optional short comment (follow_comment).


