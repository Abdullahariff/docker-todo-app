# Docker Todo Application

A simple Todo application built with React frontend and Node.js/Express backend, containerized with Docker.

## Features

- **Frontend (React)**: Clean interface to add, view, and delete todos
- **Backend (Node.js/Express)**: RESTful API with in-memory storage
- **Docker**: Full containerization with docker-compose
- **CORS**: Enabled for cross-origin requests

## Project Structure

```
Docker Todo/
├── frontend/                 # React application
│   ├── src/
│   │   ├── App.js           # Main React component
│   │   ├── index.js         # React entry point
│   │   └── index.css        # Styling
│   ├── public/
│   │   └── index.html       # HTML template
│   ├── package.json         # Frontend dependencies
│   ├── Dockerfile           # Frontend container config
│   └── nginx.conf           # Nginx configuration
├── backend/                  # Node.js/Express API
│   ├── server.js            # Express server
│   ├── package.json         # Backend dependencies
│   └── Dockerfile           # Backend container config
├── docker-compose.yml       # Container orchestration
└── README.md                # This file
```

## Prerequisites

- Docker Desktop installed and running
- Git (optional, for cloning)

## Quick Start

### 1. Build and Run with Docker Compose

```bash
# Build and start all services
docker-compose up --build

# Or run in detached mode (background)
docker-compose up --build -d
```

### 2. Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **Backend Health Check**: http://localhost:5000/health

### 3. Test the Application

1. Open http://localhost:3000 in your browser
2. Add a new todo using the input field and "Add Todo" button
3. View your todos in the list
4. Delete todos using the "Delete" button next to each todo

## API Endpoints

The backend provides the following REST endpoints:

- `GET /todos` - Get all todos
- `POST /todos` - Add a new todo (requires JSON body with `text` field)
- `DELETE /todos/:id` - Delete a todo by ID
- `GET /health` - Health check endpoint

### Example API Usage

```bash
# Get all todos
curl http://localhost:5000/todos

# Add a new todo
curl -X POST http://localhost:5000/todos \
  -H "Content-Type: application/json" \
  -d '{"text": "Learn Docker"}'

# Delete a todo (replace :id with actual ID)
curl -X DELETE http://localhost:5000/todos/1
```

## Docker Commands

### Build and Run

```bash
# Build and start all services
docker-compose up --build

# Start services in background
docker-compose up -d

# View logs
docker-compose logs

# View logs for specific service
docker-compose logs frontend
docker-compose logs backend
```

### Stop and Cleanup

```bash
# Stop all services
docker-compose down

# Stop and remove volumes
docker-compose down -v

# Remove all containers, networks, and images
docker-compose down --rmi all
```

### Development Commands

```bash
# Rebuild specific service
docker-compose build frontend
docker-compose build backend

# Restart specific service
docker-compose restart frontend
docker-compose restart backend
```

## Troubleshooting

### Common Issues

1. **Port already in use**: Make sure ports 3000 and 5000 are not used by other applications
2. **CORS errors**: The backend has CORS enabled, but ensure the frontend is calling the correct API URL
3. **Container won't start**: Check Docker Desktop is running and you have sufficient resources

### Debug Commands

```bash
# Check container status
docker-compose ps

# View detailed logs
docker-compose logs -f

# Execute commands inside container
docker-compose exec backend sh
docker-compose exec frontend sh

# Check network connectivity
docker-compose exec frontend ping backend
```

### Reset Everything

```bash
# Stop all containers
docker-compose down

# Remove all containers, networks, and images
docker-compose down --rmi all --volumes --remove-orphans

# Rebuild from scratch
docker-compose up --build
```

## Development

### Running Locally (without Docker)

If you want to run the application locally for development:

#### Backend
```bash
cd backend
npm install
npm start
```

#### Frontend
```bash
cd frontend
npm install
npm start
```

Note: You'll need to update the API URL in the frontend if running locally.

## Technical Details

- **Frontend**: React 18 with modern hooks (useState, useEffect)
- **Backend**: Node.js with Express and CORS middleware
- **Storage**: In-memory array (data resets on container restart)
- **Container**: Multi-stage Docker builds for optimization
- **Web Server**: Nginx for serving React build files
- **Networking**: Docker bridge network for container communication

## Learning Objectives

This project demonstrates:
- Containerization with Docker
- Multi-container applications with docker-compose
- React frontend development
- Node.js/Express backend development
- RESTful API design
- CORS configuration
- Docker networking
- Production-ready container setup

Perfect for students learning full-stack development with Docker!
