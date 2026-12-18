# 🎓 Academic Risk Analysis System

An intelligent web-based application designed to monitor student academic performance, identify academically at-risk students, and provide data-driven insights to help educational institutions improve student outcomes.

<p align="center">
  <a href="https://academic-risk-analysis.vercel.app/">
    <strong>🚀 Live Demo</strong>
  </a>
  |
  <a href="https://github.com/tharun-it23/Academic-Risk-Analysis">
    <strong>💻 GitHub Repository</strong>
  </a>
</p>
---

## 📌 Project Overview

The **Academic Risk Analysis System** is a web-based academic monitoring platform that helps educational institutions identify students who may be at risk of poor academic performance.

The application analyzes important academic parameters such as attendance, internal assessment marks, grades, and credits to identify students who require additional academic support.

It provides an interactive administrative dashboard, department-wise performance analysis, student academic reports, and graphical representations of academic risk levels.

The system helps faculty members and administrators make informed decisions through centralized academic data management and performance monitoring.

## 📂 Project Structure (Continued)

```text
Academic-Risk-Analysis/
│
├── backend/
│   ├── .mvn/
│   │   └── wrapper/
│   ├── data/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── ...
│   │       └── resources/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── pom.xml
│   └── mvnw
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── ...
│
├── README.md
└── ...
```

---

## 📊 Academic Risk Evaluation

The system evaluates student academic performance using multiple indicators to identify students who may need academic support.

### Evaluation Parameters

| Parameter | Description |
|---|---|
| Attendance | Monitors student attendance percentage |
| Internal Marks | Evaluates internal assessment performance |
| Grades | Tracks subject-wise academic grades |
| Credits | Considers subject credit information |
| CGPA | Monitors overall academic performance |

### Risk Classification

Students can be classified into different academic risk levels based on their performance.

- **Low Risk:** Students showing good academic performance.
- **Medium Risk:** Students who need improvement in certain academic areas.
- **High Risk:** Students requiring immediate academic attention.

The classification helps faculty identify students who may benefit from additional guidance and academic support.

---

## 📈 Dashboard Analytics

The administrative dashboard provides visual insights into academic performance.

Key analytical features include:

- Total student count.
- Department-wise student distribution.
- Academic risk distribution.
- Monthly risk trend analysis.
- Student performance summaries.
- Department-level academic comparisons.

These visualizations help administrators understand academic trends and identify areas that require improvement.

---

## 🗄️ Database Management

The application uses a relational SQL database to organize and manage student academic information.

### Main Data Entities

| Entity | Description |
|---|---|
| Student | Stores student details |
| Department | Maintains department information |
| Academic Record | Stores academic performance |
| Attendance | Maintains attendance details |
| Internal Assessment | Stores internal examination marks |
| Subject | Maintains subject and credit information |
| Faculty | Stores faculty information |

### Database Operations

- Create new student records.
- Retrieve student academic information.
- Update attendance and internal marks.
- Delete student records when authorized.
- Generate department-wise reports.
- Retrieve academic performance summaries.

---

## 🔌 REST API Integration

The backend uses RESTful APIs to exchange information between the frontend and backend.

### API Functionalities

| Module | Operations |
|---|---|
| Student Management | Create, Read, Update, Delete |
| Department Management | Retrieve and manage department details |
| Attendance | Store and retrieve attendance records |
| Academic Records | Manage grades and internal marks |
| Risk Analysis | Evaluate academic risk categories |
| Dashboard | Retrieve statistics and reports |
| Faculty Reports | Retrieve student performance summaries |

The API architecture separates frontend presentation from backend business logic and database operations.

---

## 🔄 Data Processing Workflow

```text
Student Academic Information
            |
            v
     Data Collection
            |
            v
    Data Validation
            |
            v
   Academic Evaluation
            |
            v
    Risk Identification
            |
            v
   Risk Categorization
            |
            v
    Report Generation
            |
            v
   Admin / Faculty Dashboard
```

---

## 🔒 Security and Data Validation

The application is designed to support reliable academic data management.

- Backend validation of incoming data.
- Structured database operations.
- Separation of frontend and backend responsibilities.
- Controlled API-based communication.
- Environment-based configuration for deployment.
- Containerized backend deployment using Docker.

Authentication, authorization, and role-based access controls should be enabled and verified before handling real student records.

---

## 🚀 Installation and Setup

### Prerequisites

- Java Development Kit (JDK).
- Maven.
- Node.js and npm.
- SQL database.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/tharun-it23/Academic-Risk-Analysis.git

cd Academic-Risk-Analysis
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Build the application:

```bash
./mvnw clean install
```

On Windows:

```bash
mvnw.cmd clean install
```

Run the backend application:

```bash
./mvnw spring-boot:run
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

### 4. Access the Application

Live Application:

https://academic-risk-analysis.vercel.app/

GitHub Repository:

https://github.com/tharun-it23/Academic-Risk-Analysis

---

## 🐳 Docker Deployment

The backend includes a Dockerfile for containerized deployment.

Build the Docker image:

```bash
docker build -t academic-risk-analysis .
```

Run the container:

```bash
docker run -p 8080:8080 academic-risk-analysis
```

Make sure the required database configuration and environment variables are supplied when running the container.

---

## 🧪 Testing and Validation

The application can be tested through the following scenarios:

- Verify student record creation and updating.
- Validate attendance and internal marks.
- Check academic risk classification.
- Verify department-wise report generation.
- Test dashboard statistics.
- Validate REST API responses.
- Test database connectivity.
- Verify frontend and backend integration.

---

## 💡 Advantages

- Early identification of academically at-risk students.
- Centralized student academic information.
- Reduced manual academic monitoring.
- Faster generation of academic reports.
- Better department-wise performance tracking.
- Improved faculty decision-making.
- Easy access to academic insights through a dashboard.

---

## 🔮 Future Enhancements

- Machine learning-based academic risk prediction.
- Automated alerts for students with declining performance.
- Individual student performance forecasting.
- Advanced semester-wise analytics.
- Parent and student login portals.
- Role-based authentication for administrators and faculty.
- Automated report generation in PDF format.
- Integration with institutional ERP systems.
- Personalized recommendations for academic improvement.

---

## 🎓 Project Outcomes

The Academic Risk Analysis System demonstrates how software development and academic data analysis can be combined to solve real-world educational challenges.

The platform provides a centralized solution for monitoring student performance, identifying academic risks, and supporting data-driven decisions by faculty members and administrators.

---

## 👨‍💻 Developer

**THARUN N E**

B.Tech – Information Technology

**GitHub:** https://github.com/tharun-it23

**Project:** Academic Risk Analysis System

---

## 📄 License

This project is developed for academic and educational purposes.

---

<p align="center">
  <strong>Making Academic Monitoring Smarter Through Data-Driven Insights.</strong>
</p>
