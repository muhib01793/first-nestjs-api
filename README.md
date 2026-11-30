# First NestJS API

A RESTful Users API built with NestJS and TypeScript.

## Features

- Create a user
- Get all users
- Get a user by ID
- Replace a user using PUT
- Update a user using PATCH
- Delete a user
- DTO validation
- Error handling
- TypeScript interfaces

## Technologies

- Node.js
- NestJS
- TypeScript
- class-validator
- class-transformer

## Installation

```bash
npm install
```

## Run the project

```bash
npm run start:dev
```

Server URL:

http://localhost:3000

## API Endpoints

| Method | Endpoint   | Description    |
| ------ | ---------- | -------------- |
| GET    | /users     | Get all users  |
| GET    | /users/:id | Get user by ID |
| POST   | /users     | Create user    |
| PUT    | /users/:id | Replace user   |
| PATCH  | /users/:id | Update user    |
| DELETE | /users/:id | Delete user    |

## Example Create User Request

POST /users

```json
{
  "name": "Muhib",
  "email": "muhib@gmail.com",
  "age": 22
}
```

## Important

Currently, users are stored in memory.
Data is lost when the server restarts.
