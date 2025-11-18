# Hostel Management System

## Setup

### Backend (Node.js/Express/MongoDB)

1. Ensure you have a `.env` file in the root directory with the following variables:
   ```
   PORT=3000
   JWT_SECRET=your-secret-key-here
   JWT_EXPIRES_IN=1d
   MONGO_URL=mongodb://localhost:27017/hostelapp
   ```
   
   **For MongoDB Atlas (cloud database):**
   - Get your connection string from MongoDB Atlas
   - Whitelist your IP address in Atlas Network Access
   - Update `MONGO_URL` in `.env`

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run in dev mode:
   ```bash
   npm run dev
   ```
   
   The server will start on `http://localhost:3000`

### Frontend (React/Vite)

1. Navigate to the client directory:
   ```bash
   cd client
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```
   
   The frontend will start on `http://localhost:5173`

## Troubleshooting

### Registration/Login Not Working?

1. **Backend not running:** Make sure the backend server is running on port 3000
   - Check: Open `http://localhost:3000/api/health` in a browser
   - Should return: `{"status":"ok"}`

2. **MongoDB connection issues:**
   - **For MongoDB Atlas:** Ensure your IP is whitelisted in Network Access
   - **For local MongoDB:** Make sure MongoDB is installed and running
   - Check your `.env` file has correct `MONGO_URL`

3. **Check backend logs** when starting the server for any error messages

### Common Errors

- **"Cannot connect to server":** Backend is not running. Start it with `npm run dev` (or `npm start`)
- **"Email already registered":** The email is already in use. Try a different email or login instead
- **"Validation error":** Check that all required fields are filled with valid data

## API Base
- Auth: `/api/auth`
- Students: `/api/students`

## Auth
- POST `/api/auth/register` { name, email, password, role? }
- POST `/api/auth/login` { email, password }
- POST `/api/auth/logout`
- GET `/api/auth/profile` (Bearer token required)

## Students
- POST `/api/students` (admin) Create student
- GET `/api/students` (admin) List students
- GET `/api/students/:id` Get student by id
- PUT `/api/students/:id` (admin) Update student
- DELETE `/api/students/:id` (admin) Delete student

Include `Authorization: Bearer <token>` for protected endpoints.
