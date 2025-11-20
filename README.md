# Escrow App - AI-Powered Mortgage Escrow Management

![React](https://img.shields.io/badge/React-19.2.0-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.13+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-009688?logo=fastapi&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-4.1.0+-02569B?logo=lightgbm&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3.0-003B57?logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

**Intelligent mortgage escrow forecasting and management powered by machine learning.**

---

## Overview

Managing mortgage escrow accounts is complex. Property taxes and insurance premiums fluctuate unpredictably, often leading to unexpected shortages or surpluses that impact homeowners' monthly payments. Traditional escrow analysis is reactive, only identifying issues after they occur.

**Escrow App** changes that by providing:
- **Predictive Analytics**: ML-powered 12-month forecasting with 97% accuracy
- **Proactive Management**: Real-time health monitoring and early shortage detection
- **Scenario Planning**: Interactive "what-if" analysis for tax and insurance changes
- **Complete Transparency**: Detailed payment history and balance tracking
- **Economic Context**: Integration with live FRED economic indicators

Built for mortgage servicers and homeowners to make informed decisions about escrow accounts before problems arise.

---

## Features

### Core Capabilities
- **User Authentication** - Secure JWT-based login with bcrypt password hashing
- **Personalized Dashboard** - Real-time escrow balance, health status, and upcoming payments
- **ML Forecasting** - 12-month balance predictions using LightGBM regression model
- **Scenario Analysis** - Interactive sliders to simulate tax/insurance changes and payment adjustments
- **Payment History** - Complete transaction tracking with filtering by date and type
- **Economic Indicators** - Live FRED data integration (Fed Funds Rate, CPI, Unemployment, etc.)
- **Protected Routes** - Role-based access control with authentication context
- **Responsive Design** - Material-UI components optimized for desktop and mobile

### Health Status System
Multi-factor scoring (0-100) considers:
- Current balance vs. minimum required (50% weight)
- 12-month forecast trajectory with ML confidence (30% weight)
- Payment adequacy ratio (20% weight)

Status levels: **Healthy** | **Moderate** | **Warning** | **Critical**

---

## Architecture

```mermaid
graph TB
    User[User Browser] --> Frontend[React Frontend<br/>TypeScript + Material-UI]
    Frontend --> API[FastAPI Backend<br/>Python 3.13]
    API --> Auth[JWT Authentication]
    API --> DB[(SQLite Database<br/>escrow_portal.db)]
    API --> ML[LightGBM Model<br/>v2 Regularized]
    API --> FRED[FRED API<br/>Economic Data]

    DB --> Users[Users & Auth]
    DB --> Loans[Loans & Escrow]
    DB --> Transactions[Payment History]
    DB --> Predictions[ML Results]

    ML --> Features[29 Features<br/>Economic + Temporal]
    ML --> Targets[4 Targets<br/>Balance, Tax, Insurance, Shortage]

    Frontend --> Pages[Dashboard<br/>Forecast<br/>Payment History<br/>Profile]

```

### Component Breakdown

**Frontend (`escrow-app/`)**: React SPA with TypeScript, TanStack Query for data fetching, React Router for navigation, and Material-UI for components. Vite provides fast HMR during development.

**Backend (`escrow-ml-pipeline/api/`)**: FastAPI REST API with auto-generated OpenAPI docs, JWT authentication, and service layers for dashboard, forecasting, and payments.

**ML Pipeline (`escrow-ml-pipeline/`)**: Data processing with pandas/numpy, LightGBM model training with scikit-learn, FRED economic data integration, and automated feature engineering.

**Database**: SQLite with SQLAlchemy ORM. Schema includes Users, Customers, Loans, EscrowAccounts, EscrowTransactions, Predictions, and EconomicIndicators tables.

---

## Tech Stack

### Frontend
- **Framework**: React 19.2.0
- **Build Tool**: Vite 7.2.2
- **Language**: TypeScript 5.9.3
- **UI Library**: Material-UI (MUI) 7.3.5 with Emotion styling
- **State Management**: Zustand 5.0.8
- **Data Fetching**: TanStack React Query 5.90.7
- **HTTP Client**: Axios 1.13.2
- **Routing**: React Router DOM 7.9.6
- **Charts**: Recharts 3.4.1
- **Styling**: TailwindCSS 3.4.16 + Material-UI
- **Schema Validation**: Zod 3.25.76

### Backend
- **Framework**: FastAPI 0.104.0+
- **ASGI Server**: Uvicorn 0.24.0+
- **Language**: Python 3.13+
- **Database ORM**: SQLAlchemy 2.0+
- **Authentication**: JWT tokens (python-jose), bcrypt
- **Data Validation**: Pydantic 2.5.0+
- **Environment**: python-dotenv 1.0.0+

### Machine Learning
- **Model**: LightGBM 4.1.0+ (Multi-Output Regression)
- **Data Processing**: pandas 2.1.0+, numpy 1.24.0+
- **Training**: scikit-learn 1.3.0+ with cross-validation
- **Preprocessing**: StandardScaler, LabelEncoder
- **Economic Data**: fredapi 0.5.0+ (Federal Reserve)

### Database
- **Database**: SQLite (escrow_portal.db)
- **ORM**: SQLAlchemy
- **Migrations**: Alembic (planned)

---

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** 18.0 or higher
- **npm** or **yarn** package manager
- **Python** 3.13 or higher
- **pip** package installer
- **Git** for version control

---

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/lakshmanturlapati/escrow-app.git
cd "Escrow App"
```

### 2. Setup Backend (Python + FastAPI)

```bash
# Navigate to ML pipeline directory
cd escrow-ml-pipeline

# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Initialize database with test users
python -m database.init_db

# Seed economic indicators (optional but recommended)
python -m database.seed_economic_data

# Seed transaction history (optional)
python -m database.seed_transactions

# Start the API server
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

API will be running at: `http://localhost:8000`
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

### 3. Setup Frontend (React + TypeScript)

Open a new terminal window:

```bash
# Navigate to frontend directory
cd escrow-app

# Install dependencies
npm install

# Start development server
npm run dev
```

Frontend will be running at: `http://localhost:5173`

### 4. Login

Use one of the test user accounts:

**Username**: `smartinez` | **Password**: `Sarah2024!Escrow`

See `Docs/test-users.md` for all 4 test accounts with different escrow scenarios.

---

## Project Structure

```
Escrow App/
├── data/                           # Raw data sources
│   ├── fred/                       # FRED economic indicators
│   ├── synthetic/                  # Generated synthetic data
│   └── texas/                      # Texas property tax data
│
├── Docs/                           # Documentation
│   ├── ml-pipeline.md              # ML model documentation
│   ├── test-users.md               # Test account credentials
│   ├── model-comparison-v1-vs-v2.md
│   └── guides/
│       └── freddie-mac-quickstart.md
│
├── escrow-app/                     # React Frontend
│   ├── src/
│   │   ├── components/             # React components
│   │   │   ├── common/             # Shared components (Navigation, Footer, etc.)
│   │   │   ├── dashboard/          # Dashboard-specific components
│   │   │   ├── forecast/           # Forecast page components
│   │   │   └── payments/           # Payment history components
│   │   ├── pages/                  # Route pages
│   │   │   ├── Dashboard.tsx       # Main dashboard
│   │   │   ├── ForecastPage.tsx    # ML forecasting and scenarios
│   │   │   ├── PaymentHistoryPage.tsx
│   │   │   ├── ProfilePage.tsx
│   │   │   ├── LoginPage.tsx
│   │   │   └── NotFoundPage.tsx
│   │   ├── services/               # API service layers
│   │   │   ├── api.ts              # Axios config + interceptors
│   │   │   ├── auth.service.ts
│   │   │   ├── dashboard.service.ts
│   │   │   ├── forecast.service.ts
│   │   │   └── payment.service.ts
│   │   ├── contexts/               # React contexts
│   │   │   └── AuthContext.tsx     # Auth state management
│   │   ├── hooks/                  # Custom React hooks
│   │   ├── lib/                    # Utilities and theme
│   │   │   ├── theme.ts            # Material-UI theme
│   │   │   └── types.ts            # TypeScript interfaces
│   │   └── App.tsx                 # Root component
│   ├── package.json
│   ├── vite.config.ts
│   └── tsconfig.json
│
└── escrow-ml-pipeline/             # Python Backend + ML
    ├── api/                        # FastAPI application
    │   ├── main.py                 # API routes and application
    │   ├── models.py               # Pydantic request/response models
    │   ├── auth.py                 # JWT authentication logic
    │   ├── ml_service.py           # ML prediction service
    │   ├── dashboard_service.py    # Dashboard data aggregation
    │   ├── forecast_service.py     # Scenario forecasting logic
    │   ├── payment_service.py      # Transaction history service
    │   ├── requirements.txt
    │   ├── Dockerfile
    │   └── docker-compose.yml
    │
    ├── database/                   # Database models and seeding
    │   ├── models.py               # SQLAlchemy ORM models
    │   ├── init_db.py              # Database initialization
    │   ├── seed_economic_data.py   # FRED data seeder
    │   └── seed_transactions.py    # Transaction history seeder
    │
    ├── data_processing/            # Data pipeline
    │   ├── pipeline.py             # Main orchestration
    │   ├── load_fred.py            # Economic data loader
    │   ├── load_cad.py             # Property tax data loader
    │   ├── feature_engineering.py  # Feature generation
    │   └── train_lightgbm.py       # Model training script
    │
    ├── models/                     # Trained ML models
    │   ├── lightgbm_model_v2.txt   # LightGBM v2 (current)
    │   └── feature_names.json      # Feature metadata
    │
    ├── escrow_portal.db            # SQLite database (143KB)
    └── requirements.txt
```

---

## Environment Variables

### Backend (.env in `escrow-ml-pipeline/`)

```env
# Database
DATABASE_URL=sqlite:///./escrow_portal.db

# JWT Authentication
SECRET_KEY=your-secret-key-here-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# FRED API (for economic data)
FRED_API_KEY=your-fred-api-key-here

# Model Path
MODEL_PATH=./models/lightgbm_model_v2.txt

# API Configuration
API_HOST=0.0.0.0
API_PORT=8000
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
```

### Frontend (.env in `escrow-app/`)

```env
# API Base URL
VITE_API_URL=http://localhost:8000

# Feature Flags (optional)
VITE_ENABLE_DEBUG=false
```

---

## API Documentation

The FastAPI backend provides auto-generated interactive API documentation.

### Access Documentation

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`
- **OpenAPI JSON**: `http://localhost:8000/openapi.json`

### Authentication Flow

1. **Register** or use test user credentials
2. **POST** `/api/auth/login` with username and password
3. Receive JWT `access_token` in response
4. Include token in subsequent requests:
   ```
   Authorization: Bearer <access_token>
   ```

### Key Endpoints

#### Authentication
- `POST /api/auth/register` - Create new user account
- `POST /api/auth/login` - Login and receive JWT token
- `GET /api/auth/me` - Get current user profile

#### Dashboard
- `GET /api/dashboard` - Get dashboard summary with escrow details
- `GET /api/dashboard/health-status` - Get detailed health calculation

#### Forecasting
- `POST /api/forecast` - Generate 12-month forecast with scenarios
- `GET /api/forecast/confidence` - Get ML confidence levels

#### Payments
- `GET /api/transactions` - List transactions with filters
- `GET /api/transactions/summary` - Get payment summary statistics

#### ML Model
- `GET /api/model-info` - Model metadata and performance metrics
- `POST /api/predict` - Raw ML prediction (advanced users)

---

## Machine Learning Model

### Model Architecture

**Type**: LightGBM Multi-Output Regression v2 (Regularized)

**Targets** (4):
- Escrow balance (12 months ahead)
- Annual property tax amount
- Annual insurance premium
- Predicted shortage amount

**Features** (29):
```
Economic Indicators (9):
- fed_funds_rate, unemployment_rate, cpi, mortgage_30y_rate
- gdp_growth, home_price_index, consumer_sentiment
- building_permits, housing_starts

Loan Features (6):
- current_balance, interest_rate, ltv, dti
- months_since_origination, is_refinance

Escrow Features (5):
- balance, monthly_payment, annual_tax
- annual_insurance, cushion_months

Property Features (4):
- property_value, property_age, zip_code_median_income
- county_tax_rate

Temporal Features (5):
- month, quarter, days_until_tax_due
- days_until_insurance_due, seasonality_factor
```

### Performance Metrics

Based on validation set (20% holdout):

| Metric | Value |
|--------|-------|
| R² Score | 0.9702 |
| Mean Absolute Error (MAE) | $340.77 |
| Root Mean Squared Error (RMSE) | $448.23 |
| Mean Absolute Percentage Error (MAPE) | 4.8% |

**Confidence Levels**:
- High confidence: Prediction within $200 of actual (68% of cases)
- Medium confidence: Prediction within $500 of actual (27% of cases)
- Low confidence: Prediction beyond $500 (5% of cases)

### Retraining the Model

```bash
cd escrow-ml-pipeline

# Step 1: Update economic indicators
python -m data_processing.load_fred

# Step 2: Generate features
python -m data_processing.feature_engineering

# Step 3: Train new model
python -m data_processing.train_lightgbm --version v3 --params config/params.json

# Step 4: Evaluate and compare
python scripts/compare_models.py --baseline v2 --candidate v3

# Step 5: Deploy (if candidate performs better)
cp models/lightgbm_model_v3.txt models/lightgbm_model_v2.txt
```

---

## Database

### Schema Overview

```sql
-- Core Tables
Users                   (id, username, email, password_hash, ...)
Customers               (id, user_id, customer_id, full_name, dob, ...)
Loans                   (id, customer_id, loan_number, loan_type, ...)
EscrowAccounts         (id, loan_id, balance, monthly_payment, ...)

-- Transaction History
EscrowTransactions     (id, loan_id, transaction_date, type, amount, ...)

-- ML Predictions
Predictions            (id, loan_id, prediction_date, target_month, ...)

-- Economic Data
EconomicIndicators     (id, date, fed_funds_rate, unemployment_rate, ...)
```

### Seeding Test Data

```bash
# Seed test users (4 accounts with different scenarios)
python -m database.init_db

# Seed economic indicators (FRED data)
python -m database.seed_economic_data

# Seed transaction history (48 months per user)
python -m database.seed_transactions
```

### Database Inspection

```bash
# SQLite CLI
sqlite3 escrow_portal.db

# View tables
.tables

# View test users
SELECT username, email, account_type FROM users;

# View escrow balances
SELECT loan_number, balance, monthly_payment FROM loans l
JOIN escrow_accounts e ON l.id = e.loan_id;
```

---

## Development

### Running in Development Mode

**Backend with auto-reload**:
```bash
cd escrow-ml-pipeline
source venv/bin/activate
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

**Frontend with HMR**:
```bash
cd escrow-app
npm run dev
```

### Running Tests

**Backend tests** (pytest):
```bash
cd escrow-ml-pipeline
source venv/bin/activate
pytest tests/ -v --cov=api
```

**Frontend tests** (Vitest):
```bash
cd escrow-app
npm run test
```

### Linting and Formatting

**Backend** (Black, Flake8):
```bash
cd escrow-ml-pipeline
black api/ database/ data_processing/
flake8 api/ --max-line-length=100
```

**Frontend** (ESLint, Prettier):
```bash
cd escrow-app
npm run lint
npm run format
```

### Building for Production

**Backend** (Docker):
```bash
cd escrow-ml-pipeline/api
docker build -t escrow-api:latest .
docker run -p 8000:8000 escrow-api:latest
```

**Frontend** (Static build):
```bash
cd escrow-app
npm run build
# Output in dist/ directory
```

---

## Testing

### Test User Accounts

Four test accounts with different escrow scenarios:

| Username | Password | Scenario | Balance | Status |
|----------|----------|----------|---------|--------|
| `smartinez` | `Sarah2024!Escrow` | Healthy - Adequate cushion | $3,240 | Healthy |
| `jwilliams` | `John2024!Test` | Moderate - Below cushion | $1,890 | Moderate |
| `tjohnson` | `Tom2024!Escrow` | Shortage - Insufficient | $850 | Warning |
| `echavez` | `Emma2024!Test` | Critical - Negative trend | $320 | Critical |

**Full details**: See `Docs/test-users.md` for complete loan information, property details, and expected forecasts.

### Verification Steps

1. **Login Test**: Verify JWT token generation and authentication
2. **Dashboard Load**: Check real-time data rendering and health status
3. **Forecast Test**: Adjust scenario sliders, verify ML predictions update
4. **Payment History**: Filter transactions by date and type
5. **API Health**: Visit `/health` endpoint, check model loading status

---

## Troubleshooting

### Common Issues

**1. Backend fails to start: "ModuleNotFoundError"**
```bash
# Ensure virtual environment is activated
source venv/bin/activate  # or venv\Scripts\activate on Windows

# Reinstall dependencies
pip install -r requirements.txt
```

**2. Frontend can't connect to API: "Network Error"**
- Check backend is running on port 8000
- Verify `VITE_API_URL` in frontend `.env` matches backend URL
- Check CORS configuration in `api/main.py`

**3. Database not found: "no such table"**
```bash
# Reinitialize database
python -m database.init_db
```

**4. ML model predictions fail: "Model file not found"**
```bash
# Verify model exists
ls models/lightgbm_model_v2.txt

# If missing, retrain or download from models/ directory
```

**5. Economic indicators missing**
```bash
# Seed FRED data (requires API key)
export FRED_API_KEY=your-key-here
python -m database.seed_economic_data
```

### Debug Mode

**Backend**:
```bash
# Enable verbose logging
LOG_LEVEL=DEBUG uvicorn api.main:app --reload
```

**Frontend**:
```bash
# Enable debug mode
VITE_ENABLE_DEBUG=true npm run dev
```

### Logs Location

- **Backend logs**: stdout/stderr or `logs/api.log` (if configured)
- **Frontend logs**: Browser console (F12 Developer Tools)
- **Database logs**: SQLAlchemy echo mode in `database/models.py`

---

## Contributing

Contributions are welcome! Please follow these guidelines:

1. **Fork the repository** and create a feature branch
2. **Follow the existing code style**:
   - Backend: PEP 8 with Black formatting
   - Frontend: ESLint + Prettier configuration
3. **Write tests** for new features or bug fixes
4. **Update documentation** if changing functionality
5. **Submit a pull request** with clear description of changes

### Code Review Checklist

- [ ] Code follows project style guidelines
- [ ] All tests pass (`npm run test` and `pytest`)
- [ ] Documentation updated for new features
- [ ] No console errors or warnings
- [ ] API endpoints include proper authentication
- [ ] Type safety maintained (TypeScript + Pydantic)

---


## Author & Contact

**Lakshman Turlapati**

- GitHub: [@lakshmanturlapati](https://github.com/lakshmanturlapati)
- Project: [Escrow App Repository](https://github.com/lakshmanturlapati/escrow-app)

For questions, issues, or feature requests, please open an issue on GitHub.

---

**Built with React, FastAPI, and LightGBM | Forecasting the future of mortgage escrow management**
