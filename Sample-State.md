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
                id:1
                username: "Dog Shelter1"
                email: "dogshelter@gmail.com"
                location: "New York"
                type: "shelter"
            },
            4:{
                id:2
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
            shelter_id:2
            appointment: {}
        },
        2:{
            id:2,
            name: "Rem"
            breed: "maltese"
            gender: "M"
            age: "3"
            shelter_id:1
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