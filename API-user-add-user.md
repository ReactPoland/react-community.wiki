## Description
**Temporary solution**
While we use test database and didn't add authorization flow, we can use this api for add new user.

Example:
```
POST /api/user/addUser HTTP/1.1
{
    "firstName": "Peter",
    "lastName": "Pan"
}
```
Here is a response from the server:
```
{
    "message": {
        "id": 2,
        "firstName": "Peter",
        "lastName": "Pan",
        "pictureURL": "http://lorempixel.com/100/100/cats/7/",
        "updatedAt": "2017-04-04T07:52:41.389Z",
        "createdAt": "2017-04-04T07:52:41.389Z"
    },
    "type": "success"
}
```

## Parameters:

* `firstName` - String 
* `lastName` - String 
* `pictureURL` - String, required, default value http://lorempixel.com/100/100/cats/7/