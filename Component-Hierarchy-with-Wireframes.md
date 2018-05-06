# Briskbnb Component Hierarchy

## General
+ `App`
  + `NavBar`
  + `MainPage`
  + `(Bonus Footer)` `(Bonus styling)`

## Session Form
+ `SessionFormContainer`
  + `SessionForm`

![Session form container](https://i.imgur.com/RIoN5mG.png)

---

## Sign Up Form
+ `SignUpFormContainer`
  + `SignUpForm`

![Sign up form container](https://i.imgur.com/oxGSBsQ.png)

---

## Dashboard / Dashboard (logged In)
+ `LocationIndexContainer`
  + `LocationIndex` `(reusable [in trips])`
    + `LocationIndexItem`
+ `UserSearchBarContainer (homepage)`
  + `UserSearchBarIndex`
    + `UserSearchBarIndexItem`

![Dash board](https://i.imgur.com/ywKiWvK.png) **/**
![Dash board (logged in)](https://i.imgur.com/Wvz2F9J.png) **/**
![Location index container](https://i.imgur.com/Vy7SIsA.png) **/**
![User search bar container](https://i.imgur.com/GM5EQ8C.png) **/**


---

## Homes Show
+ `HomesIndexContainer`
  + `HomesIndex`
    + `HomesIndexItem`

![Homes index container](https://i.imgur.com/Xru3rUy.png)

---

## Home Show
+ `BookingsFormContainer`
+ `CommentsIndex`
  + `CommentsIndexItem`

![Home show](https://i.imgur.com/XqAPJOF.png)

---

## Trips Show
+ `TripsIndexContainer`
  + `TripsIndex`
    + `TripsIndexItem`

![Trips index container](https://i.imgur.com/NTAZrgX.png)

---

## User Search Nav
+ `UserSearchIndexContainer`
  + `UserSearchIndex`
    + `UserSearchIndexItem`

![User search index container nav](https://i.imgur.com/WO86BK7.png)

---

## User Search Nav (logged in version)
+ `UserSearchIndexContainer`
  + `UserSearchIndex`
    + `UserSearchIndexItem`

![User search index container nav](https://i.imgur.com/BSdWj12.png)