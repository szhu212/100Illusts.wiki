```javascript
{
  entities: {
    pictures: {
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
      },
      4: {  
        id: 4,
        username: "Marie_P",
        email:"mariep10@gmail.com",    
      },
      
    },
    likes: {
      10: {
        likerId: 4,
        pictureId: 1,
      },
      11: {
        likerId: 2,
        pictureId: 2,
      },
   },
    tags:{
      20: { 
        id: 20,
        body:"oil",
      },
     },
    taggings:{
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
  ui: {
    loading: true/false
  },
  session: { currentUserId: 2 },
}