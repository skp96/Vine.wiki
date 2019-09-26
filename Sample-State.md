```js

{
    entities: {
        users: {
            1: {
                id: 1,
                email: "john_doe@gmail.com",
                first_name: "John",
                last_name: "Doe",
                review_ids: [1,4],
                wish_list_ids: [10,43,2]
            }
        },
        bottles: {
           3: {
               id: 3,
               name: "Maze Cabernet Sauvignon 2014"
               price: 49.99,
               quantity: 120,
               alchohol: 15.7,
               type_wine: "Red",
               pairing: "Beef",
               grape: "Malbec",
               region: "California",
               regional_style: "Californian Red Blend",
               country: "United States",
               review_ids: [4,8,2],
               comment_ids: [1,6,8],
               like_ids: [1,6,9],
               photoURL: "sample.aws.s3"
           },
           // more wine bottles
        },
        reviews: {
            5: {
                id: 5,
                user_id: 1,
                wine_id: 3,
                body: "One of the best Cabernets I ever had...",
                rating: 5,
            },
            // more reviews
        },
        comments: {
            1: {
                id: 1,
                user_id: 1,
                review_id: 5,
                body: "I completely agree...",
            },
            // more comments
        },
        likes: {
            6: {
                id: 6,
                user_id: 1,
                review_id: 5,
            },
            // more likes
        },
        shopping_chart_items: {
            1: {
                id: 1,
                user_id: 1,
                wine_id: 2,
                quantity: 5
            },
            // more shopping chart items
        }
    },
    ui: {
        sessionModel: true/false,
        search: {
            1: {id: 3, name: "Maze Cabernet Sauvignon 2014"}
            // more searched items
        },
        searched_bottle_ids: [1, 4, 7]
    },
    errors: {
        session: ["Invalid username or password"],
        reviews: ["Please fill out all required fields"],
        search: ["Sorry, we do not hold this item. Please search again"],
        purchase: ["Sorry, we do not have that many wine bottles on hand"]
    },
    session: {current_user_id: 1}
}
```