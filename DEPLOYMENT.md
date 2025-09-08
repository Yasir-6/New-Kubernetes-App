# Separate Container Deployment Guide

## Environment Files Setup

### Backend .env
```bash
DB_HOST=mongodb
DB_USER=admin
DB_PASS=password123
DB_NAME=crudapp
PORT=4000
```

### Frontend .env
```bash
REACT_APP_API_URL=http://<EC2-IP>:4000
```

## Ubuntu EC2 Deployment Commands

### 1. Build Images
```bash
# Backend
cd backend
docker build -t crud-backend .

# Frontend  
cd ../frontend
docker build -t crud-frontend .
```

### 2. Create Network
```bash
docker network create crud-network
```

### 3. Run Containers with --env-file

**MongoDB:**
```bash
docker run -d \
  --name mongodb \
  --network crud-network \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password123 \
  -e MONGO_INITDB_DATABASE=crudapp \
  mongo:7
```

**Backend:**
```bash
docker run -d \
  --name backend \
  --network crud-network \
  -p 4000:4000 \
  --env-file backend/.env \
  -e DB_HOST=mongodb \
  crud-backend
```

**Frontend:**
```bash
docker run -d \
  --name frontend \
  --network crud-network \
  -p 3000:3000 \
  --env-file frontend/.env \
  crud-frontend
```

## Access Points
- Frontend: http://<EC2-IP>:3000
- Backend API: http://<EC2-IP>:4000/api/items

## Container Management
```bash
# Check status
docker ps

# View logs
docker logs backend
docker logs frontend
docker logs mongodb

# Stop containers
docker stop frontend backend mongodb

# Remove containers
docker rm frontend backend mongodb
```