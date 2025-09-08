# Full-Stack CRUD App

A beautiful full-stack CRUD application with React frontend, Node.js backend, and MongoDB database.

## Project Structure
```
crud-app/
├── frontend/          # React + TailwindCSS
│   ├── .env          # Frontend environment variables
│   └── Dockerfile    # Frontend container
├── backend/           # Node.js + Express
│   ├── .env          # Backend environment variables
│   └── Dockerfile    # Backend container
└── README.md
```

## Features
- ✅ React frontend with TailwindCSS styling
- ✅ Complete CRUD operations (Create, Read, Update, Delete)
- ✅ Node.js/Express REST API
- ✅ MongoDB database integration
- ✅ Docker containerization with separate env files
- ✅ Individual container deployment

## Ubuntu EC2 Deployment

### 1. Install Docker on Ubuntu EC2

```bash
# Update system
sudo apt update

# Install Docker
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER

# Logout and login again, then verify
docker --version
```

### 2. Upload Project Files

Upload your project to EC2 instance:
```bash
# Using SCP (from local machine)
scp -r crud-app ubuntu@<EC2-IP>:~/

# Or clone from repository
git clone <your-repo-url>
cd crud-app
```

### 3. Update Environment Files for Production

**Backend .env:**
```bash
# Update backend/.env for production
DB_HOST=mongodb
DB_USER=admin
DB_PASS=password123
DB_NAME=crudapp
PORT=4000
```

**Frontend .env:**
```bash
# Update frontend/.env for production
REACT_APP_API_URL=http://<EC2-IP>:4000
```

### 4. Build Docker Images

```bash
# Build backend image
cd backend
docker build -t crud-backend .

# Build frontend image
cd ../frontend
docker build -t crud-frontend .

cd ..
```

### 5. Create Docker Network

```bash
docker network create crud-network
```

### 6. Run Containers Separately with Env Files

**Start MongoDB:**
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

**Start Backend with env file:**
```bash
docker run -d \
  --name backend \
  --network crud-network \
  -p 4000:4000 \
  --env-file backend/.env \
  -e DB_HOST=mongodb \
  crud-backend
```

**Start Frontend with env file:**
```bash
docker run -d \
  --name frontend \
  --network crud-network \
  -p 3000:3000 \
  --env-file frontend/.env \
  crud-frontend
```

## API Testing

### Browser Testing
Visit these URLs in your browser:
- `http://<EC2-IP>:4000/api/items` - Get all items

### cURL Testing

**Get all items:**
```bash
curl http://<EC2-IP>:4000/api/items
```

**Add new item:**
```bash
curl -X POST http://<EC2-IP>:4000/api/items \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Item","description":"Test Description"}'
```

**Update item:**
```bash
curl -X PUT http://<EC2-IP>:4000/api/items/<ITEM_ID> \
  -H "Content-Type: application/json" \
  -d '{"name":"Updated Item","description":"Updated Description"}'
```

**Delete item:**
```bash
curl -X DELETE http://<EC2-IP>:4000/api/items/<ITEM_ID>
```

### Postman Testing

1. **GET** `http://<EC2-IP>:4000/api/items`
2. **POST** `http://<EC2-IP>:4000/api/items`
   - Body: `{"name":"Test","description":"Test Description"}`
3. **PUT** `http://<EC2-IP>:4000/api/items/<id>`
   - Body: `{"name":"Updated","description":"Updated Description"}`
4. **DELETE** `http://<EC2-IP>:4000/api/items/<id>`

## Access Points

- **Frontend UI:** `http://<EC2-IP>:3000`
- **Backend API:** `http://<EC2-IP>:4000/api/items`
- **MongoDB:** `<EC2-IP>:27017` (if needed)

## Security Groups (AWS EC2)

Ensure your EC2 security group allows:
- Port 22 (SSH)
- Port 3000 (Frontend)
- Port 4000 (Backend)
- Port 27017 (MongoDB - optional, for external access)

## Troubleshooting

**Check container logs:**
```bash
docker logs mongodb
docker logs backend
docker logs frontend
```

**Check container status:**
```bash
docker ps -a
```

**Restart containers:**
```bash
docker restart mongodb backend frontend
```

**Clean up:**
```bash
docker stop mongodb backend frontend
docker rm mongodb backend frontend
docker network rm crud-network
```