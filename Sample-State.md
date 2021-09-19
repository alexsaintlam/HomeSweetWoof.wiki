```js

entities: {
    users: {
        person: {
                1:{
                    id:1
                    username: "richyrich",
                    email: "lol@gmail.com",
                    joined: "Jan 1st, 2020"
                },
                2:{
                    id: 2,
                    username: "cindyrella",
                    email: "disney@gmail.com",
                    joined: "Feb 31st, 2019"
                },
        },
        shelter: {
                1:{
                    id:1
                    username: "Dog Shelter1"
                    email: "dogshelter@gmail.com"
                    joined: "Jan 1st, 2020"
                },
                2:{
                    id:2
                    username: "Dog Shelter2"
                    email: "dogshelter@gmail.com"
                    joined: "Jan 1st, 2020"
                },

        }

    },
    dogs:{
        1:{
            id:1,
            dogname: "Rem"
            breed: "maltese"
            sex: "M"
            age: "16"
            shelter_id:2
        },
        2:{
            id:2,
            dogname: "Rem"
            breed: "maltese"
            sex: "M"
            age: "3"
            shelter_id:1
        },

    }
    
}
ui: {
    modal: true/false
},
session: {
    currentUser: 1,
},
errors: {
    login: ["Wrong Username/Password combination"],
    signup: ["Username taken, Password too short"]
}
```