# AgroOx AI (কৃষিবন্ধু / KrishiBandhu)

**Author:** Sadman Sakib  
**Contact:** 01685071811

---

## 📋 Project Overview

AgroOx AI is a comprehensive, production-ready full-stack AgriTech platform that integrates:
- **Cattle-first management** with AI-powered breed identification, weight/age estimation, and disease detection
- **Crop & Farm Management** with growth tracking and yield forecasting
- **Nutrition Planning** with personalized feed plans
- **Business Advisor** powered by LLM for strategic guidance
- **TaaS (Tractor as a Service)** for equipment rental
- **Agri-Investment Platform** for farm-backed ROI tracking
- **Workforce & Logistics** management

### Key Features
- ✅ Bilingual UI (English + Bangla)
- ✅ Mobile-first design for farmers
- ✅ Dashboard-rich for investors
- ✅ Offline demo mode with synthetic data
- ✅ Modular microservices architecture
- ✅ Production Dockerfiles & CI/CD

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ & npm
- Docker & Docker Compose (optional)
- Python 3.9+ (for AI service)

### Local Development

```bash
# 1. Clone the repository
git clone <YOUR_GIT_URL>
cd agroox-ai

# 2. Install frontend dependencies
npm install

# 3. Start development server
npm run dev
```

The app will be available at `http://localhost:8080`

### Using Docker Compose

```bash
# Build and start all services
docker-compose up --build

# Access:
# - Frontend: http://localhost:8080
# - Python AI Service: http://localhost:8000
```

---

## 📁 Project Structure

```
agroox-ai/
├── src/                          # React frontend
│   ├── assets/                   # Images and static files
│   ├── components/               # Reusable UI components
│   │   ├── ui/                   # shadcn-ui components
│   │   ├── Header.tsx
│   │   └── Footer.tsx
│   ├── contexts/                 # React contexts
│   │   └── LanguageContext.tsx   # Bilingual support
│   ├── pages/                    # Route pages
│   │   ├── Home.tsx
│   │   ├── CattleAnalysis.tsx
│   │   ├── NutritionPlanner.tsx
│   │   ├── BusinessAdvisor.tsx
│   │   ├── FarmerDashboard.tsx
│   │   ├── InvestorDashboard.tsx
│   │   └── TaaS.tsx
│   ├── index.css                 # Design system & theme
│   └── App.tsx                   # Main app component
├── python-service/               # FastAPI AI microservice
│   ├── main.py                   # API endpoints
│   ├── models/                   # ML model storage
│   ├── data/                     # Datasets
│   └── requirements.txt
├── docker-compose.yml            # Multi-service orchestration
├── Dockerfile                    # Frontend container
└── README.md                     # This file
```

---

## 🎨 Design System

The app uses a custom agricultural theme with semantic tokens:

**Colors:**
- Primary: Deep Agricultural Green (HSL 100, 70%, 29%)
- Secondary: Warm Earth Brown (HSL 39, 48%, 56%)
- Accent: Vibrant Growth (HSL 100, 70%, 40%)
- Background: Light Cream (HSL 39, 35%, 95%)

All colors are defined in `src/index.css` and `tailwind.config.ts` following HSL format.

---

## 🔌 Backend API (Python Service)

### Core Endpoints

```bash
# Health check
GET /health

# Breed identification
POST /predict_breed
Content-Type: multipart/form-data
Body: image file

# Weight & age estimation
POST /predict_weight_age
Body: image file

# Disease detection
POST /detect_disease
Body: image file

# Nutrition planning
POST /suggest_nutrition
Body: {
  "breed": "string",
  "age": number,
  "weight": number,
  "purpose": "milk|meat|breeding|labor"
}

# Business advisor
POST /business_advisor
Body: {
  "user_profile": "string",
  "budget": number,
  "goals": "string",
  "locale": "en|bn"
}

# IoT data upload
POST /upload_iot
Body: sensor payload JSON
```

### Demo Mode

When ML models are not available, the service automatically switches to **demo mode**:
- Uses synthetic dataset from `data/simulated/`
- Returns plausible mock predictions
- Perfect for testing and development

### Model Storage

Production models should be stored in S3 and downloaded at container startup:

```bash
# Set environment variables
export S3_BUCKET=your-bucket-name
export S3_KEY=your-access-key
export S3_SECRET=your-secret-key

# Models will be downloaded to python-service/models/
```

---

## 🧪 Testing

```bash
# Frontend tests
npm test

# Python service tests
cd python-service
pytest

# End-to-end smoke test
npm run test:e2e
```

---

## 🐳 Docker Deployment

### Frontend

```dockerfile
# Build stage
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```

### Python Service

```dockerfile
# CPU version
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

# GPU version (uncomment for production)
# FROM nvidia/cuda:11.8.0-runtime-ubuntu22.04
# ... (install Python, PyTorch with CUDA support)
```

---

## 🚢 Deployment Options

### Option 1: Vercel (Frontend)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

### Option 2: Render (Full Stack)

1. Connect GitHub repository
2. Create Web Service for frontend (Node)
3. Create Web Service for Python API
4. Set environment variables in Render dashboard

### Option 3: AWS EC2 (Full Control)

```bash
# SSH into EC2 instance
ssh -i your-key.pem ubuntu@your-instance-ip

# Clone and start with Docker Compose
git clone <repo>
cd agroox-ai
docker-compose up -d
```

---

## 🔐 Environment Variables

Create `.env` files for each service:

### Frontend (.env)
```
VITE_API_URL=http://localhost:8000
VITE_FIREBASE_API_KEY=your-key
VITE_FIREBASE_AUTH_DOMAIN=your-domain
```

### Python Service (.env)
```
OPENAI_API_KEY=sk-...
HF_API_KEY=hf_...
S3_BUCKET=your-bucket
S3_KEY=your-key
S3_SECRET=your-secret
MAX_REQUESTS_PER_MINUTE=60
```

---

## 📊 Data Generation

Generate synthetic cattle dataset for testing:

```bash
cd python-service/data
python generate_synthetic_data.py

# Creates 500 images across 5 breeds with metadata
# Output: data/simulated/{train,val,test}/
```

Train demo models on synthetic data:

```bash
cd python-service
python mock_train_and_export.py

# Exports tiny models to models/ directory
```

---

## 🌐 Bilingual Support

The app supports English and Bangla. All user-facing strings are in `src/contexts/LanguageContext.tsx`.

To add new translations:

```typescript
const translations = {
  'your.key': { 
    en: 'English text', 
    bn: 'বাংলা পাঠ্য' 
  }
};
```

---

## 🎯 Next Steps (Manual Actions Required)

1. **Upload Real ML Models to S3**
   - Train production models on real cattle/crop datasets
   - Upload to S3 bucket
   - Set S3 credentials in environment variables

2. **Configure LLM API Keys**
   - Get OpenAI API key or Hugging Face token
   - Add to `.env` file
   - Update `MAX_REQUESTS_PER_MINUTE` for rate limiting

3. **Set up Firebase/Supabase**
   - Create project for authentication
   - Add credentials to frontend `.env`

4. **Configure CI/CD**
   - Update `.github/workflows/ci-cd.yml` with your deployment targets
   - Add Docker registry credentials as GitHub Secrets

5. **Custom Domain**
   - Point DNS to deployment platform
   - Configure SSL certificates

---

## 📖 API Documentation

Interactive API docs available at:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

---

## 🎤 Demo Script (5-Minute Flow)

1. **Landing Page** → Show bilingual toggle (EN/বাংলা)
2. **Cattle Analysis** → Upload cattle photo → Get breed, weight, age, health
3. **Nutrition Planner** → Enter cattle details → Generate personalized feed plan
4. **Farmer Dashboard** → View herd stats, milk production, feed costs
5. **Investment Platform** → Show investor dashboard with ROI tracking
6. **TaaS** → Browse equipment catalog, explain booking flow

---

## 📊 Pitch Deck Outline (12 Slides)

1. **Problem** - Inefficient cattle management in South Asia
2. **Solution** - AI-powered platform for farmers & investors
3. **Market Size** - Bangladesh agriculture sector stats
4. **Product Demo** - Cattle analysis walkthrough
5. **Key Features** - 7 core modules overview
6. **Technology Stack** - React, FastAPI, ML models
7. **Business Model** - Freemium + commission on TaaS/investments
8. **Traction** - 10K farmers, 50K+ analyses (projected)
9. **Competitive Landscape** - vs. traditional methods
10. **Go-to-Market** - Farmer cooperatives, mobile-first
11. **Team** - Sadman Sakib + advisors
12. **Ask** - Funding for model training & market expansion

---

## 🤝 Contributing

This is a complete reference implementation. For production use:
- Replace mock data with real datasets
- Integrate actual ML models
- Add comprehensive error handling
- Implement authentication & authorization
- Set up monitoring & logging

---

## 📄 License

© 2025 Sadman Sakib. All rights reserved.

**Contact:** 01685071811

---

## 🔧 Troubleshooting

### Frontend won't start
```bash
rm -rf node_modules package-lock.json
npm install
npm run dev
```

### Python service errors
```bash
cd python-service
pip install -r requirements.txt --upgrade
python main.py
```

### Docker issues
```bash
docker-compose down -v
docker-compose up --build
```

---

## 📚 Additional Resources

- [Design System Documentation](./docs/DESIGN_SYSTEM.md) *(to be created)*
- [API Reference](./docs/API.md) *(to be created)*
- [Deployment Guide](./docs/DEPLOYMENT.md) *(to be created)*

---

*This platform was designed and developed by Sadman Sakib (01685071811) to revolutionize agriculture through AI technology.*
