### Adding a new bookstore
Add a new bookstore to the database by creating a POST request to the `/bookstore` endpoint. The request should contain the following information:
  - Name
  - Address
  - City
  - State
  - Zip Code
  - Phone Number
  - Website

Upon successful creation, the server will return the new bookstore's ID and information.

***

### Updating a bookstore
Update a bookstore's information by creating a PUT request to the `/bookstore/{bookstoreId}` endpoint with the updated information.

Upon successful update, the server will return the bookstore's ID and information.

***

### Deleting a bookstore
Delete a bookstore from the database by creating a DELETE request to the `/bookstore/{bookstoreId}` endpoint.

Upon successful deletion, the server will return a success message.

***

### Retrieving a bookstore by ID
Retrieve a bookstore's information by creating a GET request to the `/bookstore/{bookstoreId}` endpoint.

Upon successful retrieval, the server will return the bookstore's information.

***

### Retrieving all bookstores
Retrieve all bookstores in the database by creating a GET request to the `/bookstore` endpoint.

Upon successful retrieval, the server will return a list of all bookstores and their information. 
For clarity, the server will not return the list of employees, orders, or customers associated
with each bookstore.

***

### Example Bookstore JSON
Below is an example JSON snippet. More examples can be found in the `JSON Examples` directory.

    {
        "bookstoreName": "Bookaria Fort Myers",
        "bookstoreAddress": "1234 Main St",
        "bookstoreCity": "Fort Myers",
        "bookstoreState": "Florida",
        "bookstoreZip" : "33913",
        "bookstorePhone": "239-555-1234",
        "bookstoreWebsite": "www.bookaria.com/locations/ftmyers"
    }  