## Managing books
### Adding a new book
Add a new book to the database by creating a POST request to the `/{bookstoreId}/customer` endpoint. The request should contain the following information:
- First Name
- Last Name
- Phone Number
- Email

Upon successful creation, the server will return the new customer's ID and information.
***
### Updating a customer
Update a customer's information by creating a PUT request to the `/{bookstoreId}/customer/{customerId}` endpoint with the updated information.

Upon successful update, the server will return the customer's ID and information.
***
### Retrieving a customer by ID
Retrieve a customer's information by creating a GET request to the `/{bookstoreId}/customer/{customerId}` endpoint.

Upon successful retrieval, the server will return the customer's information.
***
### Retrieving all customers by a bookstore ID
Retrieve all customers in the database by creating a GET request to the `/{bookstoreId}/customer` endpoint.
***
### Example Customer JSON
Below is an example JSON snippet. More examples can be found in the `JSON Examples` directory.

    {
        "customerFirstName": "Ari",
        "customerLastName": "S",
        "customerPhone": "555-555-1234",
        "customerEmail": "ari_s@fakeemail.net"
    } 