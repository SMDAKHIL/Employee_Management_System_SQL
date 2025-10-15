# 🧑‍💼 SQL Project: Employee Management System

## 📊 Overview
The **Employee Management System (EMS)** is a database-driven project designed to manage and streamline employee data within an organization.  
It handles employee records, job roles, departmental information, payroll, and leave management with efficient relational design and foreign key constraints.

---

## 🧠 Domain Knowledge
The system focuses on:
- **Employee Information Management** — Store personal, contact, and login details securely.
- **Job Role Assignment** — Connect employees to roles and departments.
- **Departmental Structure** — Maintain organizational hierarchy (HR, Finance, IT, etc.).
- **Payroll & Compensation** — Automate salary and bonus calculations.
- **Qualifications Tracking** — Track employee skills and certifications.
- **Leave Management** — Manage vacation, sick leaves, and deductions.

---

## 🗂️ Database Schema (6 Tables)

| Table Name | Description |
|-------------|-------------|
| **JobDepartment** | Stores job roles, departments, and salary ranges |
| **SalaryBonus** | Contains salary, bonus, and annual pay linked to job roles |
| **Employee** | Maintains personal, contact, and login details of employees |
| **Qualification** | Records qualifications and required skills |
| **Leaves** | Tracks employee leave records with reasons and dates |
| **Payroll** | Combines employee, job, salary, and leave data for payment calculation |

---

## ⚙️ Key Table Relationships
- **Cascading Delete/Update:** Automatically updates or deletes dependent records.  
- **Set Null on Delete:** Leaves related payroll records intact but nullifies the reference.  
- Ensures **data integrity** and prevents orphaned records.

---

## 🧮 Analysis Questions

### 🧍 Employee Insights
- How many unique employees are currently in the system?  
- Which departments have the highest number of employees?  
- What is the average salary per department?  
- Who are the top 5 highest-paid employees?  
- What is the total salary expenditure company-wide?  

### 💼 Job Role & Department Analysis
- How many different job roles exist in each department?  
- Which job roles offer the highest salary?  
- Which departments have the highest total salary allocation?  

### 🎓 Qualification & Skills
- How many employees have at least one qualification listed?  
- Which employees have the most qualifications?  

### 🌴 Leave & Absence Patterns
- Which year had the most employees taking leaves?  
- What’s the total number of leave days taken company-wide?  
- How do leave days correlate with payroll amounts?  

### 💰 Payroll & Compensation
- What is the total monthly payroll processed?  
- Which department receives the highest total bonuses?  
- What’s the average value of total salary after leave deductions?  

---

## 🧱 Challenges Faced
- Designing proper **foreign key relationships**
- Maintaining **data consistency** with cascading updates/deletes  
- Writing **complex joins** for multi-table reports  
- Preventing duplicates using **unique constraints**  
- Ensuring **date consistency** (`YYYY-MM-DD` format)

---

## 🚀 How to Run
1. Open **MySQL Workbench** or any SQL environment  
2. Create a new database:  
   ```sql
   CREATE DATABASE Employee_Management_System;
   USE Employee_Management_System;

---

👤 Author
SHAIK MOHAMMAD AKHIL
💼 Data Analyst
🔗 LinkedIn (https://www.linkedin.com/in/shaik-mohammad-akhil-77b79227b/)
