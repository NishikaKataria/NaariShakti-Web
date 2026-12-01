
# NaariShakti – Women Empowerment Platform

NaariShakti is a full-stack web application designed to support women through skill development, career guidance, mentorship, learning opportunities and safety support.

## Project Objective

The objective of NaariShakti is to provide a centralized digital platform that helps women improve their skills, explore career opportunities, connect with mentors and access essential resources.

## Key Features

- User registration and login
- Role-based access for Mentees, Mentors and Admins
- Personalized user dashboard
- Skill inventory management
- Skill-gap assessment
- Personalized course recommendations
- Mentorship and learning circles
- Career restart guidance
- Career opportunity radar
- Government scheme finder
- Confidential safety reporting
- Quick Mask emergency safety mode
- Voice guidance and accessibility support

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Styling | CSS |
| Backend | Python, FastAPI |
| Database | SQLite / MySQL |
| ORM | SQLAlchemy |
| Authentication | JWT, Bcrypt |
| API Integration | REST API, Axios |
| Testing | Pytest |
| Version Control | Git and GitHub |

## System Architecture

React Frontend
       |
       | REST API / JSON
       |
FastAPI Backend
       |
       | SQLAlchemy ORM
       |
SQLite / MySQL Database

## Project Structure

```text
NaariShakti-Web/
├── app/
│   ├── routers/
│   ├── schemas/
│   ├── config.py
│   ├── database.py
│   ├── dependencies.py
│   ├── main.py
│   ├── models.py
│   └── security.py
├── frontend/
│   └── src/
│       ├── api/
│       ├── components/
│       ├── context/
│       ├── pages/
│       └── types/
├── data/
├── migrations/
├── tests/
├── seed_db.py
├── requirements.txt
├── weis_schema.sql
├── .env.example
├── .gitignore
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.12 (tested with Python 3.12.10)
- Node.js and npm
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/NishikaKataria/NaariShakti-Web.git
cd NaariShakti-Web
```

### 2. Configure the Environment

```bash
cp .env.example .env
```

Set the following database URL in the `.env` file:

```env
DATABASE_URL=sqlite:///./weis.db
```

Use a strong local SECRET_KEY and keep the .env file private.

### 3. Backend Setup

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python seed_db.py
```

Start the backend server:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

### 4. Frontend Setup

Open a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

## Local Application URLs

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8000 |
| Swagger API Documentation | http://localhost:8000/docs |
| Database Health Check | http://localhost:8000/health/db |

## Demo Accounts

These accounts are intended for local development only.

| Role | Email | Password |
|---|---|---|
| Mentee | mentee@weis.org | password123 |
| Mentor | mentor@weis.org | password123 |
| Admin | admin@weis.org | admin123 |

## Backend Modules

- Authentication and authorization
- User profile management
- Skill inventory management
- Skill-gap assessment
- Course recommendations
- Mentorship management
- Safety incident reporting

## Security Features

- JWT-based authentication
- Bcrypt password hashing
- Role-based access control
- Request and response validation
- Restricted access to confidential reports
- Environment-based configuration

## Testing

Run backend tests:

```bash
pytest -v
```

Build the frontend:

```bash
cd frontend
npm run build
```

## Local Verification

- Frontend successfully launched
- Backend successfully launched
- SQLite database connected
- Database seeding completed
- Skill addition functionality tested

Further feature testing and dependency security review are pending.

## Sustainable Development Goals

- SDG 5: Gender Equality
- SDG 8: Decent Work and Economic Growth

## Future Enhancements

- Multilingual support
- Enhanced accessibility
- Improved recommendation system
- Expanded government scheme database
- Mobile application integration

## Academic Project

Web Development Capstone Project

Program: B.Tech Computer Science and Engineering
Specialization: Data Science

## Source and Acknowledgements

This project is adapted from the Women Empowerment and Inclusion System (WEIS).

Original source:
https://github.com/ravindernainawat/Women-Empowerment

The current repository documents local environment setup, database configuration, application testing and further development.

The original README identifies the project as MIT licensed. The applicable license and copyright notice must be verified and retained.

## Conclusion

NaariShakti provides an integrated digital platform for women's skill development, career growth, mentorship and safety support through modern full-stack web technologies.
