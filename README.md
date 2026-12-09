# VCM API: Virtual Classroom Manager

A REST API for a virtual classroom manager. Teachers and students create accounts, teachers create classes, and classes can have assignments. It is built with Node.js, Express and MongoDB (through Mongoose). Authentication uses hashed passwords and JSON Web Tokens (JWT).

## Tech stack

| Purpose            | Technology                       |
| ------------------ | -------------------------------- |
| Runtime            | Node.js                          |
| Web framework      | Express 4                        |
| Database           | MongoDB Atlas, through Mongoose 8 |
| Password hashing   | bcrypt                           |
| Authentication     | jsonwebtoken (JWT)               |
| Config             | dotenv                           |
| Cross-origin calls | cors                             |
| Development        | nodemon                          |

## Project structure

```
vcm-api/
├── server.js                  # App entry point: connects to MongoDB, sets up middleware, mounts routes
├── middleware/
│   └── authMiddleware.js      # Checks the JWT in the Authorization header
├── models/
│   ├── User.js                # User schema (student or teacher)
│   ├── Class.js               # Class schema
│   └── Assignment.js          # Assignment schema
└── routes/
    ├── authRoutes.js          # Sign up and log in
    ├── userRoutes.js          # User CRUD and sync
    ├── classRoutes.js         # Class CRUD
    ├── assignmentRoutes.js    # Assignment CRUD
    └── publicRoutes.js        # Empty placeholder
```

## Getting started

### Prerequisites

- Node.js 18 or later
- A MongoDB Atlas cluster, or another MongoDB server that accepts `mongodb+srv://` connection strings

### Installation

```bash
git clone https://github.com/sarahbethea/vcm-api.git
cd vcm-api
npm install
```

### Environment variables

Create a `.env` file in the project root. It is listed in `.gitignore`, so it is never committed.

```env
DATABASE_USER=your_mongodb_username
DATABASE_PASSWORD=your_mongodb_password
DATABASE_CLUSTER_URL=your-cluster.xxxxx.mongodb.net
DATABASE_NAME=your_database_name
JWT_SECRET=a_long_random_secret_string
PORT=5001            # optional, defaults to 5001
```

The server builds the connection string from these values:

```
mongodb+srv://<DATABASE_USER>:<DATABASE_PASSWORD>@<DATABASE_CLUSTER_URL>/<DATABASE_NAME>?retryWrites=true&w=majority
```

### Running the server

```bash
node server.js
# or, to restart automatically when files change:
npx nodemon server.js
```

If it starts correctly you will see:

```
Server running on port 5001
MongoDB connected successfully.
```

Open `http://localhost:5001/` to check: it responds with `API is running...`.

## Data models

### User

| Field             | Type            | Notes                               |
| ----------------- | --------------- | ----------------------------------- |
| `firstName`       | String          | Required                            |
| `lastName`        | String          | Required                            |
| `email`           | String          | Required, unique                    |
| `password`        | String          | Required, stored as a bcrypt hash   |
| `role`            | String          | Required, `student` or `teacher`    |
| `enrolledClasses` | [ObjectId]      | References `Class`                  |

### Class

| Field         | Type       | Notes              |
| ------------- | ---------- | ------------------ |
| `title`       | String     | Required           |
| `description` | String     | Required           |
| `teacherId`   | String     | Required           |
| `students`    | [ObjectId] | References `User`  |

### Assignment

| Field         | Type       | Notes                                  |
| ------------- | ---------- | -------------------------------------- |
| `classId`     | ObjectId   | References `Class`                     |
| `title`       | String     | Required                               |
| `description` | String     |                                        |
| `dueDate`     | Date       |                                        |
| `completedBy` | [ObjectId] | References `User`: students who finished it |

Every model also gets `createdAt` and `updatedAt` timestamps automatically.

## API reference

All request and response bodies are JSON. Send requests with the header `Content-Type: application/json`.

### Auth: `/api/auth`

| Method | Endpoint            | Description                                  |
| ------ | ------------------- | -------------------------------------------- |
| POST   | `/api/auth/signup`  | Register a new user                          |
| POST   | `/api/auth/login`   | Log in and receive a JWT (valid for 2 hours) |

**Sign up**

```http
POST /api/auth/signup
{
  "firstName": "Ada",
  "lastName": "Lovelace",
  "email": "ada@example.com",
  "password": "secret123",
  "role": "teacher"
}
```

`role` defaults to `student` if left out. Response: `201 { "message": "User registered successfully" }`. If the email is already taken the response is `400`.

**Log in**

```http
POST /api/auth/login
{
  "email": "ada@example.com",
  "password": "secret123"
}
```

Response:

```json
{
  "message": "Login successful",
  "user": { "id": "...", "firstName": "Ada", "lastName": "Lovelace", "role": "teacher" },
  "token": "<jwt>"
}
```

The login route returns `404` if no user has that email and `401` if the password is wrong.

### Users: `/api/users`

| Method | Endpoint           | Description                                         |
| ------ | ------------------ | --------------------------------------------------- |
| GET    | `/api/users`       | List all users                                      |
| GET    | `/api/users/:id`   | Get one user by ID                                  |
| POST   | `/api/users`       | Create a user (use `/api/auth/signup` instead)      |
| PUT    | `/api/users/:id`   | Replace a user's fields                             |
| PATCH  | `/api/users/:id`   | Update `firstName`, `lastName` and/or `email`       |
| POST   | `/api/users/sync`  | Create the user for an email if they don't exist yet |

### Classes: `/api/classes`

| Method | Endpoint             | Description          |
| ------ | -------------------- | -------------------- |
| GET    | `/api/classes`       | List all classes     |
| GET    | `/api/classes/:id`   | Get one class by ID  |
| POST   | `/api/classes`       | Create a class       |
| PUT    | `/api/classes/:id`   | Update a class       |
| DELETE | `/api/classes/:id`   | Delete a class       |

Example: create a class

```http
POST /api/classes
{
  "title": "Intro to Biology",
  "description": "Cells, genetics and ecosystems",
  "teacherId": "<teacher user id>"
}
```

### Assignments

`routes/assignmentRoutes.js` defines full CRUD (GET all, GET by ID, POST, PUT, DELETE) for assignments, but `server.js` does not mount it yet. To turn it on, add these lines to `server.js`:

```js
app.use('/api/assignments', assignmentRoutes);
```

### Authentication middleware

`middleware/authMiddleware.js` reads a token from the `Authorization: Bearer <token>` header and verifies it with `JWT_SECRET`. A request with no token gets `401` and one with an invalid or expired token gets `403`. When the token is valid, the decoded `{ id, email, role }` is attached to `req.user`.

The middleware is written but switched off in `server.js` (the lines are commented out), so the user and class routes are currently open. To protect them, uncomment these two lines:

```js
const authenticate = require('./middleware/authMiddleware')
// ...
app.use(authenticate);
```

## Known issues and future work

- **Assignment routes are not mounted** in `server.js` (see above).
- **Authentication is turned off** for the private routes (see above).
- **Role-based permissions:** the JWT carries the user's role, but no route checks it yet. For example, students can currently create classes.
- **`POST /api/users`** sets `email` from `req.body.role` and does not set a password or role, so it fails validation. Use `/api/auth/signup` to create users.
- **`GET /api/users?email=...`** never runs: an earlier `GET /` route that lists all users handles the request first.
- **`PATCH /api/users/:id`** does not `await` the save, so it responds before the update finishes.
- **`POST /api/users/sync`** reassigns a `const` variable when creating a new user, which throws an error. A synced user would also have no password, which the User schema requires.
- **Sign up** defaults `firstName` and `lastName` to empty strings, which the User schema rejects as missing. Both fields must be sent.
- **`body-parser`** is required in `server.js` but not listed in `package.json`; it works only because Express installs it. `express.json()` could replace it.
- `routes/publicRoutes.js` is empty.
- There is no automated test suite and no `start` script in `package.json`.
- `node_modules/` is committed to the repository even though `.gitignore` lists it.

## Author

Sarah Bethea
