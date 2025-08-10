# Rust Axum REST API

A high-performance REST API built with Rust using Axum web framework and PostgreSQL database. This project demonstrates modern async Rust web development with compile-time SQL verification using SQLx.

## Features

- 🚀 High-performance async HTTP server with Axum
- 🗄️ PostgreSQL database integration with SQLx
- 🔍 Compile-time SQL query verification
- 🐳 Docker support for easy development
- 📝 CRUD operations for users and posts
- 🛡️ Type-safe database operations
- 🔄 Modern Axum state management (using `State` extractor instead of deprecated `Extension`)

## Based On

This project is based on the tutorial: [Create High-Performance REST API with Rust](https://www.rustfinity.com/blog/create-high-performance-rest-api-with-rust?utm_source=perplexity)

## Prerequisites

- Rust (latest stable version)
- Docker and Docker Compose
- PostgreSQL (if running without Docker)

## Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd rust-axum-rest-api
```

### 2. Create environment file

Create a `.env` file in the project root with the following content:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=password
POSTGRES_DB=rust-axum-rest-api
DATABASE_URL=postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@localhost:5432/${POSTGRES_DB}
```

**Note**: The `DATABASE_URL` uses variable substitution from the `POSTGRES_*` variables to avoid credential duplication.

### 3. Start PostgreSQL with Docker

```bash
docker-compose up -d
```

This will start a PostgreSQL container with:
- Port: 5432
- Database: rust-axum-rest-api
- Username: postgres
- Password: password

### 4. Run database migrations

```bash
# Install sqlx CLI if you haven't already
cargo install sqlx-cli --no-default-features --features postgres

# Run migrations (if you have any)
sqlx migrate run
```

### 5. Run the application

```bash
cargo run
```

The server will start on `http://127.0.0.1:5000`

## API Endpoints

### Users
- `POST /users` - Create a new user
- `GET /users` - Get all users (if implemented)

### Posts
- `GET /posts` - Get all posts
- `POST /posts` - Create a new post
- `GET /posts/{id}` - Get a specific post
- `PUT /posts/{id}` - Update a post
- `DELETE /posts/{id}` - Delete a post

## Development

### State Management

This project uses Axum's modern `State` extractor pattern for dependency injection instead of the older `Extension` approach. All handlers receive the database pool via:

```rust
pub async fn handler_name(
    State(pool): State<Pool<Postgres>>,
    // other extractors...
) -> Result<Json<T>, StatusCode> {
    // handler logic
}
```

The state is configured in `main.rs` using `.with_state(pool)` on the router.

### Database Management

The project uses Docker Compose to manage the PostgreSQL database. The database data is persisted in a Docker volume named `pgdata`.

To reset the database:
```bash
docker-compose down -v  # Removes containers and volumes
docker-compose up -d    # Start fresh database
```

To view database logs:
```bash
docker-compose logs db
```

### Code Quality

```bash
# Check code formatting
cargo fmt --check

# Run linter
cargo clippy

# Type checking
cargo check
```

## Project Structure

```
src/
├── main.rs           # Application entry point and server setup
├── handlers/         # HTTP request handlers
│   ├── mod.rs
│   ├── posts.rs      # Post-related endpoints
│   └── users.rs      # User-related endpoints
└── models/           # Database models and schemas
    ├── mod.rs
    ├── post.rs       # Post model
    └── user.rs       # User model
```

## Environment Variables

- `POSTGRES_USER` - PostgreSQL username (used by Docker Compose)
- `POSTGRES_PASSWORD` - PostgreSQL password (used by Docker Compose)
- `POSTGRES_DB` - PostgreSQL database name (used by Docker Compose)
- `DATABASE_URL` - Complete database connection string (used by SQLx)

## Technologies Used

- **[Axum](https://github.com/tokio-rs/axum)** - Modern async web framework
- **[SQLx](https://github.com/launchbadge/sqlx)** - Async SQL toolkit with compile-time verification
- **[Tokio](https://tokio.rs/)** - Async runtime
- **[Serde](https://serde.rs/)** - Serialization framework
- **[PostgreSQL](https://www.postgresql.org/)** - Database
- **[Docker](https://www.docker.com/)** - Containerization

## License

This project is open source and available under the [MIT License](LICENSE).
