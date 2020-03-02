```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "Banana Parfait"
        description: "Did a quick sketch of the Banana Parfait from Amausaan",
        authorId: 2,
        num_views: 231,
        equipment_or_material: "digital",
        editor's_choice: "false",
      },
      2: {
        id: 2,
        title: "Winter Morning"
        description: "Beautiful winter morning @halfmoon bay",
        authorId: 4,
        num_views: 16872,
        equipment_or_material: "oil",
        editor's_choice: "true",
      },
    users: {
      2: {
        id: 2,
        username: "sweet_tooth",
        email:"st31@gmail.com",
        authoredPostIds:[1],       
      },
      4: {
        id: 4,
        username: "Marie_P",
        email:"mariep10@gmail.com",
        authoredPostIds:[2],       
      },
      
    },
    Likes: {
      10: {
        likerId: 4,
        postId: 1,
      },
      11: {
        likerId: 2,
        chirpId: 2,
      },
   },
    Follow:{
      1: {
        id: 1,
        followerId: 4,
        followedUserId:2,
     },
   },
    Comments:{
      20: { 
        id: 20,
        body: "Sooo pretty! Love your paintings!",
        authorId: 4,
        PostId: 2,
      },
    },
    Tags:{
      20: { 
        id: 20,
        body:"oil",
      },
     },
    Taggings:{
      30: { 
        id: 30,
        postId: 2,
        tagId: 20,
      },
     },   
  },
  errors: {
    login: ["Incorrect username/password combination"],
    PostForm: ["Post body cannot be blank"],
  },
  session: { currentUserId: 2 }
}