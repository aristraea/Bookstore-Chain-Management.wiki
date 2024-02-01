### Adding a new employee
Add a new employee to the database by creating a POST request to the `/bookstore/{bookstoreId}/employee` endpoint. The request should contain the following information:
  - First Name
  - Last Name
  - Email
  - Phone Number
  - Job Title

Upon successful creation, the server will return the new employee's ID and information.

### Updating an employee
Update an employee's information by creating a PUT request to the `/bookstore/{bookstoreId}/employee/{employeeId}` endpoint with the updated information.

Upon successful update, the server will return the employee's ID and information.

### Deleting an employee
Delete an employee from the database by creating a DELETE request to the `/bookstore/{bookstoreId}/employee/{employeeId}` endpoint.

Upon successful deletion, the server will return a success message.

### Retrieving an employee by ID
Retrieve an employee's information by creating a GET request to the `/bookstore/{bookstoreId}/employee/{employeeId}` endpoint.

Upon successful retrieval, the server will return the employee's information.

### Retrieving all employees by a bookstore ID
Retrieve all employees in the database by creating a GET request to the `/bookstore/{bookstoreId}/employee` endpoint.

### Example Employee JSON
Below is an example JSON snippet. More examples can be found in the `JSON Examples` directory.

    {
        "employeeFirstName": "Ari",
        "employeeLastName": "S",
        "employeePhone": "555-555-1234",
        "employeeEmail": "ari_s@bookstore.net",
        "employeeJobTitle": "Manager"
    }  