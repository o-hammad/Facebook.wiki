```js
{
 entities: {
  users: {
   1: {
    id: 1,
    userName: "Omario"
    imageUrl: 
   },
   2: {
    id: 2,
    username: "Omarion"
    imageUrl:
   }
  },
  friends: {
   1: {
    id: 1
    friend1: 1
    friend2: 2
   }
  },
  posts: {
   1: {
    posterId: 1
    posteeId: 2
    body: "Welcome to Facebook!"
   }
  }
 },
 ui: {
  loading: true/false,
  modalOpen: true/false
 },
 errors: {
  userErrors: [],
  sessionErrors: [],
  postErrors: [] 
 },
 session: {
   currentUserId: 1 
 }
}
```