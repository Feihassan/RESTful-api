# Flask RESTful Courses API

A simple RESTful API for managing courses using Flask and SQLAlchemy.

## Setup

1. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set up the database:
   ```bash
   flask db init
   flask db migrate -m "Initial migration"
   flask db upgrade
   ```

4. Run the application:
   ```bash
   flask run
   ```

## API Endpoints

- `GET /api/courses` - Get all courses
- `GET /api/courses/<id>` - Get a specific course
- `POST /api/courses` - Create a new course
- `PUT /api/courses/<id>` - Update a course
- `DELETE /api/courses/<id>` - Delete a course

## Course Model

- `id` (integer, primary key)
- `name` (string, required, unique)
- `description` (text, optional)
- `credits` (integer, default: 3)

## Example Requests

Create a new course:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"name":"Mathematics","description":"Introduction to Mathematics","credits":4}' http://localhost:5000/api/courses
```

Get all courses:
```bash
curl http://localhost:5000/api/courses
```
