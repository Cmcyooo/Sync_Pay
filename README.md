# Advanced Expense Tracker

A full-stack expense management application with real-time synchronization, intelligent categorization, and comprehensive financial analytics. Built with Flask + SQLAlchemy backend and React + Tailwind CSS frontend.

## 🎯 Overview

The Advanced Expense Tracker is a production-ready expense management system designed for individuals and teams to track, analyze, and manage their spending with precision. It combines a robust backend architecture with an intuitive, responsive frontend to provide seamless expense tracking and financial insights.

**Tech Stack:** Flask | SQLAlchemy | React | Tailwind CSS | Python | JavaScript  
**Architecture:** 16 modular Python backend files | Clean separation of concerns | RESTful API design

---

## ✨ Core Features

### 💰 Expense Management
- **Create, Read, Update, Delete** expenses with full CRUD operations
- **Smart Categorization** — Pre-defined and custom expense categories
- **Multiple Payment Methods** — Card, UPI, Cash, Bank Transfer tracking
- **Receipt Attachment** — Store and link receipts to expenses
- **Expense Tagging** — Flexible tagging for better organization

### 📊 Analytics & Insights
- **Expense Dashboard** — Real-time spending overview
- **Category Breakdown** — Visual pie charts and bar graphs
- **Monthly/Yearly Trends** — Track spending patterns over time
- **Budget Vs Actual** — Monitor budget adherence
- **Export Reports** — Generate PDF/CSV expense reports

### 👥 Multi-User & Collaboration
- **User Authentication** — Secure registration and login
- **Shared Expense Groups** — Create groups for shared expenses
- **Real-Time Sync** — All users see updates instantly
- **Settlement Tracking** — Automatic calculation of who owes whom
- **Activity Logs** — Track all changes with timestamps

### 🎨 User Experience
- **Responsive Design** — Works seamlessly on desktop, tablet, mobile
- **Dark/Light Mode** — Theme switching for preference
- **Search & Filter** — Find expenses by date, category, amount
- **Bulk Operations** — Select and process multiple expenses
- **Intuitive Navigation** — Clean, modern UI with Tailwind CSS

---

## 🏗️ Architecture

### Backend (Flask + SQLAlchemy)

**Modular Structure (16 Python Files):**

```
backend/app/
├── __init__.py              # Flask app factory & configuration
├── models.py                # SQLAlchemy ORM models (User, Expense, Category, Group)
├── schemas.py               # Request/response validation (Marshmallow)
├── auth.py                  # Authentication & JWT token logic
├── auth_routes.py           # /api/auth endpoints (register, login, logout)
├── expense_routes.py        # /api/expenses endpoints (CRUD)
├── category_routes.py       # /api/categories endpoints
├── group_routes.py          # /api/groups endpoints (shared expenses)
├── analytics.py             # Analytics & reporting logic
├── analytics_routes.py      # /api/analytics endpoints
├── utils.py                 # Helper functions (date formatting, calculations)
├── validators.py            # Custom validation logic
├── decorators.py            # Custom decorators (@login_required, @admin_only)
├── errors.py                # Custom exception classes
├── config.py                # Environment & app configuration
└── constants.py             # App-wide constants (categories, currencies)
```

**Design Principles:**
- ✅ Single Responsibility Principle — Each file handles one concern
- ✅ DRY Code — Reusable utilities and validators
- ✅ Error Handling — Custom exceptions with meaningful error responses
- ✅ Data Validation — Both schema-level (Marshmallow) and business-logic validation
- ✅ Security — JWT authentication, password hashing, CORS protection

### Frontend (React + Tailwind CSS)

```
frontend/src/
├── components/
│   ├── Navbar.jsx           # Navigation bar
│   ├── Sidebar.jsx          # Side navigation menu
│   ├── ExpenseForm.jsx      # Add/edit expense form
│   ├── ExpenseList.jsx      # List view with filtering
│   ├── ExpenseCard.jsx      # Individual expense display
│   ├── CategoryFilter.jsx   # Category filtering component
│   ├── Dashboard.jsx        # Analytics dashboard
│   ├── GroupCard.jsx        # Group expense card
│   └── ... (more components)
│
├── pages/
│   ├── HomePage.jsx         # Landing page
│   ├── DashboardPage.jsx    # Main dashboard
│   ├── ExpensesPage.jsx     # Expenses list & management
│   ├── AnalyticsPage.jsx    # Analytics & reports
│   ├── GroupsPage.jsx       # Shared expense groups
│   ├── SettingsPage.jsx     # User settings
│   └── LoginPage.jsx        # Authentication page
│
├── hooks/
│   ├── useAuth.js           # Authentication hook
│   ├── useExpenses.js       # Expense data hook
│   ├── useFetch.js          # Generic fetch hook
│   └── useTheme.js          # Theme management hook
│
├── services/
│   ├── api.js               # Axios instance with interceptors
│   ├── authService.js       # Auth API calls
│   ├── expenseService.js    # Expense API calls
│   ├── analyticsService.js  # Analytics API calls
│   └── groupService.js      # Group API calls
│
├── styles/
│   ├── globals.css          # Global styles
│   ├── variables.css        # CSS custom properties
│   └── tailwind.config.js   # Tailwind configuration
│
├── utils/
│   ├── formatters.js        # Date/currency formatting
│   ├── validators.js        # Client-side validation
│   └── helpers.js           # Utility functions
│
├── App.jsx                  # Root component
└── index.js                 # React entry point
```

---

## 📚 Database Schema

### Core Models

**User**
```
- id (Primary Key)
- username (Unique)
- email (Unique)
- password_hash
- created_at
- updated_at
- theme_preference (light/dark)
```

**Expense**
```
- id (Primary Key)
- user_id (Foreign Key → User)
- category_id (Foreign Key → Category)
- amount (Decimal)
- description
- date
- payment_method (enum: card, upi, cash, bank_transfer)
- receipt_url (nullable)
- tags (JSON array)
- created_at
- updated_at
```

**Category**
```
- id (Primary Key)
- user_id (Foreign Key → User)
- name (string)
- icon (string)
- color (hex code)
- is_custom (boolean)
- created_at
```

**Group** (for shared expenses)
```
- id (Primary Key)
- creator_id (Foreign Key → User)
- name
- description
- members (array of user_ids)
- created_at
```

---

## 🚀 Getting Started

### Prerequisites
```
Python 3.8+
Node.js 14+
Git
SQLite or PostgreSQL
```

### Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit .env with your settings (database URL, JWT secret, etc.)

# Initialize database
python -c "from app import create_app; app = create_app(); app.app_context().push(); from app import db; db.create_all()"

# Run development server
python run.py
# Server runs on http://localhost:5000
```

### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Configure API endpoint
# Update src/services/api.js with backend URL (default: http://localhost:5000)

# Start development server
npm start
# App opens on http://localhost:3000
```

---

## 📡 API Reference

### Authentication Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/register` | Register new user |
| `POST` | `/api/auth/login` | User login (returns JWT) |
| `POST` | `/api/auth/logout` | User logout |
| `GET` | `/api/auth/profile` | Get current user profile |
| `PUT` | `/api/auth/profile` | Update user profile |

### Expense Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/expenses` | Get all expenses (with filters) |
| `POST` | `/api/expenses` | Create new expense |
| `GET` | `/api/expenses/<id>` | Get expense details |
| `PUT` | `/api/expenses/<id>` | Update expense |
| `DELETE` | `/api/expenses/<id>` | Delete expense |
| `GET` | `/api/expenses/stats/summary` | Get expense summary |

### Category Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/categories` | Get all categories |
| `POST` | `/api/categories` | Create custom category |
| `DELETE` | `/api/categories/<id>` | Delete category |

### Analytics Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/analytics/monthly` | Monthly spending breakdown |
| `GET` | `/api/analytics/by-category` | Spending by category |
| `GET` | `/api/analytics/trends` | Spending trends (12 months) |
| `GET` | `/api/analytics/budget` | Budget vs actual spending |
| `POST` | `/api/analytics/export` | Export report (PDF/CSV) |

### Group Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/groups` | Get all groups |
| `POST` | `/api/groups` | Create new group |
| `GET` | `/api/groups/<id>` | Get group details & members |
| `PUT` | `/api/groups/<id>` | Update group |
| `POST` | `/api/groups/<id>/add-member` | Add member to group |
| `POST` | `/api/groups/<id>/settle` | Calculate & settle balances |

---

## 🔐 Security Features

- ✅ **JWT Authentication** — Secure token-based authentication
- ✅ **Password Hashing** — Bcrypt for secure password storage
- ✅ **CORS Protection** — Whitelist allowed origins
- ✅ **Input Validation** — Marshmallow schemas + custom validators
- ✅ **Rate Limiting** — Prevent API abuse
- ✅ **SQL Injection Prevention** — SQLAlchemy parameterized queries
- ✅ **HTTPS Ready** — Configure SSL/TLS in production

---

## 📊 Development & Version Control

### Git Workflow

This project was built iteratively with meaningful commits tracking development milestones:

```bash
# Example commit history
commit a1b2c3d: "feat: Initialize Flask app and database models"
commit d4e5f6g: "feat: Implement user authentication with JWT"
commit h7i8j9k: "feat: Add expense CRUD endpoints"
commit k0l1m2n: "feat: Implement category filtering logic"
commit n3o4p5q: "feat: Build expense analytics module"
commit q6r7s8t: "feat: Create React components for dashboard"
commit t9u0v1w: "feat: Integrate frontend with backend API"
commit w2x3y4z: "feat: Add real-time sync for shared expenses"
commit z5a6b7c: "feat: Implement expense export (PDF/CSV)"
commit c8d9e0f: "test: Add unit tests for analytics module"
commit f1g2h3i: "docs: Update API documentation"
commit i4j5k6l: "refactor: Optimize database queries"
```

**Best Practices Applied:**
- ✅ Feature branches for new functionality
- ✅ Descriptive commit messages (conventional commits)
- ✅ Regular commits tracking progress
- ✅ Clean git history

---

## 🧪 Testing

```bash
# Backend tests
cd backend
pytest tests/

# Frontend tests
cd frontend
npm test

# Coverage reports
pytest --cov=app tests/
```

### Test Directories
```
backend/tests/
├── test_auth.py          # Authentication tests
├── test_expenses.py      # Expense CRUD tests
├── test_categories.py    # Category management tests
├── test_analytics.py     # Analytics logic tests
└── test_utils.py         # Utility function tests
```

---

## 📈 Performance Optimizations

- ✅ **Database Indexing** — Indexed frequently queried fields
- ✅ **Query Optimization** — Eager loading with SQLAlchemy relationships
- ✅ **Frontend Memoization** — React.memo for expensive components
- ✅ **API Caching** — Cache analytics data with TTL
- ✅ **Pagination** — Large result sets paginated for performance
- ✅ **Lazy Loading** — Components load on demand

---

## 🚢 Deployment

### Backend (Heroku/Railway/Render)
```bash
# Create Procfile
echo "web: gunicorn run:app" > Procfile

# Deploy
git push heroku main
```

### Frontend (Vercel/Netlify)
```bash
# Build production bundle
cd frontend
npm run build

# Deploy to Vercel
vercel --prod
```

---

## 🎓 Learning Outcomes & Skills Demonstrated

### Backend Development
- Flask framework & application factory pattern
- SQLAlchemy ORM & database design
- RESTful API design principles
- JWT authentication & security
- Error handling & custom exceptions
- Modular code architecture
- Data validation & serialization

### Frontend Development
- React hooks & functional components
- Component composition & reusability
- State management with Context API
- Form handling & validation
- API integration with Axios
- Tailwind CSS for responsive design
- Theme implementation (dark/light mode)

### Full-Stack Concepts
- Client-server communication
- Database-to-UI data flow
- Authentication & authorization
- Real-time data synchronization
- Deployment & DevOps basics
- Version control & Git workflow

### Software Engineering
- Clean code principles
- DRY (Don't Repeat Yourself)
- SOLID principles
- Testing & test-driven development
- Documentation
- Performance optimization

---

## 📦 Dependencies

### Backend
```
Flask==2.3.0
Flask-SQLAlchemy==3.0.0
Flask-Marshmallow==0.15.0
Flask-JWT-Extended==4.4.0
python-dotenv==1.0.0
gunicorn==20.1.0
pytest==7.0.0
```

### Frontend
```
react==18.2.0
axios==1.3.0
react-router-dom==6.8.0
tailwindcss==3.2.0
chart.js==3.9.0
date-fns==2.29.0
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes with clear messages (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

Licensed under the MIT License — see [LICENSE](LICENSE) file for details.

---

## 🙋 Support

- 📧 Email: your.email@example.com
- 🐛 Report bugs: [GitHub Issues](https://github.com/yourusername/advanced-expense-tracker/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/yourusername/advanced-expense-tracker/discussions)

---

## 🔗 Links

- 🌐 Live Demo: [https://advanced-expense-tracker.vercel.app](https://advanced-expense-tracker.vercel.app)
- 📖 API Docs: [/api/docs](http://localhost:5000/api/docs)
- 📘 Blog Post: [Building an Advanced Expense Tracker](https://yourblog.com)

---

**Made with ❤️ as a portfolio project showcasing full-stack development skills.**

*Last Updated: 2026-06-23*
