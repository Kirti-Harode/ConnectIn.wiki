```js

{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: 'Dolly,
                lastName: 'Singh',
                work: 'Working at Google'
            },
            2: {
                id: 2,
                firstName: 'Suuny',
                lastName: 'Park',
                work: 'Founder of ConnectIn'
            }
           
         }
         posts: {
             1: {
                 id: 1,
                 body: 'Started working at XYZ company',
                 authorId: 1,
                 likeCount: 10
                },
              2: {
                id: 2,
                body: 'I love to code',
                authorId: 2,
                likeCount: 12
                },
              3: {
                 id: 3,
                 body: '10 Tips to crack tech interviews.',
                 authorId: 3,
                 likeCount: 50
                 }
             },
        comments: {
               1: {
                  id: 1,
                  body: "So excited to work together!!",
                  authorId: 12,
                  postId: 12,
                  likeCount: 12
                },
              2: {
                  id: 2,
                  body: 'What\'s your favorite game?!',
                  authorId: 10,
                  postId: 20,
                  likeCount: 2
                 },
              3: {
                  id: 3,
                  body: 'Congratulations!!',
                  authorId: 13,
                  postId: 3,
                  likeCount: 3
                  },
              },
         likes: {
               1: {
                   id: 1,
                   likerId: 1,
                   postId: 1,
                   type: "post"
                   },
                2: {
                   id: 2,
                   likerId: 1,
                   postId: 2,
                   type: "post"
                   },
                3: {
                   id: 3,
                   likerId: 1,
                   postId: 2,
                   type: "comment"
                    },
                 4: {
                   id: 4,
                   likerId: 1,
                   postId: 3,
                   type: "comment"
                  },
              },
          education: {
                   2: {
               id: 2,
               userId: 1,
               school: "School of Excellence", 
               degree: "Bachelors of Engineering", 
               field: "EE", 
               startYear: "2010", 
               endYear: "2012", 
               gpa: 3.5,
               activities: null,
               description: null
              }
        },
        experience : {              
              23: {
                  userId: 4,
                  title: "Software Engineer", 
                  company: "Google",                   
                  startDate: "August 2017", 
                  endDate: "June 2020",
                  description: null
                },   
             }
        connections: {
               1: {
                  id: 1,
                  connectorId: 1,
                  connecteeId: 2,
                  accepted: false
                },
             2: {
                  id: 2,
                  connectorId: 1,
                  connecteeId: 26,
                  accepted: true
                },
             3: {
                 id: 3,
                 connectorId: 1,
                 connecteeId: 6,
                 accepted: true
                }
              }
         },
    session: {
      currentUser: 1
    }, 
    ui: {
      modal: "createPost"
    },
    errors: {
      login: ["Couldn't find a ConnectIn account associated with this email. Please try again."],
      posts: ["Please enter some content."]
    }
}
```