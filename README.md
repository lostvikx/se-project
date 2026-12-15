# Software Engineering Project

This repo contains all the files related to the Software Engineering Course - Project in IIT Madras degree in Data Science & Application.

## Screenshots

### Landing & Login

![MedEase landing page](docs/screenshots/01-landing.png)

Landing page introducing MedEase — pharmacy management, doctor consultations, AI prescription reading, and medicine tracking in one platform.

![MedEase login page](docs/screenshots/02-login.png)

Role-based sign-in for customers, employees, and admins.

### Customer

![Customer browsing available doctors](docs/screenshots/03-customer-doctors.png)

Customers browse doctors by specialization, availability, and consultation fee, and book an appointment.

### Employee

![Employee searching medicines](docs/screenshots/04-employee-medicines.png)

Employees search medicines by name, composition, or brand, with price, stock status, and expiry date at a glance.

### Admin

![Admin overview dashboard](docs/screenshots/05-admin-overview.png)

Admin overview with sales, total medicines, pending requests, and appointments, plus sales-trend, medicine-demand, inventory-status, and doctor-visit charts.

### AI Assistant

![AI chatbot answering a medicine question](docs/screenshots/06-ai-chatbot.png)

The AI pharmacy assistant (Ask Chatbot): a customer asks what Paracetamol is used for and gets a plain-language answer with common uses and safety tips, served by the backend chatbot API.

### Backend API

![FastAPI Swagger API documentation](docs/screenshots/07-backend-api-docs.png)

FastAPI (Swagger UI) documentation for the backend REST API — auth, users, prescriptions, doctors, appointments, medicines, orders, inventory, and more.

## Setup

Get an API key from Google AI Studio for using AI features.

```bash
cd <PROJECT_NAME>/backend
mv .env.example .env
```

Now, add your keys to the `.env` file.

### Frontend: React App

Make sure `npm` is installed on your system.

```bash
cd <PROJECT_NAME>/frontend
npm install
npm run dev
```

### Backend: FastAPI Server

Make sure `uv` is installed on your system.

```bash
cd <PROJECT_NAME>/backend
uv sync
source .venv/bin/activate
uv run main.py
```
