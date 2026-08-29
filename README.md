# Business Friction Finder 2.0

A comprehensive platform to identify, analyze, and prioritize inefficient business processes that consume employee time and resources.

## 🎯 Project Overview

Business Friction Finder 2.0 helps organizations:
- **Identify** inefficient and repetitive business processes
- **Analyze** problems through multiple factors (frequency, time consumed, employees affected, error risk)
- **Calculate** friction scores and financial impact estimates
- **Detect** duplicate problems using NLP-based similarity detection
- **Recommend** automation solutions based on business impact
- **Visualize** analytics through an interactive dashboard

## 🏗️ Technology Stack

- **Frontend**: React, Redux, Material-UI
- **Backend**: Django, Django REST Framework
- **Analytics & NLP**: Python, scikit-learn, NLTK, spaCy
- **Database**: PostgreSQL
- **Deployment**: Docker, Docker Compose

## 🚀 Quick Start with Docker

```bash
git clone https://github.com/samrudhiprachande-dot/business-friction-finder.git
cd business-friction-finder
docker-compose up --build
```

**Access the application:**
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000/api
- API Docs: http://localhost:8000/api/docs
- Admin Panel: http://localhost:8000/admin

## 📚 Manual Setup

### Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### Database
PostgreSQL 13+ is required. Default credentials are in `docker-compose.yml`:
- Host: localhost
- Database: friction_db
- User: friction_user
- Password: friction_password

## 📁 Project Structure

```
business-friction-finder/
├── README.md
├── docker-compose.yml
├── .gitignore
├── backend/
│   ├── config/                 # Django settings
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── wsgi.py
│   │   └── __init__.py
│   ├── apps/
│   │   ├── core/              # Organizations & Departments
│   │   ├── problems/          # Problem Reports & Clustering
│   │   ├── analytics/         # Friction Scores & Recommendations
│   │   └── users/             # Authentication & User Management
│   ├── manage.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/                   # React Dashboard (to be created)
├── nlp_service/               # Python NLP Service (to be created)
└── docs/                      # Documentation (to be created)
```

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/token/` - Login
- `POST /api/auth/token/refresh/` - Refresh token

### Problems
- `GET /api/problems/` - List all problems
- `POST /api/problems/` - Create new problem
- `GET /api/problems/{id}/` - Get problem details
- `PUT /api/problems/{id}/` - Update problem
- `DELETE /api/problems/{id}/` - Delete problem

### Friction Scores
- `GET /api/friction-scores/` - List friction scores
- `GET /api/friction-scores/summary/` - Get summary statistics

### Recommendations
- `GET /api/recommendations/` - List recommendations
- `GET /api/recommendations/?status=suggested` - Filter by status

### Organizations
- `GET /api/organizations/` - List organizations
- `POST /api/organizations/` - Create organization

## 📊 Key Features

### 1. Problem Reporting
- Employees submit detailed problem reports
- Capture frequency, time consumed, and affected employees
- Automatic categorization

### 2. Friction Score Calculation
Multi-factor analysis calculating:
- Frequency of occurrence
- Time consumed per occurrence
- Number of employees affected
- Error/risk rate
- Business impact multiplier

**Formula**: 
```
Friction Score = (Frequency × Time Consumed × Employees Affected × Error Risk) / Optimization Difficulty
Financial Impact = Friction Score × Average Employee Hourly Rate
```

### 3. NLP-Based Similarity Detection
- Automatic detection of duplicate problems
- Clustering similar issues using TF-IDF and spaCy
- Merge suggestions for redundant reports
- Similarity threshold: 80%

### 4. Analytics Dashboard
- Real-time problem metrics
- Friction score visualization
- Financial impact charts
- Trend analysis
- Automation recommendations ranked by ROI

### 5. Authentication & Authorization
- JWT-based token authentication
- Role-based access control (Employee, Manager, Admin)
- Organization and department management

## 🧪 Testing

### Backend Tests
```bash
cd backend
python manage.py test
```

### Run with Pytest
```bash
pytest
```

## 📈 Development Roadmap

- [x] Phase 1: Backend API Setup
- [ ] Phase 2: Frontend Dashboard
- [ ] Phase 3: NLP Service Integration
- [ ] Phase 4: Advanced Analytics
- [ ] Phase 5: ML-based Recommendations
- [ ] Phase 6: Mobile App
- [ ] Phase 7: Production Deployment

## 🔐 Security

- JWT token-based authentication
- CORS configuration for frontend
- Database credential management via environment variables
- SQL injection protection via ORM
- CSRF protection enabled

## 📝 Environment Variables

Create a `.env` file in the root directory:

```env
DEBUG=False
SECRET_KEY=your-secret-key-change-in-production
DATABASE_URL=postgresql://friction_user:friction_password@db:5432/friction_db
ALLOWED_HOSTS=localhost,127.0.0.1
REACT_APP_API_URL=http://localhost:8000/api
NLP_SERVICE_URL=http://localhost:5000
```

## 🤝 Contributing

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Commit changes: `git commit -m 'Add feature'`
3. Push to branch: `git push origin feature/your-feature`
4. Open a Pull Request

## 📞 Support

For issues and questions, please open a GitHub issue in the repository.

## 📄 License

This project is licensed under the MIT License.

---

**Version**: 2.0  
**Last Updated**: August 2026  
**Status**: Active Development