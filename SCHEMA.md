# Database Schema

Createa a database to model a library system.
The admin can store `books`, each books has `copies` that are rented (`loan`) to `users`
Books are organized by `genre`

## Database name

- library_db

## Tables

- books
- copies
- loans
- users
- genres

## Table name: books

- id PK BIGINT UNSIGNED NOT NULL UNIQUE AI INDEX
- title VARCHAR(255) NOT NULL
- plot TEXT NULL
- author VARCHAR(200) NOT NULL INDEX
- is_available TINYINT NOT NULL DEFAULT(1)
- note TEXT NULL

## Pivot Table: book_genre

- id
- book_id
- genre_id

## Table genres

- id
- name
- slug

## Table copies

- id PK BIGINT NOT NULL UNIQUE AI INDEX
- book_id FK BIGINT UNSIGNED
- isbn CHAR(13) NOT NULL UNIQUE INDEX
- year YEAR NOT NULL
- pages SMALLINT NULL
- position VARCHAR(10) NOT NULL
- publisher VARCHAR(200) NOT NuLL
- edition VARCHAR(10) NULL
- language CHAR(3) NOT NULL DEFAULT('ita')
  
## Table loans

- id
- copy_id
- user_id
- start_date
- end_date
- note TEXT NULL

## Table users

- id
- name
- lastname
- address
- email
- phone
- registration_number
- registration_date
