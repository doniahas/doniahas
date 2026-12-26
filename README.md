# Donia Hassan

Information Systems Engineering student at the Technion – Israel Institute of Technology, interested in software engineering, backend and full-stack development, databases, and data science and machine learning.

---

## Academic Background

**B.Sc. in Information Systems Engineering**  
Technion – Israel Institute of Technology

- Dean’s List of Excellence – Spring 2025
- Relevant coursework: Object-Oriented Programming, Data Structures and Algorithms, Database Management, Software Engineering, Software Engineering for ML, Data Analysis, Computer Architecture and Operating Systems

---

## Technical Toolbox

**Programming Languages:**  
Python, Java, JavaScript, TypeScript, SQL, C

**Backend & Web Development:**  
Django, Django REST Framework, FastAPI, Spring Boot, REST APIs, React, HTML/CSS

**Databases:**  
PostgreSQL, MySQL, MongoDB, relational database design

**DevOps & Development Tools:**  
Git, GitHub, GitHub Actions, Docker, Docker Compose, Kubernetes, Jenkins, Linux, CI/CD

**Data Analysis & Machine Learning:**  
pandas, NumPy, SciPy, statsmodels, Matplotlib, Seaborn, scikit-learn, XGBoost, SHAP, Jupyter Notebook, Excel, Tableau

**Optimization:**  
Google OR-Tools, CP-SAT constraint programming

---

## Selected Projects

### Dormify – Dormitory Allocation Management System

A full-stack system for managing university dormitories and assigning students to housing. It was developed as a Technion team project in collaboration with the Technion Dormitories Office. I later extended it independently, focusing on architecture, reliability, security, and testing.

- **Automated allocation:** a constraint-based solver (Google OR-Tools, CP-SAT) that enforces hard rules and weighs configurable preferences
- **Assisted allocation:** a staff workspace for cases the solver leaves open, with transfer requests and what-if planning
- **Student and housing management:** full inventory from regions down to beds, with Excel import and reports
- **Access control:** role-based and per-region permissions, enforced on the server
- **Background processing:** allocation runs handled by a PostgreSQL-backed worker
- **Quality:** more than 1,000 backend tests, frontend tests, and continuous integration with GitHub Actions

**Technologies:** React, TypeScript, JavaScript, Django, Django REST Framework, PostgreSQL, Google OR-Tools (CP-SAT), Docker, GitHub Actions

**Repository:** [https://github.com/doniahas/dormify](https://github.com/doniahas/dormify)

---

### Smart Wardrobe Platform

A full-stack platform for managing a digital wardrobe and getting outfit recommendations from the clothes a user owns. It was developed as a team project in the Software Engineering for ML course.

- **Personalized recommendations:** outfit suggestions that adapt to ratings, likes, and chat
- **Local AI:** a stylist chat and a computer vision model running through Ollama, with no external AI API
- **Grounded shopping suggestions:** based on real products crawled from online stores
- **Social features:** feed, direct messages, and live notifications
- **Architecture:** FastAPI microservices with MongoDB and Redis, run with Docker Compose, including a production setup with Caddy
- **Quality:** more than 1,500 automated tests and continuous integration with GitHub Actions

**Technologies:** Python, FastAPI, MongoDB, Redis, Docker, Docker Compose, Ollama (local LLM and vision models), JavaScript, Caddy, pytest, GitHub Actions

**Repository:** [https://github.com/doniahas/smart-wardrobe-platform](https://github.com/doniahas/smart-wardrobe-platform)

---

### Telco Customer Churn Analysis

An end-to-end data science project analyzing 7,043 customers of a fictional telecom company to identify churn patterns, model churn risk, and evaluate retention strategies.

The project integrates exploratory data analysis, statistical inference, machine learning model comparison, SHAP explainability, customer segmentation, and business impact analysis. The selected XGBoost model achieves a ROC AUC of 0.913 on held-out data, with findings presented through three interactive Tableau dashboards and a comprehensive research report.

**Technologies:** Python, pandas, NumPy, SciPy, statsmodels, scikit-learn, XGBoost, SHAP, Matplotlib, Jupyter, Tableau

**Repository:** [https://github.com/doniahas/telco-churn-analysis](https://github.com/doniahas/telco-churn-analysis)

---

## Professional Development

**Java Microservices and DevOps Program – Hasoub Organization, 2025**

Completed a 300-hour hands-on program focused on backend development, microservices architecture, and DevOps practices.

Main topics included Java, OOP, Spring Boot, REST APIs, JWT, SQL, MongoDB, Docker, Kubernetes, Jenkins, Linux fundamentals, CI/CD, and cloud-oriented deployment.

---

## Contact

Email: donia.hassann66@gmail.com  
LinkedIn: [Donia Hassan](https://www.linkedin.com/in/donia-hassan-b54993321/)  
GitHub: [doniahas](https://github.com/doniahas)
