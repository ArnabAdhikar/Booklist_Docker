# Booklist - Docker Setup

This project is dockerized using Docker Compose for easy development and deployment.

## Prerequisites

- Docker
- Docker Compose

## Running the Application

### Using Docker Compose (Recommended)

1. **Start the application:**
   ```bash
   docker-compose up
   ```

2. **Access the application:**
   Open your browser and go to `http://localhost`

3. **Stop the application:**
   ```bash
   docker-compose down
   ```

### Build without starting
```bash
docker-compose build
```

### View logs
```bash
docker-compose logs -f web
```

### Rebuild and start fresh
```bash
docker-compose up --build
```

## Project Structure

- `index.html` - Main HTML file
- `style.css` - Styling
- `app.js` - Application logic
- `docker-compose.yml` - Docker Compose configuration
- `Dockerfile` - Docker image definition
- `nginx.conf` - Nginx web server configuration

## Features

- Static file serving with Nginx
- Container auto-restart on failure
- Development-friendly volume mounting
- Book list application with localStorage persistence

## Development Notes

- Your data is stored in the browser's localStorage, so it persists per browser/device
- The application runs entirely client-side within the container
- No backend server required for basic functionality

## Future Enhancements

To add a backend API service (e.g., Node.js/Express), you can:
1. Add another service in `docker-compose.yml`
2. Create a backend application directory
3. Configure networking between services
