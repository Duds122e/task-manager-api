# Task Manager API

A RESTful API built with Symfony and API Platform for managing tasks.

## Features

- CRUD operations for tasks
- Automatic timestamp creation
- Task completion tracking
- Interactive API documentation
- Dockerized database setup

## Requirements

- Docker & Docker Compose
- PHP 8.2+
- Composer

## Setup Instructions

### 1. Clone and Install Dependencies

```bash
cd task-manager-api
composer install
```

### 2. Start Docker Containers

```bash
docker compose up -d
```

This will start:
- MySQL database on port 3307
- phpMyAdmin on http://localhost:8081

### 3. Database Setup

```bash
# Create database (if needed)
docker exec -it task_manager_api_mysql mysql -uroot -ptask_manager_api_root_password -e "CREATE DATABASE IF NOT EXISTS task_manager_api;"

# Grant permissions
docker exec -it task_manager_api_mysql mysql -uroot -ptask_manager_api_root_password -e "GRANT ALL PRIVILEGES ON task_manager_api.* TO 'task_manager_api_user'@'%';"

# Run migrations
php bin/console doctrine:migrations:migrate
```

### 4. Start Development Server

```bash
php -S localhost:8000 -t public
```

## API Endpoints

The API is accessible at `http://localhost:8000/api`

### Available Operations

- `GET /api/tasks` - List all tasks
- `POST /api/tasks` - Create a new task
- `GET /api/tasks/{id}` - Get a specific task
- `PUT /api/tasks/{id}` - Update a task
- `PATCH /api/tasks/{id}` - Partially update a task
- `DELETE /api/tasks/{id}` - Delete a task

### Task Entity Structure

```json
{
  "title": "string",
  "description": "string",
  "isCompleted": "boolean",
  "createdAt": "datetime"
}
```

## API Documentation

Interactive API documentation is available at:
- **Swagger UI**: `http://localhost:8000/api/docs`
- **OpenAPI**: `http://localhost:8000/api/docs.json`

## Database Access

- **phpMyAdmin**: http://localhost:8081
- **Database**: task_manager_api
- **User**: task_manager_api_user
- **Password**: task_manager_api_password

## Example Usage

### Create a Task

```bash
curl -X POST http://localhost:8000/api/tasks \
  -H "Content-Type: application/ld+json" \
  -d '{
    "title": "Complete project",
    "description": "Finish the task manager API project"
  }'
```

### Mark Task as Completed

```bash
curl -X PATCH http://localhost:8000/api/tasks/1 \
  -H "Content-Type: application/merge-patch+json" \
  -d '{"isCompleted": true}'
```

### Get All Tasks

```bash
curl http://localhost:8000/api/tasks
```

## Project Structure

```
task-manager-api/
├── src/
│   ├── Entity/
│   │   └── Task.php          # Task entity with API annotations
│   └── Repository/
│       └── TaskRepository.php
├── migrations/               # Database migrations
├── docker-compose.yaml       # Docker configuration
├── .env                     # Environment variables
└── public/                   # Web root
```

## Development

### Add New Fields to Task Entity

1. Modify `src/Entity/Task.php`
2. Create migration: `php bin/console make:migration`
3. Run migration: `php bin/console doctrine:migrations:migrate`

### Stop Services

```bash
docker compose down
```

## Troubleshooting

### Database Connection Issues

1. Ensure Docker containers are running: `docker compose ps`
2. Check database exists in phpMyAdmin
3. Verify .env configuration

### Port Conflicts

- MySQL uses port 3307 (not 3306)
- phpMyAdmin uses port 8081 (not 8080)

## License

Private project for educational purposes.
