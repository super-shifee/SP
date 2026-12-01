# Shiferaw - Web Design & Development Course Website

A modern, responsive website for a web design and development course platform with a full-stack backend using Node.js, Express, and MongoDB.

## Features

- **Frontend**: Responsive HTML/CSS/JavaScript website
- **Backend**: Node.js with Express.js
- **Database**: MongoDB for data storage
- **Authentication**: JWT-based user authentication
- **API Endpoints**: RESTful API for login, registration, contact forms, and search

## Project Structure

```
SPR/
├── Index.html          # Home page
├── about.html          # About page
├── services.html       # Services page
├── design.html         # Design portfolio page
├── contact.html        # Contact page
├── style.css           # Main stylesheet
├── script.js           # Frontend JavaScript
├── server.js           # Express server
├── package.json        # Node.js dependencies
├── .env.example        # Environment variables template
├── models/             # MongoDB models
│   ├── User.js         # User model
│   └── Contact.js      # Contact model
└── routes/             # API routes
    ├── auth.js         # Authentication routes
    ├── contact.js      # Contact form routes
    └── search.js       # Search routes
```

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas account)
- npm (comes with Node.js)

## Installation

1. **Clone or download this repository**

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   - Copy `.env.example` to `.env`
   - Update the MongoDB connection string:
     ```env
     MONGODB_URI=mongodb://localhost:27017/shiferaw
     ```
     Or for MongoDB Atlas:
     ```env
     MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/shiferaw
     ```

4. **Start MongoDB:**
   - If using local MongoDB, make sure MongoDB service is running
   - For MongoDB Atlas, no local installation needed

5. **Start the server:**
   ```bash
   npm start
   ```
   Or for development with auto-reload:
   ```bash
   npm run dev
   ```

6. **Open your browser:**
   - Navigate to `http://localhost:3000`

## API Endpoints

### Authentication

- **POST** `/api/auth/register` - Register a new user
  ```json
  {
    "email": "user@example.com",
    "password": "password123",
    "name": "John Doe"
  }
  ```

- **POST** `/api/auth/login` - Login user
  ```json
  {
    "email": "user@example.com",
    "password": "password123"
  }
  ```

- **GET** `/api/auth/verify` - Verify JWT token (requires Authorization header)

### Contact

- **POST** `/api/contact/submit` - Submit contact form
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "123-456-7890",
    "message": "Hello, I'm interested in your courses."
  }
  ```

- **GET** `/api/contact/messages` - Get all contact messages (admin)

- **GET** `/api/contact/messages/:id` - Get specific message by ID

### Search

- **POST** `/api/search/query` - Perform search
  ```json
  {
    "query": "web development"
  }
  ```

## MongoDB Setup

### Local MongoDB

1. Install MongoDB from [mongodb.com](https://www.mongodb.com/try/download/community)
2. Start MongoDB service
3. Use connection string: `mongodb://localhost:27017/shiferaw`

### MongoDB Atlas (Cloud)

1. Create a free account at [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Get your connection string
4. Update `.env` with your Atlas connection string

## Environment Variables

Create a `.env` file in the root directory:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/shiferaw
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
```

## Usage

1. **Start the backend server:**
   ```bash
   npm start
   ```

2. **Open the website:**
   - The server serves the HTML files automatically
   - Visit `http://localhost:3000`

3. **Test the features:**
   - Register/Login: Use the login form on the home page
   - Contact Form: Submit messages through the contact page
   - Search: Use the search bar in the navigation

## Technologies Used

### Frontend
- HTML5
- CSS3 (Flexbox, Grid)
- Vanilla JavaScript
- Ionicons

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing
- CORS for cross-origin requests

## Development

- **Development mode with auto-reload:**
  ```bash
  npm run dev
  ```
  (Requires nodemon to be installed globally or as dev dependency)

## Security Notes

- Change `JWT_SECRET` in production
- Use environment variables for sensitive data
- Implement rate limiting for production
- Add input validation and sanitization
- Use HTTPS in production

## Troubleshooting

### MongoDB Connection Issues

- Ensure MongoDB is running (if using local)
- Check connection string in `.env`
- Verify network access (for Atlas)

### Port Already in Use

- Change `PORT` in `.env` file
- Or kill the process using port 3000

### CORS Errors

- CORS is enabled for all origins (development)
- Restrict in production

## Future Enhancements

- User dashboard
- Course enrollment system
- Payment integration
- Email notifications
- Admin panel
- File uploads
- Advanced search functionality

## License

This project is open source and available for educational purposes.

## Support

For issues or questions, please check the API documentation or contact support.

---

**Note**: This is a full-stack application. Make sure both the backend server and MongoDB are running for full functionality.
