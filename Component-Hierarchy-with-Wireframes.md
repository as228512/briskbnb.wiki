# Briskbnb Component Hierarchy

## General
+ `App`
  + `NavBar`
  + `MainPage`
  + `(Bonus Footer)` `(Bonus styling)`

## Session Form
+ `SessionFormContainer`
  + `SessionForm`

![session-form](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_session_page.png)

---

## Sign Up Form
+ `SignUpFormContainer`
  + `SignUpForm`

![session-form](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_session_page.png)

---

## Dashboard / Dashboard (logged In)
+ `LocationIndexContainer`
  + `LocationIndex` `(reusable [in trips])`
    + `LocationIndexItem`
+ `UserSearchBarContainer (homepage)`
  + `UserSearchBarIndex`
    + `UserSearchBarIndexItem`

[User Search Bar](https://imgur.com/a/xqycli5)
![dashboard](https://imgur.com/a/xqycli5)
![dashboard](https://imgur.com/a/D4sf1Kk)
![dashboard](https://imgur.com/a/5373NnC)
![dashboard](https://imgur.com/a/wVAK3zG)
![dashboard](https://imgur.com/a/xqycli5)

---

## Homes Show
+ `HomesIndexContainer`
  + `HomesIndex`
    + `HomesIndexItem`

![chirp-show](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_show_chirp_page.png)

---

## Home Show
+ `HomeIndexContainer`
  + `BookingsForm`
+ `CommentsIndex`
  + `CommentsIndexItem`

![chirp-show](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_show_chirp_page.png)

---

## Trips Show
+ `TripsIndexContainer`
  + `TripsIndex`
    + `TripsIndexItem`

![chirp-show](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_show_chirp_page.png)

---

## User Search Nav
+ `UserSearchIndexContainer`
  + `UserSearchIndex`
    + `UserSearchIndexItem`

![user-search](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_user_search.png)

---

## User Search Nav (logged in version)
+ `UserSearchIndexContainer`
  + `UserSearchIndex`
    + `UserSearchIndexItem`

![user-search](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_user_search.png)