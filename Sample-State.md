```js
entities: {
    users: {
            1:{
                id:1
                username: "richyrich",
                email: "lol@gmail.com",
                location: "New York"
                type: "adopter"
            },
            2:{
                id: 2,
                username: "cindyrella",
                email: "disney@gmail.com",
                location: "New York"
                type: "adopter"
            },

            3:{
                id:3
                username: "Dog Shelter1"
                email: "dogshelter@gmail.com"
                location: "New York"
                type: "shelter"
            },
            4:{
                id:4
                username: "Dog Shelter2"
                email: "dogshelter@gmail.com"
                location: "Texas"
                type: "shelter"
            },
    },
    dogs:{
        1:{
            id:1,
            name: "Rem"
            breed: "maltese"
            gender: "M"
            age: "16"
            user_id:3
            appointment: {}
        },
        2:{
            id:2,
            name: "Rem"
            breed: "maltese"
            gender: "M"
            age: "3"
            user_id:4
            appointment: {}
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