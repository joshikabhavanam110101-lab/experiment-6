# Experiment 6 - Online Library System

A Spring Boot REST API for an online library system with various endpoints to explore books, view details, and submit feedback.

## Endpoints

- `GET /welcome` - Returns welcome message
- `GET /count` - Returns total books count
- `GET /price` - Returns sample book price
- `GET /books` - Returns list of book titles
- `GET /books/{id}` - Returns book details by ID
- `GET /search?title=<title>` - Search books by title
- `GET /author/{name}` - Get books by author name
- `POST /addbook` - Add a new book (JSON body)
- `GET /viewbooks` - View all added books

## Running the Application

```bash
mvn spring-boot:run
```

The application runs on `http://localhost:8080`

## Example POST Request

```json
{
  "id": 1,
  "title": "Spring Boot Guide",
  "author": "John Doe",
  "price": 49.99
}
```
