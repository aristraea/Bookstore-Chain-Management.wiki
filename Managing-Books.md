## Managing books
### Adding a new book
Add a new book to the database by creating a POST request to the `/{bookstoreId}/book` endpoint. The request should contain the following information:
- Title
- Author
- Publisher
- Genre

Upon successful creation, the server will return the new book's ID and information.
***
### Updating a book
Update a book's information by creating a PUT request to the `/{bookstoreId}/book/{bookId}` endpoint with the updated information.

Upon successful update, the server will return the book's ID and information.
***
### Deleting a book
Delete a book from the database by creating a DELETE request to the `/{bookstoreId}/book/{bookId}` endpoint.

Upon successful deletion, the server will return a success message.
***
### Retrieving a book by ID
Retrieve a book's information by creating a GET request to the `/{bookstoreId}/book/{bookId}` endpoint.

Upon successful retrieval, the server will return the book's information.
***
### Retrieving all books by a genre
Retrieve all books by genre in the database by creating a GET request to the /{bookstoreId}/book/genre/{genre} endpoint.

Upon successful retrieval, the server will return the list of books.
***
### Retrieving all books by a bookstore ID
Retrieve all books in the database by creating a GET request to the `/{bookstoreId}/book` endpoint.
***
### Example Book JSON
Below is an example JSON snippet. More examples can be found in the `JSON Examples` directory.

    {
        "bookTitle": "A Court of Thorns and Roses",
        "bookAuthor": "Sarah J. Maas",
        "bookPublisher": "Bloomsbury Publishing",
        "bookGenre": "Fantasy Romance"
    } 