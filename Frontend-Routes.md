## Frontend Routes

All routes are handled on the client via React Router. Protected routes require an authenticated session user.

## Frontend Routes

### Authentication

| Path     | Component   | Description                              |
|----------|-------------|------------------------------------------|
| /login   | `LoginPage`  | Login form              |
| /signup  | `SignupPage` | Signup form           |
| /        | `HomePage`   | Home page when logged in |

---

### Users

| Path             | Component           | Description                           |
|------------------|---------------------|---------------------------------------|                    
| /users/:userId   | `UserProfilePage`   | Public profile with posts/designs    |
| /me              | `MyProfilePage`     | Current user profile (editable avatar/bio)          |
---

### Designs

| Path                       | Component         | Description                           |
|----------------------------|------------------|---------------------------------------|
| /designs                   | `DesignListPage`    | List cucrrent user's designs          |
| /designs/new               | `DesignEditorPage` | Create new T-shirt Design|
| /designs/:designid         | `DesignDetailPage  | view a single design        |
| /designs/:designid/edit    | `DesignEditorPage`    | edit an existing design   |

---

### Posts

| Path                                 | Component       | Description                          |
|--------------------------------------|----------------|--------------------------------------|
| /feed                                | `FeedPage`     | Global feed of all posts |
| /feed/following                      | `FollowingFeedPage`  | Feed of post from followed users  |
| /posts/new                           | `PostFormPage`     | Create a post from an existing design               |
| /posts/:postId                       | PostDetailPage | View a single post with design, likes, comments | 
| /posts/:postId/edit                  | PostFormPage | Edit post caption

---

### Comments

| Path            | Component      | Description                        |
|-----------------|----------------|------------------------------------|
| /posts/:postId/comments   | CommentsList | List comments for a post |
| /comments/:commentId/edit | CommentEditModal | Edit an existing comment (modal/page)|


### Likes

| Path             | Component      | Description                           |
|------------------|----------------|---------------------------------------|                    
|    | `LikeButton`   | Toggle like/unlike with post components    |
---

### Follows

| Path            | Component      | Description                        |
|-----------------|----------------|------------------------------------|
| /follows                | FollowsPage | View Followers and following list |
| /follows/:followId/edit | FollowsEditPage | Edit follow_tag and follow_comment for a follow record|
---

### Settings

| Path             | Component      | Description                           |
|------------------|----------------|---------------------------------------|                    
|  /settings  | `SettingPage`   |Update account/profile settings    |
---

### Fallback

| Path             | Component      | Description                           |
|------------------|----------------|---------------------------------------|                    
|  * | `NotFoundPage`   |404 for unknown routes   |
---



