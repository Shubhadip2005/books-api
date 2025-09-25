# Books REST API

A simple, lightweight REST API for managing a collection of books built with Node.js and Express.js. This API provides full CRUD (Create, Read, Update, Delete) operations with in-memory storage - no database required!

## 📚 Features

- **Full CRUD Operations**: Create, read, update, and delete books
- **In-Memory Storage**: No database setup required - perfect for development and testing
- **Data Validation**: Robust validation for book properties
- **Error Handling**: Comprehensive error handling with meaningful messages
- **RESTful Design**: Follows REST API conventions and best practices
- **JSON API**: Clean JSON request/response format
- **Sample Data**: Comes pre-loaded with sample books for testing

## 🚀 Quick Start

### Prerequisites
- Node.js (v12 or higher)
- npm (comes with Node.js)

### Installation

1. **Clone or create the project**
   ```bash
   mkdir books-api
   cd books-api
   ```

2. **Initialize npm and install dependencies**
   ```bash
   npm init -y
   npm install express
   ```

3. **Create the API file**
   - Save the provided code as `app.js`

4. **Start the server**
   ```bash
   node app.js
   ```

5. **Verify it's running**
   ```
   Books API server is running on http://localhost:3000
   ```

## 📖 API Documentation

### Base URL
```
http://localhost:3000
```

### Book Schema
```json
{
  "id": "number (auto-generated)",
  "title": "string (required)",
  "author": "string (required)",
  "year": "number (optional)",
  "genre": "string (optional)"
}
```

### Endpoints

#### 1. Get All Books
```http
GET /books
```

**Response:**
```json
{
  "success": true,
  "count": 3,
  "data": [
    {
      "id": 1,
      "title": "To Kill a Mockingbird",
      "author": "Harper Lee",
      "year": 1960,
      "genre": "Fiction"
    }
  ]
}
```

#### 2. Get Book by ID
```http
GET /books/:id
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "To Kill a Mockingbird",
    "author": "Harper Lee",
    "year": 1960,
    "genre": "Fiction"
  }
}
```

#### 3. Create New Book
```http
POST /books
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "year": 1925,
  "genre": "Classic Literature"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Book created successfully",
  "data": {
    "id": 4,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "year": 1925,
    "genre": "Classic Literature"
  }
}
```

#### 4. Update Book Completely
```http
PUT /books/:id
Content-Type: application/json
```

**Request Body:** (All fields required)
```json
{
  "title": "Updated Title",
  "author": "Updated Author",
  "year": 2023,
  "genre": "Updated Genre"
}
```

#### 5. Update Book Partially
```http
PATCH /books/:id
Content-Type: application/json
```

**Request Body:** (Only fields to update)
```json
{
  "genre": "Science Fiction"
}
```

#### 6. Delete Book
```http
DELETE /books/:id
```

**Response:**
```json
{
  "success": true,
  "message": "Book deleted successfully",
  "data": {
    "id": 1,
    "title": "To Kill a Mockingbird",
    "author": "Harper Lee",
    "year": 1960,
    "genre": "Fiction"
  }
}
```

## 🧪 Testing the API

### Using cURL

1. **Get all books:**
   ```bash
   curl http://localhost:3000/books
   ```

2. **Get a specific book:**
   ```bash
   curl http://localhost:3000/books/1
   ```

3. **Create a new book:**
   ```bash
   curl -X POST http://localhost:3000/books \
     -H "Content-Type: application/json" \
     -d '{
       "title": "The Catcher in the Rye",
       "author": "J.D. Salinger",
       "year": 1951,
       "genre": "Fiction"
     }'
   ```

4. **Update a book partially:**
   ```bash
   curl -X PATCH http://localhost:3000/books/1 \
     -H "Content-Type: application/json" \
     -d '{"genre": "Classic Fiction"}'
   ```

5. **Delete a book:**
   ```bash
   curl -X DELETE http://localhost:3000/books/1
   ```

### Using Postman or Thunder Client

1. Import the following endpoints:
   - GET `http://localhost:3000/books`
   - GET `http://localhost:3000/books/1`
   - POST `http://localhost:3000/books`
   - PUT `http://localhost:3000/books/1`
   - PATCH `http://localhost:3000/books/1`
   - DELETE `http://localhost:3000/books/1`

2. Set `Content-Type: application/json` for POST, PUT, and PATCH requests

## ⚠️ Error Handling

The API provides comprehensive error handling:

### Validation Errors (400 Bad Request)
```json
{
  "success": false,
  "message": "Validation errors",
  "errors": [
    "Title is required and must be a non-empty string",
    "Author is required and must be a non-empty string"
  ]
}
```

### Not Found (404)
```json
{
  "success": false,
  "message": "Book not found"
}
```

### Server Error (500)
```json
{
  "success": false,
  "message": "Something went wrong!"
}
```

## 🏗️ Project Structure

```
books-api/
├── app.js              # Main application file
├── package.json        # Project dependencies
├── package-lock.json   # Dependency lock file
└── README.md          # This file
```

## 🔧 Configuration

The API runs on port 3000 by default. You can change this by modifying the `PORT` constant in `app.js`:

```javascript
const PORT = process.env.PORT || 3000;
```

## 📝 Data Validation Rules

- **Title**: Required, must be a non-empty string
- **Author**: Required, must be a non-empty string
- **Year**: Optional, must be a valid integer between 0 and current year
- **Genre**: Optional, string

## 🚧 Limitations

- **In-Memory Storage**: Data is lost when the server restarts
- **No Authentication**: No user authentication or authorization
- **No Pagination**: All books are returned in a single request
- **No Search**: No filtering or search capabilities
- **Single Instance**: Not designed for multiple server instances

## 🔮 Future Enhancements

- [ ] Add database integration (MongoDB, PostgreSQL, etc.)
- [ ] Implement authentication and authorization
- [ ] Add pagination and filtering
- [ ] Include search functionality
- [ ] Add data persistence
- [ ] Implement rate limiting
- [ ] Add API documentation with Swagger
- [ ] Include unit and integration tests
- [ ] Add logging middleware
- [ ] Implement CORS support

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🆘 Troubleshooting

### Common Issues

1. **Port already in use**
   ```bash
   Error: listen EADDRINUSE: address already in use :::3000
   ```
   - Solution: Change the PORT in app.js or kill the process using port 3000

2. **Module not found**
   ```bash
   Error: Cannot find module 'express'
   ```
   - Solution: Run `npm install express`

3. **JSON parsing error**
   ```bash
   SyntaxError: Unexpected token in JSON
   ```
   - Solution: Ensure you're sending valid JSON and setting `Content-Type: application/json`

## 📞 Support

If you have any questions or need help, please:

1. Check the troubleshooting section above
2. Review the API documentation
3. Create an issue in the project repository

---

**Happy coding!** 🎉