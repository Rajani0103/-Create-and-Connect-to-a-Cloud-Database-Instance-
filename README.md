# ☁️ Task 5: Create and Connect to a Cloud Database Instance (AWS RDS – MySQL)



## 🎯 Objective

To understand how **Cloud Databases** work by creating a **managed SQL database instance** on AWS RDS (MySQL), connecting it using **MySQL Workbench**, and performing basic SQL operations.

This task helps in learning **database provisioning, connectivity, and CRUD operations** in a cloud-managed environment.



## 🛠️ Tools Used

- **Platform:** AWS RDS (Free Tier)
- **Database Engine:** MySQL
- **Client Tool:** MySQL Workbench

## 🧭 Step-by-Step Implementation

### **1️⃣ Create a Cloud Database Instance**

- Logged into **AWS Management Console** → Opened **RDS Service**.
- Clicked **Create Database** → Selected **MySQL**.
- Chose **Free Tier template**.
- DB identifier: `task-5`
- Master username: `admin`
- Enabled **Public Access**.
- Chose smallest instance type: `db.t3.micro`.
- Clicked **Create Database** and waited until status → **Available**.


### **2️⃣ Configure Access**

- Ensured **Public accessibility** = Enabled.
- Modified **VPC security group** to allow inbound traffic on port **3306** (MySQL).
- Noted **RDS endpoint** (e.g., `task-5.c5cuk4ukqmpy.ap-southeast-1.rds.amazonaws.com`).



### **3️⃣ Connect to the Database**

Opened **MySQL Workbench** → Clicked **+** to create a new connection:

- Connection Name: `task-5`
- Hostname: *Your RDS Endpoint*
- Username: `admin`
- Password: *Configured during setup*

Clicked **Test Connection → Success ✅**  
Then connected to the RDS instance.




### **4️⃣ Create a New Database and Table**

Executed the following SQL queries in MySQL Workbench:

sql

CREATE DATABASE intern_demo;
USE intern_demo;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50),
  domain VARCHAR(30),
  score INT
);
