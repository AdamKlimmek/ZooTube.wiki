```javascript
{
    entities: {
        users: {
            1: { 
                id: 1, 
                username: 'adamk', 
                email: 'aklimmek@mac.com', 
            },
            2: { 
                id: 2, 
                username: 'user2', 
                email: 'adam.d.klimmek@gmail.com', 
            },
            3: { id: 3, 
                username: 'techgeek12', 
                email: 'dontsellmy@info.com', 
            }
        },

        videos: {
            1: { 
                id: 1, 
                title: 'Are People Who Wear Glasses More Attractive?', 
                uploaderId: 1, 
            },
            2: { 
                id: 2, 
                title: 'Are You Stuck Trying To Build Your Own Website?', 
                uploaderId: 3, 
            }
        },

        likes: {
            1: { 
                id: 1, 
                userId: 3, 
                videoId: 1,
                liked: true, 
            }
        },

        comments: {
            1: { 
                id: 1, 
                body: "Who's watching in 2020?", 
                userId: 2,  
                videoId: 1, 
            },
            2: { 
                id: 2, 
                body: "Why is this in my recommended?", 
                userId: 1,  
                videoId: 2, 
            }
        },
    },

    session: {
        currentUser: 1
    },

    ui: {
        onShowPage: false,
        sideMenuSmall: true,
    },

    errors: {
        sessionErrors: ['Invalid credentials']
    }
}
```