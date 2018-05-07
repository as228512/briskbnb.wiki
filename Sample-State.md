```js
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "This home was fantastic, just what the kids and I needed!",
        user_id: 11,
        rating: 5
      },
      2: {
        id: 2,
        body: "The view this home had was simply breathtaking, will be coming again!",
        user_id: 12,
        rating: 4
      },
      3: {
        id: 3,
        body: "The ski slope was just a mile away, great area",
        user_id: 13,
        rating: 4
      }
    },
    users: {
      11: {
        id: 11,
        username: "one_chill_dude"
      }
      23: {
        id: 23,
        username: "frosty"
      },
      25: {
        id: 25,
        username: "ice_queen"
      },
      57: {
        id: 57,
        username: "snow_bro"
      }
    },
    locations: {
      11: {
        id: 1,
        lat: 43.2203,
        lng: 142.8635,
        picture_url: "a_real_image_url"
      }
      23: {
        id: 2,
        lat: 43.2203,
        lng: 142.8635,
        picture_url: "a_real_image_url_2"
      }
    },
    homes: {
      9: {
        id: 9,
        lat: 43.2203,
        lng: 142.8635,
        picture_url: "a_real_image_url"
      }
      10: {
        id: 10,
        lat: 43.2203,
        lng: 142.8635,
        picture_url: "a_real_image_url_2"
      }
    },
    bookings: {
      33: {
        id: 9,
        user_id: 11,
        home_id: 9
      }
      34: {
        id: 10,
        user_id: 25,
        home_id: 10
      }
    },
    trips: {
      33: {
        id: 9,
        booking_id: 9,
        picture_url: "a_real_image_url"
      }
      34: {
        id: 10,
        booking_id: 10,
        picture_url: "a_real_image_url"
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