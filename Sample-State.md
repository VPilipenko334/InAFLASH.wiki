```js
{
 entities: {

        users:{

              1: {
                 id: 1,
                 email: "veronikapilipenko@goh20nyc.com",
                 username: "goh20swimming",
                 profilepic: "goswimming.png",
                 },
              3: {
                 id: 3,
                 email: "elonmusk@gmail.com",
                 username: "elonmuskluvstesla",
                 profilepic: "elongoestospace.png",
                 },
             },

    pictures:{

               1:{
                 id: 1,
                 title: "Swimming Pool",
                 description: "Picture of a Swimming Pool that I took",
                 userId: 3,
                 pictureUrl: "galleries/photos/swimming_pool.png",
                 likes: 13, 
                 public: true, 
                 galleryId: 1,
                 },  
               2:{
                 id: 2,
                 title: "Spaceship",
                 description: "A photo of a spaceship",
                 userId: 1,
                 pictureUrl: "galleries/photos/spaceship.png",
                 likes: 20,
                 public: false, 
                 },  
              },

     follows:{

              1:{
                 id: 3,
                 followerId: 13,
                 followeeId: 3,
                },
              2:{
                 id: 4,
                 followerId: 0,
                 followeeId: 10,
                },

   galleries:{

              1:{
                id: 1,
                title: "Veronika's Swimming Pool Archive",
                description: "I've been keeping track of all the pools I've been dying to swim in, here they are!",
                public: true,
                owerId: 3,
                },  
              2:{
                id: 3,
                title: "Elon's Tesla Models",
                description: "Top secret gallery of all the tesla models that haven't been released, shhh!",
                private: true,
                owerId: 1,
                },  
             },
          },

  session:{
           currentUserId: 1
          },

   errors:{
           login: ["Something went wrong!"],
           upload: ["Your upload failed! Please try uploading again."]
          }
}

```