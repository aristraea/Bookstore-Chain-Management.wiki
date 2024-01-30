Welcome to the Bookstore Chain Management wiki!


The Bookstore API is a RESTful API that allows users to manage bookstores, employees, customers, and orders. 
The API is built using Java and Spring Boot and uses a MySQL database to store data.

You can find the project's Javadoc [here](https://doc.aridstraea.dev/BookstoreChainManagement).

This project was created as part of the Back End boot camp at Promineo Tech. The requirements for the project are as follows:
- A REST Web API server that uses JPA and Spring Boot.
- A database design with at least 3 entities and 3 tables.
- Contains all CRUD operations.
  - Each entity must have at least one.
  - At least one entity must have all four.
- Contains at least one one-to-many relationship.
- Contains at least one many-to-many relationship.

***

Below is the Entity Relationship Diagram for this project. However, in short, this project utilizes the following tables:
- `bookstore`
- `employee`
- `customer`
- `orderb`
- `book`
- `bookstore_customer`
- `bookstore_book`

This project has the following entities:
- `Bookstore`
- `Book`
- `Employee`
- `Customer`
- `Order`

There is a one-to-many relationship between `Order` and `Book`, and `Employee` and `Bookstore`.

There is a many-to-many relationship between `Book` and `Bookstore`, and `Customer` and `Bookstore`.

***

The following CRUD operations are possible in this project:
- CREATE
  - Bookstore
  - Book
  - Employee
  - Customer
  - Order
- READ
  - Bookstore
  - Book
  - Employee
  - Customer
  - Order
- UPDATE
  - Bookstore
  - Book
  - Employee
  - Customer
  - Order
- DELETE
  - Bookstore
  - Book
  - Employee