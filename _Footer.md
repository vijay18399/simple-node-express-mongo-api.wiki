Technology stack Used: 
Node.js (Express), MongoDB with Mongoose

Description:
 a simple REST API to deal with User Data

Endpoints:
GET /users
GET /users/{id}
POST /users
PUT /users/{id}
DELETE /users/{id}

User Data Structure:
{
    name: “”,
    age: 0,
    contact: {
        mobile: “”,
        email: “”
    },
    address: {
        street: “”,
        city: “”,
        state: “”,
        pincode: “”
    }
}
