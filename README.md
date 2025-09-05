
# Laravel REST API with Authentication

This project is a simple RESTful API built with Laravel, featuring user authentication and product management. It is designed as a learning resource for building secure APIs using Laravel's built-in features.

## Features
- User registration and login (authentication)
- Product CRUD (Create, Read, Update, Delete) operations
- Token-based authentication using Laravel Sanctum
- SQLite database for easy setup

## Requirements
- PHP >= 7.4
- Composer
- Laravel >= 8.x
- Node.js & npm (for frontend assets, if needed)

## Setup Instructions

1. **Clone the repository:**
	```sh
	git clone <repository-url>
	cd laravel-rest-api-with-auth
	```

2. **Install dependencies:**
	```sh
	composer install
	npm install && npm run dev
	```

3. **Copy the example environment file and set your environment variables:**
	```sh
	cp .env.example .env
	```
	Edit `.env` as needed (e.g., set `DB_CONNECTION=sqlite`).

4. **Create the SQLite database file:**
	```sh
	touch database/database.sqlite
	```

5. **Generate application key:**
	```sh
	php artisan key:generate
	```

6. **Run migrations:**
	```sh
	php artisan migrate
	```

7. **(Optional) Seed the database:**
	```sh
	php artisan db:seed
	```

8. **Serve the application:**
	```sh
	php artisan serve
	```
	The API will be available at `http://localhost:8000`.

## API Endpoints

### Authentication
- `POST /api/register` — Register a new user
- `POST /api/login` — Login and receive an access token

### Products
- `GET /api/products` — List all products
- `POST /api/products` — Create a new product (auth required)
- `GET /api/products/{id}` — Get a single product
- `PUT /api/products/{id}` — Update a product (auth required)
- `DELETE /api/products/{id}` — Delete a product (auth required)

## Testing
Run tests with:
```sh
php artisan test
```

## License
This project is open-source and available under the [MIT license](LICENSE).
