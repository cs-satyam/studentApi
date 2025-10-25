# Student Record Manager

A full-stack web application for managing student records, built with React frontend and Express.js backend with MongoDB database.

## Features

- **Add New Students**: Create student records with name, age, and course information
- **View All Students**: Display all student records in a responsive card layout
- **Edit Student Details**: Update existing student information
- **Delete Students**: Remove student records with confirmation
- **Responsive Design**: Works on desktop and mobile devices
- **Real-time Updates**: Changes reflect immediately in the UI

## Tech Stack

### Frontend
- React 19.2.0
- Axios for API calls
- CSS3 for styling
- React Testing Library

### Backend
- Node.js with Express.js
- MongoDB with Mongoose
- CORS for cross-origin requests
- dotenv for environment variables

## Prerequisites

Before running this application, make sure you have the following installed:

- Node.js (v14 or higher)
- MongoDB Atlas account or local MongoDB instance
- npm or yarn package manager

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Student-project
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   ```

3. **Frontend Setup**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Environment Configuration**
   - Create a `.env` file in the `backend` directory
   - Add your MongoDB connection string:
     ```
     MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/studentdb
     PORT=5000
     ```

## Usage

1. **Start the Backend Server**
   ```bash
   cd backend
   npm start
   ```
   The server will run on http://localhost:5000

2. **Start the Frontend Application**
   ```bash
   cd frontend
   npm start
   ```
   The React app will open in your browser at http://localhost:3000

3. **Using the Application**
   - Add new students using the form
   - View all students in the list below
   - Edit student details by clicking the "Edit" button
   - Delete students by clicking the "Delete" button

## API Endpoints

### Students API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/students` | Get all students |
| GET | `/api/students/:id` | Get single student by ID |
| POST | `/api/students` | Create new student |
| PUT | `/api/students/:id` | Update student by ID |
| DELETE | `/api/students/:id` | Delete student by ID |

### Request/Response Examples

**Create Student (POST /api/students)**
```json
{
  "name": "John Doe",
  "age": 20,
  "course": "Computer Science"
}
```

**Response**
```json
{
  "_id": "60d5ecb74bbb4c001f8b4567",
  "name": "John Doe",
  "age": 20,
  "course": "Computer Science",
  "__v": 0
}
```

## Project Structure

```
Student-project/
├── backend/
│   ├── controller/
│   │   └── student.controller.js
│   ├── models/
│   │   └── Student.model.js
│   ├── routes/
│   │   └── student.route.js
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.js
│   │   ├── App.css
│   │   └── ...
│   ├── package.json
│   ├── package-lock.json
│   └── README.md
└── README.md
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.

## Support

If you encounter any issues or have questions, please open an issue in the repository.
# studentApi
