# Student Management REST API (CRUD)

A beginner-friendly REST API built with Node.js, Express and MongoDB using Mongoose.

## Student fields

- `name`: required text
- `rollNo`: required unique text
- `course`: required text
- `marks`: required number from 0 to 100

## Setup

1. Install Node.js.
2. Clone this repository and open its folder in VS Code.
3. Install packages:

   ```bash
   npm install
   ```

4. Create a file named `.env` in the project root. Copy the contents of `.env.example` and replace the MongoDB username, password and cluster address with your own Atlas connection string.
5. Start the API:

   ```bash
   npm start
   ```

The server runs at `http://localhost:3000`.

## API endpoints

| Method | Endpoint | Purpose | Success status |
|---|---|---|---|
| POST | `/students` | Add a student | 201 |
| GET | `/students` | List all students | 200 |
| GET | `/students/:id` | Get one student by MongoDB ID | 200 |
| PUT | `/students/:id` | Update a student | 200 |
| DELETE | `/students/:id` | Delete a student | 200 |

## Test data

Send this JSON body with the POST request to `http://localhost:3000/students`:

```json
{
  "name": "Vijay",
  "rollNo": "101",
  "course": "CSE",
  "marks": 85
}
```

For GET by ID, PUT and DELETE, replace `:id` with the MongoDB `_id` returned by POST.

## Validation and HTTP errors

- 400: invalid input, invalid ID, or Mongoose validation error
- 404: student does not exist
- 409: duplicate roll number
- 500: server/database error

**Important:** Never upload your real `.env` file or MongoDB password to GitHub.
