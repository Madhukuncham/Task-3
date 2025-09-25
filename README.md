# Task-3
📚 Books REST API (Node.js + Express)

A simple REST API to perform CRUD operations (Create, Read, Update, Delete) on books.
Books are stored in memory (no database).

🚀 Features

GET /books → Get all books

POST /books → Add a new book

PUT /books/:id → Update a book by ID

DELETE /books/:id → Delete a book by ID

🛠 Tools Used

Node.js – JavaScript runtime

Express.js – Web framework

Postman – API testing tool

📂 Project Setup

Clone or download this project.

Install dependencies:

npm install


Start the server:

node server.js


API runs at:

http://localhost:3000

📌 Example Endpoints
1. Get All Books

GET /books
Response:

[
  { "id": 1, "title": "Atomic Habits", "author": "James Clear" },
  { "id": 2, "title": "Clean Code", "author": "Robert C. Martin" }
]

2. Add a Book

POST /books
Body (JSON):

{
  "title": "The Pragmatic Programmer",
  "author": "Andrew Hunt"
}

3. Update a Book

PUT /books/1
Body (JSON):

{
  "title": "Updated Title",
  "author": "Updated Author"
}

4. Delete a Book

DELETE /books/2

🧪 Testing

Use Postman or curl to send requests to the endpoints.

Since data is stored in memory, restarting the server resets the books list.
