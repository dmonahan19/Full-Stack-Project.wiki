```js
{
  entities: {
    items: {
      1: {
        id: 1,
        title: “love this outfit”,
        description: "this is a perfect outfit for winter",
        pin_url: "winter.jpg"
        website_url: "www.myfavoritecloset.com",
        boardIds: [1, 2],
        userIds: [11,25],
      },
      2: {
        id: 2,
        title: “pasta recipe”,
        description: "easy and quick recipe for those who love cooking ",
        pin_url: "pasta.jpg"
        website_url: "www.yummyfood.com",
        boardIds: [3],
        usersIds: [25],
      },
      3: {
        id: 3,
        title: “best eyeshadow”,
        description: "i love smokey eyes",
        pin_url: "eyeshadow.jpg"
        website_url: "www.makeuplover.com"
        boardIds: [1,3],
        usersIds: [11,25],
      }, 
    boards: {
      1: {
        id: 1,
        title: “Fashion”,
        description: "fashion trends of 2019",
        pinIds: [1, 3],
        user_id: [11],
        followers: [11],
        following: [],
      },
      2: {
        id: 2,
        title: “Food”,
        description: "all my favorite recipies",
        pinIds: [2],
        user_id: [11], 
        followers: [11],
        following: [],      
      },
      3: {
        id: 3,
        title: “best eyeshadow”,
        description: "i love smokey eyes",
        boardIds: [1,3],
        user_id: [25],
        followers: [11],
        following: [],
      },    
   users: {
      11: {
        id: 11,
        username: "fashion_chic",
        createdBoardsids: [1,2],
        followers: [25],
        following: [],
        profile_pic_url: summer.jpg

      },
      25: {
        id: 25,
        username: "food_lover",
        createdBoardsids: [2],
        followers: [11],
        following: [],
        profile_pic_url: vaction.jpg      
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    PinForm: ["your must upload a photo"],
  },
  session: { currentUserId: 25 }
}
```