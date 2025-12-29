# Technical Documentation

This document provides a comprehensive technical overview of the Bookstore NestJS GraphQL API. It is intended for developers who want to understand the project's architecture, database schema, and API.

## 1. Project Overview

The project is a GraphQL-based API for a bookstore, built with the NestJS framework. It provides a robust and scalable backend for managing authors, books, and user authentication.

### Technology Stack

- **Framework**: NestJS
- **API**: GraphQL with Apollo Server
- **Database**: PostgreSQL
- **ORM**: TypeORM
- **Authentication**: JWT (JSON Web Tokens)
- **Containerization**: Docker

## 2. Database Schema

The database schema is designed to support the core features of a bookstore application. It consists of three main entities: `User`, `Author`, and `Book`.

### Entities

#### `User`

Represents a user of the application.

- `id`: Unique identifier (ID)
- `username`: User's unique login identifier (String)
- `email`: User's email address (String)
- `password`: Hashed password (String)
- `role`: User's role (e.g., 'user', 'admin') (String)
- `createdAt`: Timestamp of creation (DateTime)
- `updatedAt`: Timestamp of last update (DateTime)

#### `Author`

Represents an author of books.

- `id`: Unique identifier (ID)
- `name`: Author's name (String)
- `email`: Author's email (String)
- `bio`: A short biography of the author (String, optional)
- `books`: A list of books written by the author (relation to `Book`)
- `createdAt`: Timestamp of creation (DateTime)
- `updatedAt`: Timestamp of last update (DateTime)

#### `Book`

Represents a book in the bookstore.

- `id`: Unique identifier (ID)
- `title`: Title of the book (String)
- `authorId`: The ID of the author (Int)
- `author`: The author of the book (relation to `Author`)
- `publishedYear`: The year the book was published (Int)
- `description`: A short description of the book (String, optional)
- `createdAt`: Timestamp of creation (DateTime)
- `updatedAt`: Timestamp of last update (DateTime)

### Relationships

- A `Book` has one `Author` (`ManyToOne` from `Book` to `Author`).
- An `Author` can have many `Books` (`OneToMany` from `Author` to `Book`).

## 3. GraphQL API

The API is exposed through GraphQL. The following queries and mutations are available.

### Queries

- `me`: Fetches the authenticated user's profile.
  - **Returns**: `User!`
- `authors`: Retrieves a list of all authors.
  - **Returns**: `[Author!]!`
- `author(id: String!)`: Retrieves a single author by their ID.
  - **Returns**: `Author!`
- `books`: Retrieves a list of all books.
  - **Returns**: `[Book!]!`
- `book(id: String!)`: Retrieves a single book by its ID.
  - **Returns**: `Book!`

### Mutations

#### Authentication

- `signup(signupInput: SignupInput!)`: Registers a new user.
  - **Input**: `SignupInput { email, password, username }`
  - **Returns**: `AuthResponse { accessToken, user }`
- `login(loginInput: LoginInput!)`: Logs in a user.
  - **Input**: `LoginInput { email, password }`
  - **Returns**: `AuthResponse { accessToken, user }`

#### Authors

- `createAuthor(createAuthorInput: CreateAuthorInput!)`: Creates a new author.
  - **Input**: `CreateAuthorInput { name, email, bio }`
  - **Returns**: `Author!`
- `updateAuthor(id: String!, updateAuthorInput: UpdateAuthorInput!)`: Updates an existing author.
  - **Input**: `UpdateAuthorInput { name, email, bio }`
  - **Returns**: `Author!`
- `removeAuthor(id: String!)`: Deletes an author.
  - **Returns**: `Boolean!`

#### Books

- `createBook(createBookInput: CreateBookInput!)`: Creates a new book.
  - **Input**: `CreateBookInput { title, authorId, publishedYear, description }`
  - **Returns**: `Book!`
- `updateBook(id: String!, updateBookInput: UpdateBookInput!)`: Updates an existing book.
  - **Input**: `UpdateBookInput { title, authorId, publishedYear, description }`
  - **Returns**: `Book!`
- `removeBook(id: String!)`: Deletes a book.
  - **Returns**: `Boolean!`

## 4. Project Setup and Execution

Follow these steps to set up and run the project in a development environment.

### Prerequisites

- Docker and Docker Compose
- Node.js and npm

### 1. Set up the Database

The project uses a PostgreSQL database, which can be easily set up using Docker Compose.

```bash
docker-compose up -d
```

This command will start a PostgreSQL container with the required database and credentials.

### 2. Install Dependencies

Install the project dependencies using npm.

```bash
npm install
```

### 3. Run the Application

To run the application in development mode with hot-reloading:

```bash
npm run start:dev
```

The GraphQL API will be available at `http://localhost:3000/graphql`.

### 4. Run Tests

The project includes unit and end-to-end tests.

- **Run unit tests:**
  ```bash
  npm run test
  ```

- **Run end-to-end (e2e) tests:**
  ```bash
  npm run test:e2e
  ```
