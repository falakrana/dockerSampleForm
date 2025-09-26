# Docker Test App

A simple Node.js web application with MongoDB integration, containerized using Docker. This application provides a user registration system for XYZ University students.

## 🚀 Features

- **User Registration**: Students can sign up with email, username, and password
- **MongoDB Integration**: Stores user data in MongoDB database
- **Docker Support**: Fully containerized application
- **Mongo Express**: Web-based MongoDB admin interface
- **RESTful API**: GET and POST endpoints for user management

## 📋 Prerequisites

- Docker
- Docker Compose

## 🛠️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/falakrana/dockerSampleForm
cd docker-testapp
```

### 2. Start the Application with Docker Compose
```bash
docker-compose -f mongodb.yaml up -d
```

This will start:
- MongoDB database on port 27017
- Mongo Express (database admin interface) on port 8081

### 3. Build and Run the Node.js Application
```bash
# Build the Docker image
docker build -t docker-testapp .

# Run the application
docker run -p 5050:5050 docker-testapp
```

## 🌐 Usage

### Access the Application
- **Main Application**: http://localhost:5050
- **Mongo Express**: http://localhost:8081 (for database management)

### API Endpoints

#### GET /getUsers
Retrieves all registered users from the database.

**Example:**
```bash
curl http://localhost:5050/getUsers
```

#### POST /addUser
Adds a new user to the database.

**Example:**
```bash
curl -X POST http://localhost:5050/addUser \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "email=john@example.com&username=John Doe&password=secret123"
```

### User Registration Form
Visit http://localhost:5050 to access the registration form where students can:
- Enter their email address
- Choose a username
- Set a password
- Submit the form to create an account

## 🗄️ Database Configuration

- **Database Name**: apnacollege-db
- **Collection**: users
- **MongoDB Credentials**:
  - Username: admin
  - Password: qwerty
  - Host: localhost
  - Port: 27017

## 📁 Project Structure

```
docker-testapp/
├── Dockerfile              # Docker configuration for the Node.js app
├── mongodb.yaml            # Docker Compose configuration for MongoDB
├── package.json            # Node.js dependencies and scripts
├── server.js               # Main Express server file
└── public/                 # Static frontend files
    ├── index.html          # User registration form
    └── style.css           # Styling for the form
```

## 🔧 Development

### Running Locally (without Docker)

1. Install dependencies:
```bash
npm install
```

2. Start MongoDB (make sure it's running on localhost:27017 with the credentials above)

3. Run the application:
```bash
npm start
```

### Environment Variables

The application uses the following environment variables:
- `MONGO_DB_USERNAME`: MongoDB username (default: admin)
- `MONGO_DB_PWD`: MongoDB password (default: qwerty)

## 🐳 Docker Commands

### Build the image
```bash
docker build -t docker-testapp .
```

### Run the container
```bash
docker run -p 5050:5050 docker-testapp
```

### Stop all services
```bash
docker-compose -f mongodb.yaml down
```

## 📝 Dependencies

- **express**: ^4.21.2 - Web framework for Node.js
- **mongodb**: ^6.13.0 - MongoDB driver for Node.js

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request
