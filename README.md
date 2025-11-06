# DevTinder Backend

Backend server for DevTinder - A developer networking platform built with Node.js, Express, MongoDB, and Socket.IO.

## Features

- User authentication with JWT
- OAuth integration (Google, GitHub)
- Real-time messaging with Socket.IO
- File upload handling with Multer
- User matching system
- Project management
- RESTful API architecture

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (MongoDB Atlas)
- **Authentication**: JWT, Passport.js
- **Real-time**: Socket.IO
- **File Upload**: Multer, Sharp
- **Validation**: Express Validator

## Prerequisites

- Node.js (v14 or higher)
- MongoDB Atlas account
- AWS account (for deployment)

## Local Development

### Installation

```bash
cd backend
npm install
```

### Environment Variables

Create a `.env` file in the backend directory:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=5000
FRONTEND_URL=http://localhost:5173
```

### Running the Application

```bash
# Development mode with auto-reload
npm run dev

# Production mode
npm start
```

### Available Scripts

- `npm start` - Start the production server
- `npm run dev` - Start development server with nodemon
- `npm test` - Run tests
- `npm run lint` - Run ESLint
- `npm run seed` - Seed database with sample data
- `npm run remove-users` - Remove specific users
- `npm run cleanup-duplicates` - Clean up duplicate matches
- `npm run fix-indexes` - Fix database indexes
- `npm run reset-matches` - Reset all matches

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/google` - Google OAuth
- `GET /api/auth/github` - GitHub OAuth

### Users
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile
- `GET /api/users/search` - Search users

### Matches
- `GET /api/matches` - Get user matches
- `POST /api/matches` - Create new match
- `DELETE /api/matches/:id` - Remove match

### Messages
- `GET /api/messages/:userId` - Get messages with user
- `POST /api/messages` - Send message

### Projects
- `GET /api/projects` - Get all projects
- `POST /api/projects` - Create project
- `PUT /api/projects/:id` - Update project
- `DELETE /api/projects/:id` - Delete project

## AWS Deployment Guide

### Option 1: AWS Elastic Beanstalk

#### 1. Install AWS CLI and EB CLI

```bash
# Install AWS CLI
# Download from: https://aws.amazon.com/cli/

# Install EB CLI
pip install awsebcli
```

#### 2. Initialize Elastic Beanstalk

```bash
cd backend
eb init
```

Follow the prompts:
- Select your region
- Choose Node.js platform
- Set up SSH (optional)

#### 3. Create Environment

```bash
eb create devtinder-backend-env
```

#### 4. Configure Environment Variables

```bash
eb setenv MONGODB_URI=your_mongodb_uri JWT_SECRET=your_jwt_secret FRONTEND_URL=your_frontend_url
```

#### 5. Deploy

```bash
eb deploy
```

#### 6. Open Application

```bash
eb open
```

### Option 2: AWS EC2

#### 1. Launch EC2 Instance

- Go to AWS EC2 Console
- Launch a new instance (Ubuntu 22.04 LTS recommended)
- Choose instance type (t2.micro for free tier)
- Configure security group:
  - SSH (port 22)
  - HTTP (port 80)
  - HTTPS (port 443)
  - Custom TCP (port 5000 for Node.js)

#### 2. Connect to Instance

```bash
ssh -i your-key.pem ubuntu@your-ec2-public-ip
```

#### 3. Install Node.js and npm

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install -y npm
```

#### 4. Install PM2 (Process Manager)

```bash
sudo npm install -g pm2
```

#### 5. Clone and Setup Application

```bash
# Clone your repository
git clone your-repo-url
cd backend

# Install dependencies
npm install

# Create .env file
nano .env
# Add your environment variables
```

#### 6. Start Application with PM2

```bash
pm2 start src/index.js --name devtinder-backend
pm2 save
pm2 startup
```

#### 7. Setup Nginx as Reverse Proxy (Optional)

```bash
sudo apt-get install nginx

# Create Nginx configuration
sudo nano /etc/nginx/sites-available/devtinder
```

Add configuration:

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable site:

```bash
sudo ln -s /etc/nginx/sites-available/devtinder /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

### Option 3: AWS ECS (Docker)

#### 1. Create Dockerfile

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 5000

CMD ["npm", "start"]
```

#### 2. Build and Push to ECR

```bash
# Create ECR repository
aws ecr create-repository --repository-name devtinder-backend

# Login to ECR
aws ecr get-login-password --region your-region | docker login --username AWS --password-stdin your-account-id.dkr.ecr.your-region.amazonaws.com

# Build image
docker build -t devtinder-backend .

# Tag image
docker tag devtinder-backend:latest your-account-id.dkr.ecr.your-region.amazonaws.com/devtinder-backend:latest

# Push image
docker push your-account-id.dkr.ecr.your-region.amazonaws.com/devtinder-backend:latest
```

#### 3. Create ECS Task Definition and Service

Use AWS Console or CLI to create ECS cluster, task definition, and service.

## Environment Variables for Production

```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/dbname
JWT_SECRET=your_secure_random_string
PORT=5000
FRONTEND_URL=https://your-frontend-domain.com
NODE_ENV=production
```

## Security Considerations

1. **Environment Variables**: Never commit `.env` file to version control
2. **JWT Secret**: Use a strong, random secret key
3. **CORS**: Update allowed origins in production
4. **MongoDB**: Use MongoDB Atlas with IP whitelist
5. **HTTPS**: Always use SSL/TLS in production
6. **Rate Limiting**: Implement rate limiting for API endpoints
7. **Input Validation**: All inputs are validated using express-validator

## Monitoring and Logs

### PM2 Logs (EC2)

```bash
pm2 logs devtinder-backend
pm2 monit
```

### Elastic Beanstalk Logs

```bash
eb logs
```

### CloudWatch (AWS)

Configure CloudWatch for monitoring and alerting in AWS Console.

## Troubleshooting

### Port Already in Use

```bash
# Find process using port 5000
lsof -i :5000
# Kill the process
kill -9 <PID>
```

### MongoDB Connection Issues

- Check MongoDB Atlas IP whitelist
- Verify connection string format
- Ensure network access is configured

### File Upload Issues

- Verify `uploads` directory exists and has write permissions
- Check file size limits in Multer configuration

## Support

For issues and questions, please open an issue in the repository.

## License

ISC
