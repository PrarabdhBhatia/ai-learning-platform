# Docker Deployment Guide

This guide explains how to build and run the AI Learning Platform using Docker for production deployment.

## Prerequisites

- Docker Engine 20.10 or later
- Docker Compose 2.0 or later

## Quick Start

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai-learning-platform
   ```

2. **Build and run with Docker Compose**
   ```bash
   docker-compose up --build
   ```

3. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:4000

## Manual Docker Build

### Build Frontend
```bash
docker build -t ai-learning-platform-frontend .
```

### Build Backend
```bash
docker build -t ai-learning-platform-backend ./node-backend
```

### Run Containers
```bash
# Run backend
docker run -d -p 4000:4000 --name backend ai-learning-platform-backend

# Run frontend
docker run -d -p 3000:3000 --name frontend ai-learning-platform-frontend
```

## Environment Variables

### Frontend (.env)
```env
NODE_ENV=production
NEXT_PUBLIC_API_URL=http://localhost:4000
```

### Backend (.env)
```env
NODE_ENV=production
PORT=4000
```

## Production Deployment

### Using Docker Compose (Recommended)
```bash
# Build and start services
docker-compose up --build -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Health Checks
The services include health checks:
- Frontend: Checks if the web server is responding
- Backend: Checks if the API endpoint is accessible

### Scaling
To scale the backend service:
```bash
docker-compose up --scale api=3
```

## Docker Images

### Frontend Image
- **Base**: Node.js 20 Alpine
- **Port**: 3000
- **Features**: 
  - Multi-stage build for optimization
  - Standalone Next.js output
  - Non-root user for security

### Backend Image
- **Base**: Node.js 20 Alpine
- **Port**: 4000
- **Features**:
  - TypeScript compilation
  - Production dependencies only
  - Non-root user for security

## Troubleshooting

### Common Issues

1. **Port conflicts**: Ensure ports 3000 and 4000 are available
2. **Build failures**: Check if all dependencies are properly installed
3. **Network issues**: Ensure containers can communicate on the same network

### Debugging

```bash
# Check container logs
docker-compose logs <service-name>

# Enter container shell
docker-compose exec <service-name> sh

# Check container status
docker-compose ps
```

### Clean Up

```bash
# Stop and remove containers
docker-compose down

# Remove images
docker-compose down --rmi all

# Remove volumes (if any)
docker-compose down -v
```

## Security Considerations

- Images run as non-root users
- Only production dependencies are included
- Environment variables should be properly secured
- Consider using Docker secrets for sensitive data in production

## Performance Optimization

- Images use Alpine Linux for smaller size
- Multi-stage builds reduce final image size
- Next.js standalone output optimizes the frontend bundle
- Health checks ensure service reliability
