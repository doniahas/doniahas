# Donia Hassan

Information Systems Engineering student at the Technion – Israel Institute of Technology.  
Interested in backend development, full-stack systems, databases, data analysis, and practical software engineering: building systems that run end to end, are tested, and can be handed over.

The public projects below are documented repositories that can be explored directly on GitHub and run locally where applicable.

---

## Academic Background

**B.Sc. in Information Systems Engineering**  
Technion – Israel Institute of Technology

- Dean’s List of Excellence – Spring 2025
- Relevant coursework: Introduction to Computer Science, Object-Oriented Programming, Software Engineering, Software Engineering for ML, Data Analysis, Database Management, Data Structures and Algorithms, Project Management, Computer Architecture and Operating Systems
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
Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook, Excel

**Optimization:**  
Google OR-Tools, CP-SAT constraint programming


---

## Selected Projects

### Dormify – Dormitory Allocation Management System *(Ongoing)*

A full-stack dormitory allocation and housing-management system for a university housing office, originally developed as a Technion team project in collaboration with the Technion Dormitories Office and later extended through a separate post-project engineering effort.

The system keeps the student population and the housing inventory (regions, dormitory types, buildings, apartments, rooms, beds) in one place, imports students from Excel, and assigns them to beds with a Google OR-Tools CP-SAT solver that enforces hard rules and weighs configurable soft preferences. Staff handle everything the solver leaves open through an assisted-allocation workbench, transfer requests and what-if planning. Allocation runs execute in a durable PostgreSQL-backed background worker with leases, crash recovery and fencing, and every endpoint enforces role-based, per-region access on the server. The repository includes a React/TypeScript frontend, a Django REST backend, Docker Compose environments, more than 1,000 backend tests, frontend tests, and GitHub Actions CI with dependency audits.

**Technologies:** React, TypeScript, JavaScript, Django, Django REST Framework, PostgreSQL, Google OR-Tools (CP-SAT), Docker, GitHub Actions

Repository: [github.com/doniahas/dormify](https://github.com/doniahas/dormify)

---

### Smart Wardrobe Platform

A full-stack smart wardrobe platform developed as a team project in the Software Engineering for ML course.

Users manage their real clothes as a searchable digital wardrobe and receive personalized outfit recommendations from what they own. The platform learns preferences over time from ratings, likes and chat, runs a local AI stylist and a local vision model through Ollama with no external AI API, and grounds its shopping suggestions in real crawled store products so the model never invents an item. It also includes a social feed, direct messages and live notifications. The backend is a Docker Compose set of FastAPI microservices (web, recommendation, catalog crawler, model wrapper) on MongoDB and Redis, with a Caddy production overlay for HTTPS and load-balanced replicas, more than 1,500 automated tests, and GitHub Actions CI.

**Technologies:** Python, FastAPI, MongoDB, Redis, Docker, Docker Compose, Ollama (local LLM and vision models), JavaScript, Caddy, pytest, GitHub Actions

Repository: [github.com/doniahas/smart-wardrobe-platform](https://github.com/doniahas/smart-wardrobe-platform)

---

### Telco Customer Churn Analysis

A data analysis and machine learning project on the Telco customer churn dataset (7,043 customers), completed in the Introduction to Data Analysis course.

The work covers data cleaning, exploratory data analysis and visualization, Bootstrap hypothesis testing of churn differences between customer groups, and a kNN classification model for predicting churn, with the findings documented in a written report.

**Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook

Repository: [github.com/doniahas/telco-customer-churn-analysis](https://github.com/doniahas/telco-customer-churn-analysis)

---

## Professional Development

**Java Microservices and DevOps Program – Hasoub Organization, 2025**

Completed a 300-hour hands-on program focused on backend development, microservices architecture, and DevOps practices.

Main topics included Java, OOP, Spring Boot, REST APIs, JWT, SQL, MongoDB, Docker, Kubernetes, Jenkins, Linux fundamentals, CI/CD, and cloud-oriented deployment.


---

## Contact

Email: doniahas216@gmail.com  
LinkedIn: [Donia Hassan](https://www.linkedin.com/in/donia-hassan-b54993321/)  
GitHub: [doniahas](https://github.com/doniahas)
