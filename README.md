# 🛡️ Cybersecurity Incident Response and Vulnerability Tracking System

## 📌 Project Overview

The **Cybersecurity Incident Response and Vulnerability Tracking System** is a full-stack web-based application designed to manage cybersecurity incidents, identify security vulnerabilities, monitor IT assets, and track the resolution of security-related issues.

The system provides a centralized platform where administrators and security analysts can record incidents, assign tasks, investigate security threats, manage vulnerabilities, and monitor remediation progress through an interactive dashboard.

It helps organizations improve their cybersecurity management by reducing manual work, maintaining accurate security records, improving incident tracking, and providing better visibility into potential security risks.

## 🎯 Objectives

- Identify and manage cybersecurity incidents.
- Track and monitor security vulnerabilities.
- Maintain and manage IT asset information.
- Improve incident response and resolution processes.
- Provide secure user authentication and role-based access.
- Monitor incident severity and vulnerability levels.
- Track vulnerability remediation progress.
- Maintain records of security activities and changes.
- Improve cybersecurity monitoring and management efficiency.

## ✨ Key Features

- **User Login and Registration:** JWT-based user authentication and protected application access.
- **Role-Based Access Control:** Separate access permissions for Admin, Analyst, and Viewer users.
- **Dashboard:** Display security statistics, incident summaries, vulnerability information, and graphical reports.
- **Incident Management:** Create, view, update, assign, and monitor cybersecurity incidents.
- **Vulnerability Tracking:** Record security weaknesses, CVE IDs, CVSS scores, severity levels, and remediation progress.
- **Asset Management:** Maintain IT asset details, asset types, IP addresses, ownership, and criticality levels.
- **Incident Comments:** Allow users to add comments and share incident-related updates.
- **Audit Logs:** Maintain records of important activities and changes made to incidents.
- **Search and Filtering:** Search, filter, sort, and organize incident, vulnerability, and asset records.
- **Remediation Tracking:** Monitor vulnerability remediation steps and completion progress.
- **Reports and Analytics:** Display security information through charts and statistical summaries.
- **API Documentation:** Provide Swagger-based API documentation for backend endpoints.

## 🛠️ Technologies Used

| **Technology** | **Purpose** |
| -------------- | ----------- |
| React.js | Frontend Development |
| TypeScript | Type-Safe Frontend Development |
| Tailwind CSS | User Interface Styling |
| Python | Backend Development |
| Django | Backend Framework |
| Django REST Framework | REST API Development |
| SQLite | Database Management |
| JWT | User Authentication |
| Axios | API Communication |
| Recharts | Charts and Data Visualization |
| React Router | Frontend Navigation |
| Lucide React | Icons and UI Elements |
| Swagger | API Documentation |
| Git | Version Control |
| GitHub | Project Hosting |
| VS Code | Development Environment |

## ⚙️ Project Modules

### 1. User Authentication

Allows users to register, log in, and securely access the application. JWT authentication is used to manage access tokens and refresh tokens.

### 2. Role-Based Access Control

Provides different permissions based on user roles.

- **Admin:** Manages users, has full access, and approves incidents.
- **Analyst:** Creates and updates incidents and vulnerabilities.
- **Viewer:** Accesses security information with read-only permissions.

### 3. Dashboard

Displays an overview of the organization's cybersecurity status through KPI cards, charts, and statistical information.

It includes incident severity, incident status, vulnerability severity, and assets with the highest vulnerability counts.

### 4. Incident Management

Allows authorized users to create, view, update, assign, and track cybersecurity incidents.

It supports incident categories, severity levels, descriptions, status updates, and incident investigation details.

### 5. Vulnerability Management

Helps users identify and manage security weaknesses affecting IT assets.

It maintains vulnerability titles, CVE IDs, descriptions, severity levels, CVSS scores, due dates, and remediation progress.

### 6. Asset Management

Maintains information about IT infrastructure, including servers, workstations, applications, network devices, databases, and cloud resources.

It also tracks asset criticality, IP addresses, ownership, locations, and associated incidents and vulnerabilities.

### 7. Comments and Audit Logs

Allows users to add comments to incidents and maintain records of important changes. Audit logs help track activities and provide accountability.

### 8. Reports and Analytics

Provides graphical reports and statistical summaries to help administrators understand incident trends, vulnerability severity, and asset-related security information.

## 📂 Project Structure

```text
cybersec-tracker-fullstack/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── types/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.ts
│
├── backend/
│   ├── accounts/
│   ├── assets/
│   ├── incidents/
│   ├── vulnerabilities/
│   ├── reports/
│   ├── config/
│   ├── manage.py
│   ├── requirements.txt
│   └── README.md
│
├── README.md
└── .gitignore
```

## 🚀 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project

```bash
cd cybersec-tracker-fullstack
```

### Step 3: Setup Frontend

Open a terminal:

```bash
cd frontend
npm install
```

Create a `.env` file using `.env.example` and configure the backend API URL if required.

Start the frontend:

```bash
npm run dev
```

The frontend will run at:

```text
http://localhost:5173
```

### Step 4: Setup Backend

Open another terminal:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the environment in Windows PowerShell:

```powershell
venv\Scripts\Activate.ps1
```

Install the required packages:

```bash
pip install -r requirements.txt
```

### Step 5: Configure the Database

The project uses SQLite as its default database.

Run the following commands:

```bash
python manage.py makemigrations accounts assets incidents vulnerabilities reports
python manage.py migrate
```

Create an administrator account:

```bash
python manage.py createsuperuser
```

### Step 6: Run the Backend

```bash
python manage.py runserver
```

The backend API will run at:

```text
http://localhost:8000/api/
```

Swagger API documentation:

```text
http://localhost:8000/api/docs/
```

Django Admin:

```text
http://localhost:8000/admin/
```

## 📊 Expected Outcome

The system provides a centralized and organized solution for cybersecurity incident handling and vulnerability tracking. It helps users monitor security incidents, manage IT assets, identify vulnerabilities, assign investigation tasks, and track remediation activities.

The interactive dashboard and reporting features provide a clear overview of security conditions, helping organizations manage security-related information more efficiently.

## 🔮 Future Enhancements

- AI-based cybersecurity threat detection.
- Automated vulnerability scanning.
- Real-time security monitoring.
- Email and SMS notifications.
- Integration with external security tools.
- Advanced threat analysis and risk assessment.
- Automated security report generation.
- Cloud-based deployment.
- Advanced analytics and visualization.

## 👨‍💻 Project Information

**Project Title:** Cybersecurity Incident Response and Vulnerability Tracking System

**Project Type:** Academic Project

**Department:** B.Sc. Computer Science with AI & Data Science

**College:** Rathinam College of Arts and Science

## 📌 Conclusion

The Cybersecurity Incident Response and Vulnerability Tracking System provides an efficient web-based solution for managing cybersecurity incidents, tracking vulnerabilities, and monitoring IT assets.

By combining modern frontend technologies, a Django REST API backend, JWT authentication, role-based access control, and interactive reporting features, the system simplifies cybersecurity management and improves the organization of security-related activities.

It helps administrators and security analysts maintain accurate records, monitor security risks, manage incident resolution, and track vulnerability remediation through a centralized platform.

Overall, this project demonstrates how full-stack web development technologies can be used to develop a practical cybersecurity management solution.

---

⭐ **If you find this project useful, feel free to explore the repository!**
