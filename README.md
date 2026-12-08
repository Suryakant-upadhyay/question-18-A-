# Question 18 – Part A
## Soft Delete Implementation

**Technology Stack:**
- Node.js
- Express.js
- MongoDB
- Mongoose

### Project Description
This project implements Soft Delete functionality using Mongoose middleware.

### Features
1. Created_at timestamp.
2. Updated_at timestamp.
3. Deleted_at timestamp.
4. Soft Delete functionality.
5. Automatically excludes deleted records from default queries.
6. Restore deleted records.
7. Permanent delete functionality.

### API Endpoints
- POST `/api/users` – Create User
- GET `/api/users` – Get Active Users
- GET `/api/users/deleted` – Get Deleted Users
- PUT `/api/users/:id` – Update User
- DELETE `/api/users/:id` – Soft Delete
- PATCH `/api/users/:id/restore` – Restore User
- DELETE `/api/users/:id/permanent` – Permanent Delete

### Conclusion
The project demonstrates how Soft Delete can preserve database records while excluding deleted records from normal queries.
