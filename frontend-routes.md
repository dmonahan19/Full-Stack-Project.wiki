Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)

The following routes, defined in `App`, will render components under `NavBar` (infinite scrolling)

+ `/`
  + `SessionForm`(log in)
+ `/`
  + `SessionForm` (sign up)
+ `/`
  + `HomeFeed`
    + `PinIndex`(shows all of the pins of every user)
+ `/users/:userId`
  + `ProfileComponent`
  + `BoardIndexByUser (when you first go to profile it shows your boards listed out)`
+ `/users/:userId/boards`
  + `ProfileComponent`
  + `BoardIndexByUser (when you actually click on the board link on your profile you see all your 
     boards)`
  + `BoardForm(create)`
+ `/boards/:boardId`
  + `BoardShow`(needs to show all the pins on the specific board)`
  + BoardForm(edit)
  + PinForm(edit)
+ `/users/:userId/pins`
  + `ProfileComponent`
  + `PinIndexByUser`(shows all of the users pins)
+ `/pins/:pinId`
  + `PinShow`(shows the one pin the user clicks on)
+ `/pin/new`
  + `PinForm(create)
+ `/users/:followers/pins`
  + `followersIndex`(shows all of the users followers)
+ `/userId/:following
  + `followingIndex`(shows all of the boards and users the user is following)
+ `/userId/:followers
  + `followingIndex`(shows all of the users followers)
