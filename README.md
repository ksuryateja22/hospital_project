# 🏥 Hospital Management System

A full-stack Hospital Management System built with Spring Boot (Backend) and React (Frontend), deployed using Docker Compose following CI/CD best practices.

## 🏗️ Architecture

- **Backend**: Spring Boot 3.4.10 with Java 21
- **Frontend**: React with Vite
- **Database**: MySQL 8.0
- **Containerization**: Docker & Docker Compose
- **Authentication**: JWT (JSON Web Tokens)
- **Security**: Spring Security with BCrypt password encoding

## 📋 Features

### Backend API Endpoints
- `POST /auth/signup` - User registration
- `POST /auth/login` - User authentication
- JWT-based authentication
- MySQL database integration
- CORS enabled for frontend communication

### Frontend Features
- User Login/Signup pages
- Dashboard with hospital modules
- Responsive design
- API integration with backend

## 🚀 Quick Start

### Prerequisites
- Docker and Docker Compose installed
- Git (for cloning the repository)

### Deployment Options

#### Option 1: Using PowerShell Script (Windows)
```powershell
.\deploy.ps1
```

#### Option 2: Using Bash Script (Linux/Mac)
```bash
chmod +x deploy.sh
./deploy.sh
```

#### Option 3: Manual Docker Compose
```bash
# Build and start all services
docker-compose up --build -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## 🌐 Service URLs

After successful deployment:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8081
- **MySQL Database**: localhost:3306

## 🧪 Testing the API

### User Registration
```bash
curl -X POST http://localhost:8081/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "password123"
  }'
```

### User Login
```bash
curl -X POST http://localhost:8081/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "password": "password123"
  }'
```

## 📁 Project Structure

```
hospital-project/
├── hospital-backend/          # Spring Boot Backend
│   ├── src/main/java/        # Java source code
│   ├── src/main/resources/   # Configuration files
│   ├── Dockerfile           # Backend container config
│   └── init.sql            # Database initialization
├── hospital-frontend/        # React Frontend
│   ├── src/                # React source code
│   ├── Dockerfile          # Frontend container config
│   └── nginx.conf          # Nginx configuration
├── docker-compose.yml       # Multi-container orchestration
├── deploy.ps1              # Windows deployment script
├── deploy.sh               # Linux/Mac deployment script
└── README.md               # This file
```

## 🔧 Development

### Backend Development
```bash
cd hospital-backend
./mvnw spring-boot:run
```

### Frontend Development
```bash
cd hospital-frontend
npm install
npm run dev
```

## 🐳 Docker Services

### MySQL Database
- **Image**: mysql:8.0
- **Port**: 3306
- **Database**: hospital
- **Credentials**: root/rootpassword

### Spring Boot Backend
- **Port**: 8081
- **Health Check**: http://localhost:8081/actuator/health
- **Profile**: docker (uses application-docker.properties)

### React Frontend
- **Port**: 5173
- **Nginx**: Serves static files and proxies API requests

## 🔒 Security Features

- JWT-based authentication
- BCrypt password hashing
- CORS configuration
- Spring Security integration
- SQL injection prevention (JPA)

## 📊 Monitoring & Health Checks

All services include health checks:
- MySQL: `mysqladmin ping`
- Backend: HTTP health endpoint
- Frontend: Nginx status

## 🛠️ Troubleshooting

### Common Issues

1. **Port conflicts**: Ensure ports 3306, 5173, and 8081 are available
2. **Docker not running**: Start Docker Desktop
3. **Database connection issues**: Wait for MySQL to fully initialize
4. **Frontend not loading**: Check if backend is running first

### Useful Commands

```bash
# View all container logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f mysql

# Restart a specific service
docker-compose restart backend

# Check container status
docker-compose ps

# Access MySQL container
docker-compose exec mysql mysql -u root -p

# Rebuild specific service
docker-compose up --build backend
```

## 🔄 CI/CD Best Practices Implemented

1. **Multi-stage Docker builds** for optimized image sizes
2. **Health checks** for all services
3. **Environment-specific configurations**
4. **Automated deployment scripts**
5. **Container orchestration** with Docker Compose
6. **Database initialization** with SQL scripts
7. **Network isolation** between services
8. **Volume persistence** for database data

## 📝 Environment Variables

### Backend
- `SPRING_PROFILES_ACTIVE`: docker
- `SPRING_DATASOURCE_URL`: jdbc:mysql://mysql:3306/hospital
- `SPRING_DATASOURCE_USERNAME`: root
- `SPRING_DATASOURCE_PASSWORD`: rootpassword

### Frontend
- `REACT_APP_API_URL`: http://localhost:8081

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with Docker Compose
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For issues and questions:
1. Check the troubleshooting section
2. Review Docker Compose logs
3. Ensure all prerequisites are met
4. Create an issue in the repository
