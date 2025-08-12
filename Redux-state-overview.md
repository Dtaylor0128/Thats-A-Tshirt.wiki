## Redux state overview

Here is an example of how the Redux state will be structured. The state will remain normalized, storing entities by their IDs for easy lookup and efficient updates. This will help keep data simple and consistent CRUD operations around the app

```js{
  // 1. Authentication/session data (global)
  session: {
    user: {
      id: 1,
      username: "alexshirt",
      email: "alex@email.com",
      avatar_url: "https://...",
      bio: "Loves colorful tees!"
      // created_at, updated_at, etc.
    }
  },

  // 2. All users (for feed, follows, profiles, etc.) - Indexed by user id for fast access.
  users: {
    byId: {
      1: {
        id: 1,
        username: "alexshirt",
        avatar_url: "...",
        bio: "...",
        created_at: "...",
        updated_at: "..."
      },
      2: { /* ...other users... */ }
    },
    allIds: [1, 2 /* ...more user ids... */]
  },

  // 3. Designs - All shirt designs (SVG/canvas data)
  designs: {
    byId: {
      11: {
        id: 11,
        user_id: 1,
        title: "Sunset Gradient",
        svg_data: "<svg>...</svg>",
        shirt_color: "#FF5733",
        description: "Inspired by beach sunsets.",
        created_at: "...",
        updated_at: "..."
      }
      // more design objects...
    },
    allIds: [11, /* ...more design ids... */]
  },

  // 4. Posts - Feed of t-shirt ideas (links user, design, caption, likes, etc.)
  posts: {
    byId: {
      101: {
        id: 101,
        user_id: 1,
        design_id: 11,
        caption: "This is my latest tee!",
        likes: [22, 23], // Like IDs
        comments: [501, 502], // Comment IDs
        created_at: "...",
        updated_at: "..."
      }
      // more posts...
    },
    allIds: [101, /* ...more post ids... */]
  },

  // 5. Comments - All post comments
  comments: {
    byId: {
      501: {
        id: 501,
        post_id: 101,
        user_id: 2,
        content: "Cool idea!",
        created_at: "...",
        updated_at: "..."
      }
      // more comments...
    },
    allIds: [501, /* ...more comment ids... */]
  },

  // 6. Likes - Each like (indexed, but you could also just count likes and track if user has liked)
  likes: {
    byId: {
      22: {
        id: 22,
        user_id: 2,
        post_id: 101,
        created_at: "...",
        updated_at: "..."
      }
      // more likes...
    },
    allIds: [22, /* ...more like ids... */]
  },

  // 7. Follows - All follow relationships & CRUD data (including tag/comment)
  follows: {
    byId: {
      31: {
        id: 31,
        follower_id: 1,
        following_id: 2,
        follow_tag: "Inspiration",
        follow_comment: "Love your style!",
        created_at: "...",
        updated_at: "..."
      }
      // more follows...
    },
    allIds: [31, /* ...more follow ids... */]
  },

  // 8. UI State (modals, toasts, loading, etc)
  ui: {
    loading: false,
    error: null,
    // ...active modal/page section
  }
}

