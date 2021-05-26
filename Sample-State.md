
```javascript
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "Batman Begins",
        description: The origins of an orphaned boy that makes a vow to his deceased parents,
        duration: 140 min,
        year: 2005
      },
      2: {
        id: 2,
        title: "The Dark Knight",
        description: Batman faces off against the polar opposite of all he stands for,
        duration: 152 min,
        year: 2008
      },
      3: {
        id: 3,
        title: "The Dark Knight Rises",
        description: A weathered Batman is pushed to the brink in attempts to save his city,
        duration: 165 minutes,
        year: 2012
      }
    },
    users: {
      1: {
        id: 1,
        username: "Peter_Porker",
        email: "Spider_Ham@bestavenger.com       
      },
      5: {
        id: 5,
        username: "Not_sharing_my_password",
        email: "Get_your_own_account@notsharing.com
      }
    },
  },
    genre: {
      1: {
        id: 1,
        name: Superheroes
      },
      2: {
        id: 2,
        name: Animation
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    videos: ["Movie/show does not exist"],
  },
  session: { currentUserId: 1 }
}