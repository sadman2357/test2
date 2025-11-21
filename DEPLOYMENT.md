# AgroOx AI Deployment Guide

**Author:** Sadman Sakib  
**Contact:** 01685071811

---

## 🎯 Pre-Deployment Checklist

### Essential Setup (Must Complete)

- [ ] **Generate Synthetic Data**
  ```bash
  cd python-service/data
  python generate_synthetic_data.py
  ```

- [ ] **Train Mock Models** (for local testing)
  ```bash
  cd python-service
  python mock_train_and_export.py
  ```

- [ ] **Configure Environment Variables**
  ```bash
  cp .env.example .env
  # Edit .env with your credentials
  ```

- [ ] **Test Locally**
  ```bash
  npm install
  npm run dev
  # Open http://localhost:8080
  ```

### Optional Production Setup

- [ ] **Upload Production Models to S3**
  - Train models on real cattle datasets
  - Upload to S3 bucket
  - Set S3 credentials in environment

- [ ] **Configure LLM API**
  - Get OpenAI or Hugging Face API key
  - Add to environment variables
  - Test business advisor endpoint

- [ ] **Set Up Authentication**
  - Create Firebase or Supabase project
  - Configure auth credentials
  - Update frontend environment

---

## 🚀 Deployment Options

### Option 1: Local Development (Fastest)

```bash
# Start frontend only
npm run dev

# Or start full stack with Docker
docker-compose up --build
```

**Access:**
- Frontend: http://localhost:8080
- API: http://localhost:8000/docs

---

### Option 2: Vercel (Frontend Only)

**Best for:** Static frontend deployment with serverless backend

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

**Configuration:**
1. Add environment variables in Vercel dashboard
2. Set `VITE_API_URL` to your Python service URL
3. Connect GitHub for auto-deployments

**Cost:** Free tier available

---

### Option 3: Render (Full Stack)

**Best for:** Complete deployment with minimal config

**Steps:**

1. **Create Web Service for Frontend**
   - Connect GitHub repository
   - Build Command: `npm install && npm run build`
   - Start Command: `npm run preview` (or use static site)
   - Environment: Node

2. **Create Web Service for Python API**
   - Connect same repository
   - Build Command: `pip install -r python-service/requirements.txt`
   - Start Command: `cd python-service && uvicorn main:app --host 0.0.0.0 --port $PORT`
   - Environment: Python 3.9

3. **Set Environment Variables** in Render dashboard for both services

4. **Update Frontend URL** to point to Python service URL

**Cost:** Free tier available (with limitations)

---

### Option 4: AWS EC2 (Full Control)

**Best for:** Production with GPU support and scaling

#### Launch EC2 Instance

```bash
# Use Ubuntu 22.04 AMI
# Instance type: t3.medium (CPU) or g4dn.xlarge (GPU)
# Security groups: Allow ports 22, 80, 443, 8080, 8000
```

#### SSH and Setup

```bash
# Connect to instance
ssh -i your-key.pem ubuntu@your-instance-ip

# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Clone repository
git clone <your-repo-url>
cd agroox-ai

# Set up environment
cp .env.example .env
nano .env  # Edit with your credentials

# Start services
docker-compose up -d

# Check logs
docker-compose logs -f
```

#### Configure Nginx Reverse Proxy

```bash
sudo apt install nginx -y

# Create config
sudo nano /etc/nginx/sites-available/agroox
```

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/ {
        proxy_pass http://localhost:8000/;
        proxy_set_header Host $host;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/agroox /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx

# Set up SSL with Let's Encrypt
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d your-domain.com
```

**Cost:** ~$10-50/month depending on instance type

---

### Option 5: Google Cloud Run (Serverless)

**Best for:** Auto-scaling serverless deployment

```bash
# Install gcloud CLI
curl https://sdk.cloud.google.com | bash

# Authenticate
gcloud auth login
gcloud config set project your-project-id

# Build and deploy frontend
gcloud builds submit --tag gcr.io/your-project/frontend .
gcloud run deploy agroox-frontend \
  --image gcr.io/your-project/frontend \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated

# Deploy Python service
cd python-service
gcloud builds submit --tag gcr.io/your-project/python-service .
gcloud run deploy agroox-api \
  --image gcr.io/your-project/python-service \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars DEMO_MODE=true
```

**Cost:** Pay per use (free tier available)

---

## 🔐 Security Best Practices

### Environment Variables

✅ **Never commit secrets to Git**
```bash
# Ensure .env is in .gitignore
echo ".env" >> .gitignore
```

✅ **Use different keys for dev/staging/prod**

✅ **Rotate API keys regularly**

### API Security

✅ **Implement rate limiting**
```python
# Already configured in main.py
MAX_REQUESTS_PER_MINUTE=60
```

✅ **Add authentication for sensitive endpoints**
```python
from fastapi.security import HTTPBearer
security = HTTPBearer()
```

✅ **Enable CORS only for your domains**
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourdomain.com"],  # Not "*"
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)
```

---

## 📊 Monitoring & Logging

### Application Logs

```bash
# View logs
docker-compose logs -f

# Specific service
docker-compose logs -f python-service
```

### Health Checks

```bash
# API health
curl http://localhost:8000/health

# Frontend health
curl http://localhost:8080
```

### Set Up Monitoring (Production)

**Options:**
- **Sentry** for error tracking
- **DataDog** for metrics
- **LogRocket** for session replay
- **CloudWatch** if on AWS

---

## 🔄 CI/CD Pipeline

GitHub Actions workflow is already configured (`.github/workflows/ci-cd.yml`)

**What it does:**
1. Runs linting on push
2. Executes tests
3. Builds Docker images
4. Pushes to GitHub Container Registry
5. (Optional) Triggers deployment

**To enable:**
1. Add deployment secrets to GitHub repository settings
2. Uncomment deployment step in workflow
3. Configure deployment platform credentials

---

## 🎓 Testing Deployment

### Frontend Checklist

- [ ] Landing page loads correctly
- [ ] Language toggle works (EN ↔ বাংলা)
- [ ] Navigation works across all pages
- [ ] Images display properly
- [ ] Responsive on mobile

### Backend Checklist

- [ ] `/health` endpoint returns 200
- [ ] Swagger docs accessible at `/docs`
- [ ] Breed prediction returns mock data
- [ ] Nutrition planner generates plan
- [ ] Business advisor returns advice

### Full Flow Test

1. Navigate to cattle analysis page
2. Upload test image
3. Verify breed prediction appears
4. Check nutrition planner with test data
5. Test business advisor chat
6. View dashboards (farmer & investor)
7. Browse TaaS equipment catalog

---

## 🆘 Troubleshooting

### Frontend Issues

**Build fails:**
```bash
rm -rf node_modules package-lock.json
npm install
npm run build
```

**Images not loading:**
- Check if assets are properly imported as ES6 modules
- Verify images exist in `src/assets/`

### Backend Issues

**Models not loading:**
```bash
# Check if models directory exists
ls python-service/models/

# Run mock training
cd python-service && python mock_train_and_export.py
```

**API connection refused:**
```bash
# Check if service is running
docker-compose ps

# View logs
docker-compose logs python-service
```

### Docker Issues

**Port already in use:**
```bash
# Stop conflicting services
sudo lsof -i :8080
sudo kill -9 <PID>

# Or change port in docker-compose.yml
```

**Out of disk space:**
```bash
# Clean up Docker
docker system prune -a
```

---

## 📞 Support

**Author:** Sadman Sakib  
**Contact:** 01685071811

For deployment assistance or technical questions, reach out directly.

---

## 🎉 Post-Deployment

Once deployed:

1. **Test all features** with real users
2. **Monitor performance** and errors
3. **Collect feedback** for iteration
4. **Update documentation** with deployment URLs
5. **Set up backups** for data and models

**Congratulations! AgroOx AI is now live! 🚀**
