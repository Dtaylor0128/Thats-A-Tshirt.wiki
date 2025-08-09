#  Database Schema

![alt](url)
![IMG_2904](https://github.com/user-attachments/assets/e3cb13bb-12b5-40bd-a617-529620e4b3c5)



---

## Users

| Column Name    | Data Type | Details                           |
|----------------|-----------|-----------------------------------|
| id             | INT       | Primary key, auto-increment       |
| username       | VARCHAR   | Unique, Required, indexed         |
| email          | VARCHAR   | Unique, required, indexed         |
| password_hash  | TEXT      | Hashed password, required         |
| avatar_url     | VARCHAR   | profile picture URL               |
| bio            | VARCHAR   | short bio                         |
| created_at     | TIMESTAMP | Set when user is created          |
| updated_at     | TIMESTAMP | Updated whenever user is modified |

### Column Descriptions

- **id**: A unique integer that identifies each user. Automatically increments.
- **username**: User's username. Must be unique and is required for login.
- **email**: User's email address. Must be unique and is required for login.
- **password_hash**: The hashed password string used for user authentication.
- **avatar_url**: Users profile image.
- **bio**: The user's short bio.
- **created_at**: Timestamp marking when the user was created.
- **updated_at**: Timestamp marking when the user was last updated.

### Associations

- **User has many Designs**  
  Each user can own multiple designs. The `designs` table has a `user_id` foreign key linking to `users.id`.
  
- **User has many Posts**  
  Each user can have multiple posts. The `posts` table has a `user_id` foreign key linking to `users.id`.
  
- **User has many comments**  
  Each comment is created by a user. The `comments` table has a `user_id` foreign key linking to `users.id`.

- **User has many likes**  
  Each like is created by a user. The `likes` table has a `user_id` foreign key linking to `users.id`.

- **User has many follower and is following many users**  
  Each follow is created by a user. The `follows` table has a `following_id` and `follower_id` foreign key linking to `users.id`.
---

## Designs

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| user_id       | INT         | Foreign key  users(id), indexed        |
| name          | VARCHAR     | Design Title                           |
| svg_data      | TEXT        | SVG or JSON with design/canvas state   |
| shirt_color   | VARCHAR     | HEx color or color name                |
| description   | TEXT        | Description optional                   |  
| created_at    | TIMESTAMP   | Set when user is created               |
| updated_at    | TIMESTAMP   | Updated whenever user is modified      |



### Column Descriptions

- **id**: Unique identifier for each design. Auto-increments.
- **user_id**: Foreign key referencing the user who owns the design.
- **name**: The title or name of the design.
- **created_at**: Timestamp of when the design was created.
- **updated_at**: Timestamp of the last update to the design.

### Associations

- **Designs belong to User**  
  Each design is owned by one user, linked by `user_id` to `users.id`.
  
- **Design has many Posts**  
  Each design can be used with post. The `Posts` table has a `design_id` foreign key referencing `design.id`.
- ** Future: designs can be reused across many posts and items( hoodies, hats, etc)
---

## Posts

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| user_id       | INT         | Foreign key  users(id), indexed        |
| design_id     | INT         | Foreign key  designs(id), indexed      |
| caption       | TEXT        | user provided description w/post       |
| created_at    | TIMESTAMP   | When post was created                  |
| updated_at    | TIMESTAMP   | When post was last updated             |

### Column Descriptions

- **id**: Unique identifier for each post. Auto-increments.
- **user_id**: Foreign key linking the user who owns the design.
- **design_id**: Foreign key linking  the design with post.
- **caption**: The design description.
- **created_at**: Timestamp when the post was created.
- **updated_at**: Timestamp of the post last update.

### Associations

- **Post belongs to user**  
  Each post belongs to one user `user_id`.
  
- **Post belongs to design**  
  Post belongs to design  via `design_id`.

- **Post has many comment**  
  Post linked to comments via `post_id`.
  
- **Post has many Likes**  
- **Post can be liked and commented by many users**  
 

---

## Comments

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| user_id       | INT         | Foreign key  users(id), indexed                |
| post_id       | INT         | Foreign key → posts(id), indexed     |
| content       | TEXT        | The comment text                       |
| created_at    | TIMESTAMP   | When comment was created                  |
| updated_at    | TIMESTAMP   | When comment was last updated             |

### Column Descriptions

- **id**: Unique identifier for each comment. Auto-increments.
- **user_id**: Foreign key linking the comment to its owner (user).
- **post_id**: Foreign key linking the comment to post
- **content**: Comment description.
- **created_at**: Timestamp when the comment was created.
- **updated_at**: Timestamp of the comment last update.

### Associations

- **comment belongs to User**  
  Each comment is owned by one user (`user_id`).
  
- **comment belongs to Post**  
 Each comment belongs to a post `post_id`

---

## Likes

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto-increment            |
| user_id       | INT         | Foreign key   users(id), indexed       |
| post_id       | INT         | foreign key posts(id), indexed                         |
| created_at    | TIMESTAMP   | Twhen like was created                             |

### Column Descriptions

- **id**: Unique identifier for each like. Auto-increments.
- **user_id**: Foreign key referencing the user who created the like.
- **post_id**: Foreign key referencing user who created post.
- **created_at**: Timestamp when the like was created.

### Unique Constraints
- ** Only one Like per post. 

### Associations

- **Like belongs to User**  
  Each like is created by one user.

- **Like belongs to Post**  
  Each like is created by for one post.
  


---

## follows 

| Column Name   | Data Type   | Details                                |
|---------------|-------------|----------------------------------------|
| id            | INT         | Primary key, auto             |
| follower_id   | INT         | Foreign key users(id) , indexed               |
| following_id  | INT         | Foreign key users(id), indexed           |
| follow_tag    | VARCHAR     | required, reason for follow( selected predefined list)|
| follow_comment| TEXT        | optional ( short written note why you follow, 100chars)|
| created_at    | TIMESTAMP   | when follow was created                             |
| updated_at    | TIMESTAMP   | When follow was last updated                          |

### Column Descriptions

- **id**: Unique identifier for each follow Auto-increments.
- **followers_id**: Foreign key linking to a user.
- **following_id**: Foreign key linking to a user.
- **follow_tag**: One of a set list of reasons for following (e.g. ‘Friend’, ‘Inspiration’, ‘Collaborator
- **created_at**: Timestamp when the follow was created.
- **updated_at**: Timestamp of the follow last update.

### Unique Constraints
- ** one follow per pair following_id, followers_id 

### Associations

- **follow belongs to User**  
  Each follow is created by one user. follower_id (the follower)

- **follow belongs to User**  
  Each follow is created by one user. following_id ( the followed)
---
###Indexes/Constraints
 - All foreign keys are indexed.
 - All `id` columns are primary keys, auto-incremented.
 - All `user_id/post_id/design_id/follower_id/following_id` foreign keys reference their parent table.
 - Likes and Follows have unique constraints on relevant pairs to prevent duplicates.
