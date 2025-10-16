# Library Catalog RESTful API Design

## 1. Functional and Non-functional Requirements

### Functional Requirements
- The API should allow users to perform CRUD operations (Create, Read, Update, Delete) on Books, Authors, and Categories.
- Support filtering books by author, category, and publication date.
- Support pagination for all list endpoints to handle large data sets.
- Implement authentication and authorization using JWT for modifying operations.
- Provide meaningful error messages and proper HTTP status codes.

### Non-functional Requirements
- The API should respond within 500ms under normal load.
- Use caching for GET requests to improve performance.
- The system must be secure, preventing unauthorized data changes.
- The API should be scalable to handle future growth in data and users.

---

## 2. Entity Descriptions

### Book
- **id**: `UUID` (unique identifier)
- **title**: `string`
- **authorId**: `UUID` (reference to an Author)
- **categoryId**: `UUID` (reference to a Category)
- **publishedDate**: `string` (ISO 8601 format)
- **isbn**: `string` (unique book identifier)
- **summary**: `string` (brief description)

### Author
- **id**: `UUID`
- **firstName**: `string`
- **lastName**: `string`
- **birthDate**: `string` (ISO 8601 format)
- **biography**: `string`

### Category
- **id**: `UUID`
- **name**: `string`
- **description**: `string`

---

## 3. API Endpoints and Operations

### Books

| Operation           | HTTP Method | URL           | Description                         | Status Codes                         |
|---------------------|-------------|---------------|-----------------------------------|------------------------------------|
| List Books          | GET         | `/books`      | Retrieve a list of books           | 200 OK, 400 Bad Request             |
| Get Book by ID      | GET         | `/books/{id}` | Retrieve a book by its ID          | 200 OK, 404 Not Found               |
| Create Book         | POST        | `/books`      | Add a new book (auth required)    | 201 Created, 400 Bad Request, 401 Unauthorized |
| Update Book         | PUT         | `/books/{id}` | Update an existing book (auth)    | 200 OK, 400 Bad Request, 401 Unauthorized, 404 Not Found |
| Delete Book         | DELETE      | `/books/{id}` | Delete a book (auth required)     | 204 No Content, 401 Unauthorized, 404 Not Found |

### Authors

| Operation           | HTTP Method | URL            | Description                         | Status Codes                         |
|---------------------|-------------|----------------|-----------------------------------|------------------------------------|
| List Authors        | GET         | `/authors`     | Retrieve a list of authors          | 200 OK, 400 Bad Request             |
| Get Author by ID    | GET         | `/authors/{id}`| Retrieve an author by ID            | 200 OK, 404 Not Found               |
| Create Author       | POST        | `/authors`     | Add a new author (auth required)   | 201 Created, 400 Bad Request, 401 Unauthorized |
| Update Author       | PUT         | `/authors/{id}`| Update an existing author (auth)   | 200 OK, 400 Bad Request, 401 Unauthorized, 404 Not Found |
| Delete Author       | DELETE      | `/authors/{id}`| Delete an author (auth required)   | 204 No Content, 401 Unauthorized, 404 Not Found |

### Categories

| Operation           | HTTP Method | URL              | Description                         | Status Codes                         |
|---------------------|-------------|------------------|-----------------------------------|------------------------------------|
| List Categories     | GET         | `/categories`    | Retrieve a list of categories       | 200 OK, 400 Bad Request             |
| Get Category by ID  | GET         | `/categories/{id}`| Retrieve a category by ID           | 200 OK, 404 Not Found               |
| Create Category     | POST        | `/categories`    | Add a new category (auth required) | 201 Created, 400 Bad Request, 401 Unauthorized |
| Update Category     | PUT         | `/categories/{id}`| Update an existing category (auth) | 200 OK, 400 Bad Request, 401 Unauthorized, 404 Not Found |
| Delete Category     | DELETE      | `/categories/{id}`| Delete a category (auth required)  | 204 No Content, 401 Unauthorized, 404 Not Found |

---

## 4. Filtering and Pagination

### Filters for `GET /books`:
- `?authorId={authorId}` — filter books by author.
- `?categoryId={categoryId}` — filter books by category.
- `?publishedAfter={date}` — filter books published after a given date.
- `?publishedBefore={date}` — filter books published before a given date.

### Pagination Parameters:
- `?page={pageNumber}` — page number, default is 1.
- `?limit={pageSize}` — number of items per page, default is 10.

## 5. Caching

### Purpose

Caching is used to improve API performance and reduce server load by temporarily storing responses of frequently requested resources. This allows repeated requests to be served faster without recomputing the data.

### Endpoints to Cache

- **GET /books**
- **GET /books/{id}**
- **GET /authors**
- **GET /authors/{id}**
- **GET /categories**
- **GET /categories/{id}**

These endpoints are read-only and suitable for caching.

### Caching Strategy

- Use HTTP headers such as:
  - `ETag`: A unique identifier for the resource version to detect changes.
  - `Last-Modified`: Timestamp of the last update.
  - `Cache-Control`: Specifies cache duration, e.g., `max-age=3600` (1 hour).

- Clients should use these headers to validate cached data before requesting full content again.

- Servers can use in-memory caching or external caches like Redis for faster response delivery.

### When Not to Cache

- POST, PUT, DELETE operations (data modification) should never be cached.
- Responses with authentication-sensitive data unless caching is scoped per user/token.
- Error responses (4xx and 5xx) are generally not cached.



