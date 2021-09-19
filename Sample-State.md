```js

entities: {
    users: {
        person: {
                1:{
                    id:1
                    username: "richyrich",
                    email: "lol@gmail.com",
                },
                2:{
                    id: 2,
                    username: "cindyrella",
                    email: "disney@gmail.com",
                },
        },
        shelter: {
                1:{
                    id:1
                    username: "Dog Shelter1"
                    email: "dogshelter@gmail.com"
                    location: "New York"
                },
                2:{
                    id:2
                    username: "Dog Shelter2"
                    email: "dogshelter@gmail.com"
                    location: "Texas"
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
            appointment: {}
        },
        2:{
            id:2,
            dogname: "Rem"
            breed: "maltese"
            sex: "M"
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
```