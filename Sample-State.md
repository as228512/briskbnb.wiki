```js
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "This home was fantastic, just what the kids and I needed!",
        author_id: 11,
        rating: 5,
      },
      2: {
        id: 2,
        body: "The view this home had was simply breathtaking, will be coming again!",
        author_id: 12,
        rating: 4,
      },
      3: {
        id: 3,
        body: "The ski slope was just a mile away, great area",
        author_id: 13,
        rating: 4,
      }
    },
    users: {
      11: {
        id: 11,
        username: "one_chill_dude",
      }
      23: {
        id: 23,
        username: "frosty",
      },
      25: {
        id: 25,
        username: "ice_queen",
      },
      57: {
        id: 57,
        username: "snow_bro",
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signUp: ["Username is already taken"],
    bookings: ["Date range conflicts with another booking"]
  },
  session: { id: 57 }
}
```