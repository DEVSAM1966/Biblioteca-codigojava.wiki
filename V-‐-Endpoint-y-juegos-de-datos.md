# Detail of Roles by Endpoint and Data Sets

## Books Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint                     | USER | SUPPORT | ADMIN | Applied Validations                                   |
|------------------------------|------|---------|-------|-------------------------------------------------------|
| GET /books/public            | ✔️   | ✔️      | ✔️    | —                                                     |
| GET /books/public/isbn/:isbn | ✔️   | ✔️      | ✔️    | BookIsbnParamDto (params)                             |
| GET /books/private           | ✔️   | ✔️      | ✔️    | —                                                     |
| GET /books/private/isbn/:isbn| ✔️   | ✔️      | ✔️    | BookIsbnParamDto (params)                             |
| GET /books/private/file/:isbn| ✔️   | ✔️      | ✔️    | BookIsbnParamDto (params)                             |
| GET /books/isbn/:isbn        | ✔️   | ✔️      | ✔️    | BookIsbnParamDto (params)                             |
| GET /books/title/:name       | ✔️   | ✔️      | ✔️    | BookTitleParamDto (params)                            |
| GET /books/                  | ✔️   | ✔️      | ✔️    | —                                                     |
| POST /books/                 | ✖️   | ✔️      | ✔️    | CreateBookDto (body)                                  |
| PUT /books/isbn/:isbn        | ✖️   | ✔️      | ✔️    | BookIsbnParamDto (params), UpdateBookDto (body)       |
| PUT /books/:isbn/files       | ✖️   | ✔️      | ✔️    | BookIsbnParamDto (params), file upload middleware     |
| DELETE /books/isbn/:isbn     | ✖️   | ✖️      | ✔️    | BookIsbnParamDto                                      |

### Public Routes Free of Authentication (access without authorization or roles)

- **GET** `http://localhost:9800/books/public`  
  Returns a list of all books, showing ISBN, title, author, and cover.  
  Pagination support was added (page, limit) along with optional filters (authorId, categoryId).

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (BookPublicDto[]):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **GET** `http://localhost:9800/books/public/isbn/:isbn`  
  Retrieves a specific book by its ISBN, showing all book details including the cover.  
  Does not return the file containing the book content.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ isbn: string }`  
  - **Output (BookPublicIsbnDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      authors?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```
### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/books/private`  
  **Roles:** ADMIN, SUPPORT, USER  
  Returns a list of all books, showing ISBN, title, author, and cover.  
  Pagination support was added (page, limit) along with optional filters (authorId, categoryId).

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (BookPublicDto[]):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **GET** `http://localhost:9800/books/private/isbn/:isbn`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieves a specific book by its ISBN, showing all book details including the cover.  
  Does not return the file containing the book content.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ isbn: string }`  
  - **Output (BookPublicIsbnDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      authors?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **GET** `http://localhost:9800/books/private/file/:isbn`  
  **Roles:** ADMIN, SUPPORT, USER  
  Access to the private file associated with the book content.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ isbn: string }`  
  - **Output:** Book file (`bookFile`) associated with the requested ISBN.

---

## Private Administrative Routes (CRUD, JWT token required)

- **GET** `http://localhost:9800/books`  
  **Roles:** ADMIN, SUPPORT  
  Returns a list of all books, showing all data including cover and book file paths (but not the content).

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (BookPublicDto[]):**
    ```typescript
    [{
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }]
    ```

- **GET** `http://localhost:9800/books/isbn/:isbn`  
  **Roles:** ADMIN, SUPPORT  
  Retrieves a book by its ISBN, showing all data including cover and book file paths (but not the content).

  **Dataset (successful case):**  
  - **Input:** Params `{ isbn: string }`  
  - **Output (BookPublicIsbnDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      authors?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **GET** `http://localhost:9800/books/title/:name`  
  **Roles:** ADMIN, SUPPORT  
  Retrieves books by title, showing all data including cover and book file paths (but not the content).

  **Dataset (successful case):**  
  - **Input:** Parameter `{ name: string }`  
  - **Output (BookPublicDto[]):**
    ```typescript
    [{
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }]
    ```

### Administrative Routes (CRUD, JWT token required)

- **POST** `http://localhost:9800/books`  
  **Roles:** ADMIN, SUPPORT  
  Creation of a new book.

  **Dataset (successful case):**  
  - **Input (CreateBookDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number
      summary?: string
      editionDate?: string
      bookCover?: string
      language?: string
      authorId: number
      categoryId: number
      publisherId: number
    }
    ```
  - **Output (BookPublicDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **PUT** `http://localhost:9800/books/isbn/:isbn`  
  **Roles:** ADMIN, SUPPORT  
  Update book data.

  **Dataset (successful case):**  
  - **Input:** Params `{ isbn: string }` + Body:
    ```typescript
    {
      isbn?: string
      title?: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      authorId?: number | null
      categoryId?: number | null
      publisherId?: number | null
    }
    ```
  - **Output (BookPublicDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **PUT** `http://localhost:9800/books/:isbn/files`  
  **Roles:** ADMIN, SUPPORT  
  Update files associated with a book.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ isbn: string }` + Body:
    ```typescript
    {
      bookCover?: string
      bookFile?: string
    }
    ```
  - **Output (BookPublicDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **DELETE** `http://localhost:9800/books/isbn/:isbn`  
  **Roles:** ADMIN, SUPPORT  
  Delete a book by ISBN.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ isbn: string }`  
  - **Output:** `true` (boolean)

---


## Authors Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint              | USER | SUPPORT | ADMIN | Applied Validations                          |
|-----------------------|------|---------|-------|----------------------------------------------|
| GET /authors/id/:id   | ✔️   | ✔️      | ✔️    | AuthorIdParamDto (params)                    |
| GET /authors/name/:name| ✔️  | ✔️      | ✔️    | AuthorNameDto (params)                       |
| GET /authors/         | ✔️   | ✔️      | ✔️    | —                                            |
| POST /authors/        | ✖️   | ✔️      | ✔️    | CreateAuthorDto (body)                       |
| PUT /authors/id/:id   | ✖️   | ✔️      | ✔️    | AuthorIdParamDto (params), UpdateAuthorDto (body) |
| DELETE /authors/id/:id| ✖️   | ✖️      | ✔️    | AuthorIdParamDto (params)                    |

---

### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/authors/id/:id`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve author data by ID.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ id: number }`  
  - **Output (AuthorDto):**
    ```typescript
    {
      authorId: number,
      nameAuthor: string
    }
    ```

- **GET** `http://localhost:9800/authors/name/:name`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve author data by name (multiple results may appear depending on the supplied string).

  **Dataset (successful case):**  
  - **Input:** Parameter `{ name: string }`  
  - **Output (AuthorDto):**
    ```typescript
    {
      authorId: number,
      nameAuthor: string
    }
    ```

- **GET** `http://localhost:9800/authors/`  
  **Roles:** ADMIN, SUPPORT, USER  
  List all authors existing in the database.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (AuthorDto):**
    ```typescript
    {
      authorId: number,
      nameAuthor: string
    }
    ```

---

### Private Routes for Library Staff

- **POST** `http://localhost:9800/authors/`  
  **Roles:** ADMIN, SUPPORT  
  Create a new author.

  **Dataset (successful case):**  
  - **Input (CreateAuthorDto):**
    ```typescript
    {
      nameAuthor: string
    }
    ```
  - **Output (AuthorDto):**
    ```typescript
    {
      authorId: number,
      nameAuthor: string
    }
    ```

- **PUT** `http://localhost:9800/authors/id/:id`  
  **Roles:** ADMIN, SUPPORT  
  Update author data by ID.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ id: number }` + Body:
    ```typescript
    {
      nameAuthor?: string
    }
    ```
  - **Output (AuthorDto):**
    ```typescript
    {
      authorId: number,
      nameAuthor: string
    }
    ```

- **DELETE** `http://localhost:9800/authors/id/:id`  
  **Roles:** ADMIN  
  Delete an author by ID.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ id: number }`  
  - **Output:** `true` (boolean)

---


## Publishers Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint                  | USER | SUPPORT | ADMIN | Applied Validations                               |
|---------------------------|------|---------|-------|---------------------------------------------------|
| GET /publishers/id/:id    | ✔️   | ✔️      | ✔️    | PublisherIdParamDto (params)                      |
| GET /publishers/name/:name| ✔️   | ✔️      | ✔️    | PublisherNameDto (params)                         |
| GET /publishers/          | ✔️   | ✔️      | ✔️    | —                                                 |
| POST /publishers/         | ✖️   | ✔️      | ✔️    | CreatePublisherDto (body)                         |
| PUT /publishers/id/:id    | ✖️   | ✔️      | ✔️    | PublisherIdParamDto (params), UpdatePublisherDto (body) |
| DELETE /publishers/id/:id | ✖️   | ✖️      | ✔️    | PublisherIdParamDto (params)                      |

---

### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/publishers/id/:id`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve publisher data by ID.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output (PublisherDto):**
    ```typescript
    {
      publisherId: number,
      namePublisher: string,
      address?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }
    ```

- **GET** `http://localhost:9800/publishers/name/:name`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve publisher data by name (multiple results may appear depending on the supplied string).

  **Dataset (successful case):**  
  - **Input:** Params `{ name: string }`  
  - **Output (PublisherDto):**
    ```typescript
    {
      publisherId: number,
      namePublisher: string,
      address?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }
    ```

- **GET** `http://localhost:9800/publishers/`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve the complete list of publishers existing in the database.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (PublisherDto[]):**
    ```typescript
    [{
      publisherId: number,
      namePublisher: string,
      address?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }]
    ```

---

### Private Routes for Library Staff

- **POST** `http://localhost:9800/publishers/`  
  **Roles:** ADMIN, SUPPORT  
  Create a new publisher.

  **Dataset (successful case):**  
  - **Input (CreatePublisherDto):**
    ```typescript
    {
      publisherId: number,
      namePublisher: string,
      address?: string,
      city?: string,
      province?: string,
      postalCode?: string,
      country?: string,
      phone?: string,
      notes?: string
    }
    ```
  - **Output (PublisherDto):**
    ```typescript
    {
      publisherId: number,
      namePublisher: string,
      address?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }
    ```

- **PUT** `http://localhost:9800/publishers/id/:id`  
  **Roles:** ADMIN, SUPPORT  
  Update publisher data by ID.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ id: number }` + Body:
    ```typescript
    {
      namePublisher?: string,
      address?: string | null,
      city?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }
    ```
  - **Output (PublisherDto):**
    ```typescript
    {
      publisherId: number,
      namePublisher: string,
      address?: string | null,
      city?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }
    ```

- **DELETE** `http://localhost:9800/publishers/id/:id`  
  **Roles:** ADMIN  
  Permanently delete a publisher by ID.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ id: number }`  
  - **Output:** `true` (boolean)

---

## Categories Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint                  | USER | SUPPORT | ADMIN | Applied Validations                               |
|---------------------------|------|---------|-------|---------------------------------------------------|
| GET /categories/id/:id    | ✔️   | ✔️      | ✔️    | CategoryIdParamDto (params)                       |
| GET /categories/          | ✔️   | ✔️      | ✔️    | —                                                 |
| GET /categories/name/:name| ✔️   | ✔️      | ✔️    | CategoryNameDto (params)                          |
| POST /categories/         | ✖️   | ✔️      | ✔️    | CreateCategoryDto (body)                          |
| PUT /categories/id/:id    | ✖️   | ✔️      | ✔️    | CategoryIdParamDto (params), UpdateCategoryDto (body) |
| DELETE /categories/id/:id | ✖️   | ✖️      | ✔️    | CategoryIdParamDto (params)                       |

---

### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/categories/id/:id`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve a specific category by its identifier.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output (CategoryDto):**
    ```typescript
    {
      categoryId: number,
      nameCategory: string,
      subtopicCategory?: string | null
    }
    ```

- **GET** `http://localhost:9800/categories/`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve a list of all categories.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (CategoryDto[]):**
    ```typescript
    [{
      categoryId: number,
      nameCategory: string,
      subtopicCategory?: string | null
    }]
    ```

- **GET** `http://localhost:9800/categories/name/:name`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve one or more categories by name.

  **Dataset (successful case):**  
  - **Input:** Params `{ name: string }`  
  - **Output (CategoryDto):**
    ```typescript
    {
      categoryId: number,
      nameCategory: string,
      subtopicCategory?: string | null
    }
    ```

---

## Private Routes for Library Staff

- **POST** `http://localhost:9800/categories/`  
  **Roles:** ADMIN, SUPPORT  
  Create a new category.

  **Dataset (successful case):**  
  - **Input (CreateCategoryDto):**
    ```typescript
    {
      nameCategory: string,
      subtopicCategory?: string
    }
    ```
  - **Output (CategoryDto):**
    ```typescript
    {
      categoryId: number,
      nameCategory: string,
      subtopicCategory?: string | null
    }
    ```

- **PUT** `http://localhost:9800/categories/id/:id`  
  **Roles:** ADMIN, SUPPORT  
  Update an existing category by ID.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }` + Body:
    ```typescript
    {
      nameCategory?: string,
      subtopicCategory?: string | null
    }
    ```
  - **Output (CategoryDto):**
    ```typescript
    {
      categoryId: number,
      nameCategory: string,
      subtopicCategory?: string | null
    }
    ```

- **DELETE** `http://localhost:9800/categories/id/:id`  
  **Roles:** ADMIN  
  Permanently delete a category.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output:** `true` (boolean)

---

## Users Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint                   | USER | SUPPORT | ADMIN | Applied Validations                               |
|----------------------------|------|---------|-------|---------------------------------------------------|
| GET /users/id/:id          | ✔️   | ✔️      | ✔️    | UserIdParamDto (params)                           |
| GET /users/                | ✖️   | ✔️      | ✔️    | —                                                 |
| GET /users/name/:name      | ✖️   | ✔️      | ✔️    | UserNameDto (params)                              |
| POST /users/               | ✖️   | ✖️      | ✔️    | CreateUserDto (body)                              |
| PUT /users/id/:id          | ✖️   | ✔️      | ✔️    | UserIdParamDto (params), UpdateUserDto (body)     |
| DELETE /users/id/:id       | ✖️   | ✖️      | ✔️    | UserIdParamDto (params)                           |
| DELETE /users/drop/id/:id  | ✔️   | ✔️      | ✔️    | UserIdParamDto (params)                           |

---

### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/users/id/:id`  
  **Roles:** USER, SUPPORT, ADMIN  
  Retrieve user information by ID.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output (DetailedUserDto):**
    ```typescript
    {
      userId: number,
      dni: string,
      address: string | null,
      city: string | null,
      province: string | null,
      postalCode: string | null,
      country: string | null,
      phone: string,
      email: string,
      registrationDate: string, // ISO without time
      userDrop: boolean,
      daysDisciplinary: number,
      role: UserRole,
      fullname: string
    }
    ```

---

### Private Routes for Library Staff

- **GET** `http://localhost:9800/users/`  
  **Roles:** SUPPORT, ADMIN  
  Retrieve the complete list of users existing in the database.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (UserDto[]):**
    ```typescript
    [{
      userId: number,
      registrationDate: string, // ISO without time
      userDrop: boolean,
      role: UserRole,
      fullname: string
    }]
    ```

- **GET** `http://localhost:9800/users/name/:name`  
  **Roles:** SUPPORT, ADMIN  
  Retrieve user data by username.

  **Dataset (successful case):**  
  - **Input:** Params `{ username: string }`  
  - **Output (DetailedUserDto[]):**
    ```typescript
    [{
      userId: number,
      dni: string,
      address: string | null,
      city: string | null,
      province: string | null,
      postalCode: string | null,
      country: string | null,
      phone: string,
      email: string,
      registrationDate: string, // ISO without time
      userDrop: boolean,
      daysDisciplinary: number,
      role: UserRole,
      fullname: string
    }]
    ```

- **POST** `http://localhost:9800/users/`  
  **Roles:** ADMIN  
  Create a new user.

  **Dataset (successful case):**  
  - **Input (CreateUserDto):**
    ```typescript
    {
      dni: string,
      address?: string,
      city?: string,
      province?: string,
      postalCode?: string,
      country?: string,
      phone: string,
      email: string,
      password: string,
      fullname: string,
      role: UserRole,
      daysDisciplinary?: number
    }
    ```
  - **Output (DetailedUserDto):**
    ```typescript
    {
      userId: number,
      dni: string,
      address: string | null,
      city: string | null,
      province: string | null,
      postalCode: string | null,
      country: string | null,
      phone: string,
      email: string,
      registrationDate: string, // ISO without time
      userDrop: boolean,
      daysDisciplinary: number,
      role: UserRole,
      fullname: string
    }
    ```

- **PUT** `http://localhost:9800/users/id/:id`  
  **Roles:** SUPPORT, ADMIN  
  Update user data by ID.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }` + Body:
    ```typescript
    {
      dni?: string,
      address?: string,
      city?: string,
      province?: string,
      postalCode?: string,
      country?: string,
      phone?: string,
      email?: string,
      password?: string,
      fullname?: string,
      userDrop?: boolean,
      role?: UserRole,
      daysDisciplinary?: number
    }
    ```
  - **Output (DetailedUserDto):**
    ```typescript
    {
      userId: number,
      dni: string,
      address: string | null,
      city: string | null,
      province: string | null,
      postalCode: string | null,
      country: string | null,
      phone: string,
      email: string,
      registrationDate: string, // ISO without time
      userDrop: boolean,
      daysDisciplinary: number,
      role: UserRole,
      fullname: string
    }
    ```

- **DELETE** `http://localhost:9800/users/drop/id/:id`  
  **Roles:** ADMIN, SUPPORT, USER  
  Logical deletion of a user.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output:** `true` (boolean)

- **DELETE** `http://localhost:9800/users/id/:id`  
  **Roles:** ADMIN, SUPPORT, USER  
  Physical deletion of a user.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output:** `true` (boolean)

---

## Loans Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint                 | USER | SUPPORT | ADMIN | Applied Validations                               |
|--------------------------|------|---------|-------|---------------------------------------------------|
| GET /loans/id/:id        | ✔️   | ✔️      | ✔️    | LoanIdParamDto (params)                           |
| GET /loans/              | ✔️   | ✔️      | ✔️    | —                                                 |
| GET /loans/user/:userId  | ✖️   | ✔️      | ✔️    | LoanUserIdDto (params)                            |
| GET /loans/isbn/:isbn    | ✖️   | ✔️      | ✔️    | LoanIsbnDto (params)                              |
| POST /loans/             | ✔️   | ✔️      | ✔️    | CreateLoanDto (body)                              |
| PUT /loans/id/:id        | ✖️   | ✔️      | ✔️    | LoanIdParamDto (params), UpdateLoanDto (body)     |
| DELETE /loans/id/:id     | ✖️   | ✔️      | ✔️    | LoanIdParamDto (params)                           |

---

### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/loans/id/:id`  
  **Roles:** USER, SUPPORT, ADMIN  
  Retrieve information about a specific loan by its ID.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output (LoanDto):**
    ```typescript
    {
      loanId: number,
      userId: number,
      isbn: string,
      loanDate: string, // ISO 8601
      returnDate: string | null,
      status: string
    }
    ```

- **GET** `http://localhost:9800/loans/`  
  **Roles:** USER, SUPPORT, ADMIN  
  Retrieve the list of loans existing in the database.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (LoanDto[]):**
    ```typescript
    [{
      loanId: number,
      userId: number,
      isbn: string,
      loanDate: string,
      returnDate: string | null,
      status: string
    }]
    ```

- **GET** `http://localhost:9800/loans/user/:userId`  
  **Roles:** SUPPORT, ADMIN  
  Retrieve loans of a specific user by userId.

  **Dataset (successful case):**  
  - **Input:** Params `{ userId: number }`  
  - **Output (LoanDto[]):**
    ```typescript
    [{
      loanId: number,
      userId: number,
      isbn: string,
      loanDate: string,
      returnDate: string | null,
      status: string
    }]
    ```

- **GET** `http://localhost:9800/loans/isbn/:isbn`  
  **Roles:** SUPPORT, ADMIN  
  Retrieve loans by ISBN.

  **Dataset (successful case):**  
  - **Input:** Params `{ isbn: string }`  
  - **Output (LoanDto[]):**
    ```typescript
    [{
      loanId: number,
      userId: number,
      isbn: string,
      loanDate: string,
      returnDate: string | null,
      status: string
    }]
    ```

- **POST** `http://localhost:9800/loans/`  
  **Roles:** USER, SUPPORT, ADMIN  
  Create a new loan.

  **Dataset (successful case):**  
  - **Input (CreateLoanDto):**
    ```typescript
    {
      userId: number,
      isbn: string,
      loanDate: string, // ISO
      returnDate?: string // ISO
    }
    ```
  - **Output (LoanDto):**
    ```typescript
    {
      loanId: number,
      userId: number,
      isbn: string,
      loanDate: string,
      returnDate: string | null,
      status: string
    }
    ```

---

### Private Routes for Library Staff

- **PUT** `http://localhost:9800/loans/id/:id`  
  **Roles:** SUPPORT, ADMIN  
  Update an existing loan.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }` + Body:
    ```typescript
    {
      returnDate?: string, // ISO
      status?: string
    }
    ```
  - **Output (LoanDto):**
    ```typescript
    {
      loanId: number,
      userId: number,
      isbn: string,
      loanDate: string,
      returnDate: string | null,
      status: string
    }
    ```

- **DELETE** `http://localhost:9800/loans/id/:id`  
  **Roles:** SUPPORT, ADMIN  
  Delete a loan.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output:** `true` (boolean)

---

## Histories Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint                   | USER | SUPPORT | ADMIN | Applied Validations                               |
|----------------------------|------|---------|-------|---------------------------------------------------|
| GET /histories/id/:id      | ✔️   | ✔️      | ✔️    | HistoryIdParamDto (params)                        |
| GET /histories/            | ✔️   | ✔️      | ✔️    | —                                                 |
| GET /histories/loan/:loanId| ✔️   | ✔️      | ✔️    | HistoryLoanIdParamDto (params)                    |
| POST /histories/           | ✖️   | ✔️      | ✔️    | CreateHistoryDto (body)                           |
| PUT /histories/id/:id      | ✖️   | ✔️      | ✔️    | HistoryIdParamDto (params), UpdateHistoryDto (body) |
| DELETE /histories/id/:id   | ✖️   | ✔️      | ✔️    | HistoryIdParamDto (params)                        |

---

### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/histories/id/:id`  
  **Roles:** USER, SUPPORT, ADMIN  
  Retrieve information about a specific history by its ID.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output (HistoryDto):**
    ```typescript
    {
      historyId: number,
      loanId: number | null,
      dateFeedback: string | null, // ISO 8601
      feedback: string | null
    }
    ```

- **GET** `http://localhost:9800/histories/`  
  **Roles:** USER, SUPPORT, ADMIN  
  Retrieve the list of histories existing in the database.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (HistoryDto[]):**
    ```typescript
    [{
      historyId: number,
      loanId: number | null,
      dateFeedback: string | null,
      feedback: string | null
    }]
    ```

- **GET** `http://localhost:9800/histories/loan/:loanId`  
  **Roles:** USER, SUPPORT, ADMIN  
  Retrieve histories linked to a specific loan by loanId.

  **Dataset (successful case):**  
  - **Input:** Params `{ loanId: number }`  
  - **Output (HistoryDto[]):**
    ```typescript
    [{
      historyId: number,
      loanId: number,
      dateFeedback: string | null,
      feedback: string | null
    }]
    ```

---

### Private Routes for Library Staff

- **POST** `http://localhost:9800/histories/`  
  **Roles:** SUPPORT, ADMIN  
  Create a new history.

  **Dataset (successful case):**  
  - **Input (CreateHistoryDto):**
    ```typescript
    {
      loanId?: number,
      dateFeedback?: string, // ISO
      feedback?: string
    }
    ```
  - **Output (HistoryDto):**
    ```typescript
    {
      historyId: number,
      loanId: number | null,
      dateFeedback: string | null,
      feedback: string | null
    }
    ```

- **PUT** `http://localhost:9800/histories/id/:id`  
  **Roles:** SUPPORT, ADMIN  
  Update an existing history by ID.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }` + Body:
    ```typescript
    {
      loanId?: number,
      dateFeedback?: string, // ISO
      feedback?: string
    }
    ```
  - **Output (HistoryDto):**
    ```typescript
    {
      historyId: number,
      loanId: number | null,
      dateFeedback: string | null,
      feedback: string | null
    }
    ```

- **DELETE** `http://localhost:9800/histories/id/:id`  
  **Roles:** SUPPORT, ADMIN  
  Delete a history.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output:** `true` (boolean)

---

## Auth Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint            | USER | SUPPORT | ADMIN | Applied Validations       |
|---------------------|------|---------|-------|---------------------------|
| POST /auth/register | ✖️   | ✖️      | ✖️    | RegisterUserDto (body)    |
| POST /auth/login    | ✔️   | ✔️      | ✔️    | LoginUserDto (body)       |
| POST /auth/refresh  | ✔️   | ✔️      | ✔️    | RefreshTokenDto (body)    |
| POST /auth/logout   | ✔️   | ✔️      | ✔️    | LogoutUserDto (body)      |

---

### Public Routes Free of Authentication (access without authorization or roles)

- **POST** `http://localhost:9800/auth/register`  
  **Roles:** Public (no token)  
  Creates a new user with default role **USER**.  
  **Note:** This action is open, but only standard users can be created; registering SUPPORT or ADMIN is not allowed here.

  **Dataset (successful case):**  
  - **Input (RegisterDto):**
    ```typescript
    {
      dni: string,
      address?: string,
      city?: string,
      province?: string,
      postalCode?: string,
      country?: string,
      phone: string,
      email: string,
      password: string,
      fullname: string
    }
    ```
  - **Output (SignDto):**
    ```typescript
    {
      user: UserDto,
      authorization: string
    }
    ```

---

### Private Routes for Registered Users (JWT token required)

- **POST** `http://localhost:9800/auth/login`  
  **Roles:** USER, SUPPORT, ADMIN  
  Log in and obtain a JWT token.  
  **Note:** All roles can authenticate with their credentials.

  **Dataset (successful case):**  
  - **Input (LoginDto):**
    ```typescript
    {
      email: string,
      password: string
    }
    ```
  - **Output (SignDto):**
    ```typescript
    {
      user: UserDto,
      authorization: string
    }
    ```

- **POST** `http://localhost:9800/auth/refresh`  
  **Roles:** USER, SUPPORT, ADMIN  
  Renew JWT token using a valid refresh token.  
  **Note:** Ensures session continuity without requiring re-login.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (SignDto):**
    ```typescript
    {
      user: UserDto,
      authorization: string
    }
    ```

- **POST** `http://localhost:9800/auth/logout`  
  **Roles:** USER, SUPPORT, ADMIN  
  Log out and invalidate the refresh token.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output:** `true` (boolean)
