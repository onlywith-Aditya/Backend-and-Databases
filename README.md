# 🔧 Backend & Database Journey

> *"Data is the new oil, but databases are the refineries."*

A focused repository documenting my systematic journey through backend technologies and database systems. Starting with SQL fundamentals and progressing to modern NoSQL solutions.

[![SQL](https://img.shields.io/badge/SQL-Proficient-4479A1?logo=postgresql&logoColor=white)](https://www.sql.org/)
[![SQLite](https://img.shields.io/badge/SQLite-Experienced-003B57?logo=sqlite&logoColor=white)](https://sqlite.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Upcoming-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Upcoming-47A248?logo=mongodb&logoColor=white)](https://mongodb.com/)
[![Status](https://img.shields.io/badge/Status-Active%20Learning-brightgreen)]()
[![Progress](https://img.shields.io/badge/Progress-Foundations%20Complete-yellow)]()

---

## 📊 **Learning Progress Tracker**

| Technology | Status | Proficiency | Next Goal |
|------------|--------|-------------|-----------|
| **SQL** | ✅ **Mastered** | Advanced | Complex Queries Optimization |
| **SQLite** | ✅ **Experienced** | Intermediate | Performance Tuning |
| **Firebase** | 📋 **Upcoming** | Beginner | Real-time Database Setup |
| **MongoDB** | 📋 **Upcoming** | Beginner | Document Modeling |
| **PostgreSQL** | 🔄 **Learning** | Beginner | Advanced Features |
| **API Development** | 📋 **Planned** | Beginner | REST API Design |

---

## 🏗️ **Repository Structure**

```
Backend-and-Database/
│
├── 📁 sql/
│   ├── fundamentals/          # Basic SQL concepts
│   │   ├── create_tables.sql
│   │   ├── crud_operations.sql
│   │   └── constraints.sql
│   │
│   ├── intermediate/          # Advanced SQL features
│   │   ├── joins/
│   │   ├── subqueries/
│   │   ├── views/
│   │   └── indexes/
│   │
│   ├── advanced/              # Complex SQL patterns
│   │   ├── window_functions/
│   │   ├── stored_procedures/
│   │   ├── transactions/
│   │   └── optimization/
│   │
│   └── projects/              # Practical SQL projects
│       ├── ecommerce_db/
│       ├── library_management/
│       └── employee_tracker/
│
├── 📁 sqlite/
│   ├── python_integration/    # SQLite with Python
│   │   ├── basic_crud.py
│   │   ├── connection_pooling.py
│   │   └── error_handling.py
│   │
│   ├── applications/          # SQLite applications
│   │   ├── todo_app/
│   │   ├── expense_tracker/
│   │   └── contact_manager/
│   │
│   └── performance/           # Optimization techniques
│       ├── indexing_demo.py
│       ├── query_optimization.py
│       └── vacuum_operations.py
│
├── 📁 firebase/              # Upcoming - Firebase studies
│   ├── realtime_database/
│   ├── firestore/
│   ├── authentication/
│   └── hosting/
│
├── 📁 mongodb/               # Upcoming - MongoDB studies
│   ├── document_modeling/
│   ├── aggregation/
│   ├── indexing/
│   └── replication/
│
├── 📁 projects/              # Complete backend projects
│   ├── flask_sqlite_api/     # Current project
│   ├── firebase_auth_system/ # Upcoming
│   └── mongodb_express_api/  # Planned
│
├── 📁 learning_resources/    # Study materials
│   ├── cheatsheets/
│   ├── study_notes/
│   └── tutorials/
│
├── 📁 practice/              # Daily practice problems
│   ├── sql_challenges/
│   ├── database_design/
│   └── optimization_tasks/
│
├── 📄 README.md              # This file
├── 📄 roadmap.md             # Learning roadmap
├── 📄 progress_log.md        # Daily progress log
└── 📄 .gitignore            # Git ignore rules
```

---

## 🎯 **Skills Matrix**

### **✅ Mastered - SQL & SQLite**

#### **SQL Fundamentals (Expert)**
```sql
-- Example: Complex query with joins and subqueries
SELECT 
    c.customer_name,
    COUNT(o.order_id) as total_orders,
    SUM(oi.quantity * p.price) as total_spent,
    AVG(oi.quantity) as avg_items_per_order
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN order_items oi ON o.order_id = oi.order_id
LEFT JOIN products p ON oi.product_id = p.product_id
WHERE o.order_date >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY c.customer_id
HAVING total_orders > 0
ORDER BY total_spent DESC;
```

**Concepts Mastered:**
- ✓ **DDL**: CREATE, ALTER, DROP, TRUNCATE
- ✓ **DML**: INSERT, UPDATE, DELETE, SELECT
- ✓ **Joins**: INNER, LEFT, RIGHT, FULL, CROSS, SELF
- ✓ **Subqueries**: Correlated, Non-correlated
- ✓ **Aggregation**: GROUP BY, HAVING, Window Functions
- ✓ **Constraints**: PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK
- ✓ **Indexes**: B-tree, Hash, Composite
- ✓ **Transactions**: ACID Properties, COMMIT, ROLLBACK

#### **SQLite with Python (Intermediate)**
```python
import sqlite3
from contextlib import contextmanager

@contextmanager
def get_db_connection():
    """Context manager for SQLite database connections"""
    conn = sqlite3.connect('database.db')
    conn.row_factory = sqlite3.Row
    try:
        yield conn
    except sqlite3.Error as e:
        conn.rollback()
        raise e
    finally:
        conn.close()

def execute_query(query, params=None, fetch=False):
    """Execute SQL queries safely"""
    with get_db_connection() as conn:
        cursor = conn.cursor()
        cursor.execute(query, params or ())
        conn.commit()
        return cursor.fetchall() if fetch else cursor.lastrowid
```

### **🔥 Upcoming Technologies**

| Technology | Learning Goals | Project Ideas | Timeline |
|------------|----------------|---------------|----------|
| **Firebase** | Real-time DB, Auth, Hosting | Chat App, Live Dashboard | April 2024 |
| **MongoDB** | Document DB, Aggregation | Blog API, Analytics | May 2024 |
| **PostgreSQL** | Advanced SQL, Performance | E-commerce Backend | June 2024 |
| **REST APIs** | Flask/FastAPI, Design Patterns | Full CRUD APIs | July 2024 |

---

## 📅 **Learning Roadmap 2024**

### **Q1 2024: SQL Mastery** ✅ COMPLETED
- [x] SQL Fundamentals & Syntax
- [x] Database Design & Normalization
- [x] Complex Query Writing
- [x] SQLite Integration with Python
- [x] Performance Optimization Basics

### **Q2 2024: Modern Databases** 🔄 IN PROGRESS
- [ ] **Firebase Fundamentals** (April)
  - Real-time Database Setup
  - Authentication & Security
  - Cloud Functions Basics
  - Hosting Static Sites

- [ ] **MongoDB Essentials** (May)
  - Document Data Modeling
  - CRUD Operations
  - Aggregation Framework
  - Indexing Strategies

### **Q3 2024: Backend Development**
- [ ] **API Development** (June-July)
  - REST API Design Principles
  - Flask/FastAPI Framework
  - Authentication & Authorization
  - Database Integration

- [ ] **Advanced Topics** (August)
  - Caching Strategies (Redis)
  - Message Queues (RabbitMQ)
  - Containerization (Docker)
  - CI/CD Pipelines

### **Q4 2024: Production Ready**
- [ ] **System Design** (September)
  - Scalability Patterns
  - Load Balancing
  - Database Sharding
  - Monitoring & Logging

- [ ] **Portfolio Projects** (October-December)
  - Full-stack Applications
  - Open Source Contributions
  - Blog Writing
  - Community Teaching

---

## 🚀 **Current Project: Flask SQLite API**

### **Project Overview**
**Name**: Task Management API  
**Stack**: Python, Flask, SQLite  
**Status**: 70% Complete  
**Goal**: Build a production-ready REST API with proper structure

### **Project Structure**
```
flask_sqlite_api/
├── app/
│   ├── __init__.py
│   ├── models.py          # Database models
│   ├── routes.py          # API endpoints
│   ├── auth.py            # Authentication
│   └── utils.py           # Helper functions
│
├── database/
│   ├── schema.sql         # Database schema
│   ├── migrations/        # Database migrations
│   └── seeds.py           # Sample data
│
├── tests/
│   ├── test_models.py
│   ├── test_routes.py
│   └── conftest.py
│
├── requirements.txt
├── config.py
└── run.py
```

### **Key Features Implemented**
```python
# Example: SQLite model with relationships
from datetime import datetime
import sqlite3

class TaskManager:
    def __init__(self, db_path='tasks.db'):
        self.db_path = db_path
        self.init_database()
    
    def init_database(self):
        """Initialize database with proper schema"""
        schema = """
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT UNIQUE NOT NULL,
            email TEXT UNIQUE NOT NULL,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        );
        
        CREATE TABLE IF NOT EXISTS tasks (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            description TEXT,
            status TEXT DEFAULT 'pending',
            user_id INTEGER,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            FOREIGN KEY (user_id) REFERENCES users(id)
        );
        
        CREATE INDEX IF NOT EXISTS idx_tasks_user ON tasks(user_id);
        CREATE INDEX IF NOT EXISTS idx_tasks_status ON tasks(status);
        """
        
        with sqlite3.connect(self.db_path) as conn:
            conn.executescript(schema)
```

---

## 📚 **Learning Resources**

### **SQL & Database Books**
- 📖 **"SQL Cookbook"** by Anthony Molinaro
- 📖 **"Database System Concepts"** by Abraham Silberschatz
- 📖 **"SQL Performance Explained"** by Markus Winand
- 📖 **"Designing Data-Intensive Applications"** by Martin Kleppmann

### **Online Courses**
- 🎓 **SQLBolt** - Interactive SQL Tutorial
- 🎓 **Mode Analytics SQL Tutorial**
- 🎓 **Firebase Official Documentation**
- 🎓 **MongoDB University Free Courses**

### **Practice Platforms**
- 🏆 **LeetCode Database Problems**
- 🏆 **HackerRank SQL Challenges**
- 🏆 **SQLZoo Interactive Exercises**
- 🏆 **DB-Fiddle for SQL Practice**

### **YouTube Channels**
- 📺 **TechTFQ** - Advanced SQL Concepts
- 📺 **Firebase** - Official Channel
- 📺 **MongoDB** - Official Tutorials
- 📺 **Web Dev Simplified** - Backend Concepts

---

## 🧪 **Practice Challenges**

### **Daily SQL Challenges**
```sql
-- Challenge 1: Find duplicate emails
SELECT email, COUNT(*) as count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Challenge 2: Second highest salary
SELECT MAX(salary) as second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Challenge 3: Department-wise statistics
SELECT 
    department,
    COUNT(*) as employee_count,
    AVG(salary) as avg_salary,
    MAX(salary) as max_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC;
```

### **Weekly Projects**
| Week | Project | Concepts Practiced | Status |
|------|---------|-------------------|--------|
| 1 | Library Management System | Normalization, Joins | ✅ |
| 2 | E-commerce Database | Transactions, Indexes | ✅ |
| 3 | Social Media Schema | Many-to-Many, Views | ✅ |
| 4 | Analytics Dashboard | Window Functions, CTEs | 🔄 |
| 5 | Flask Todo API | CRUD, Authentication | 📋 |

---

## 📊 **Progress Metrics**

| Metric | Current | Target | Progress |
|--------|---------|--------|----------|
| **SQL Queries Written** | 250+ | 1000 | 25% |
| **Database Projects** | 3 | 20 | 15% |
| **Hours Practiced** | 150+ | 1000 | 15% |
| **Concepts Mastered** | 12 | 50 | 24% |
| **Lines of SQL Code** | 5000+ | 50000 | 10% |

---

## 🎓 **Certifications in Progress**

### **Planned Certifications:**
1. **MongoDB Certified Developer** - Target: Q3 2024
2. **Google Cloud Database Engineer** - Target: Q4 2024
3. **Oracle SQL Certified Associate** - Target: Q4 2024

### **Completed Learning Paths:**
- ✅ **SQL Fundamentals** - SQLBolt Certification
- ✅ **Database Design** - Coursera Course
- ✅ **SQLite with Python** - Udemy Course

---

## 🤝 **Contribution Guidelines**

This repository welcomes:
- **SQL query optimizations**
- **Database design suggestions**
- **Learning resource recommendations**
- **Project ideas and feedback**

### **How to Contribute:**
```bash
# 1. Fork the repository
# 2. Create a feature branch
git checkout -b feature/improve-query

# 3. Make your changes
# 4. Commit with descriptive message
git commit -m "feat: optimize user search query"

# 5. Push and create PR
git push origin feature/improve-query
```

### **Code Standards:**
- Follow PEP 8 for Python code
- Use meaningful variable and table names
- Include comments for complex queries
- Add documentation for database schemas
- Include test cases for critical functions

---

## 👨‍💻 **About Me**

**Aditya** - Aspiring Backend & Database Specialist

🎯 **Mission**: To build robust, scalable backend systems with efficient database architectures.

💡 **Approach**: Learn fundamentals deeply → Build practical projects → Master advanced concepts → Contribute to community.

📈 **Current Focus**: Transitioning from SQL to modern database technologies while maintaining strong foundational knowledge.

### **Connect With Me:**
- 🐙 **GitHub**: [@onlywith-Aditya](https://github.com/onlywith-Aditya)
- 💼 **LinkedIn**: [Your Profile](https://linkedin.com/in/your-profile)
- 🐦 **Twitter**: [@yourhandle](https://twitter.com/your-handle)
- 📧 **Email**: your.email@example.com

### **Learning Philosophy:**
> "Databases are the backbone of applications. I believe in understanding not just the 'how' but the 'why' behind every query, index, and transaction. This repository is my hands-on lab where theory meets practice."

---

## 📝 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 **Acknowledgments**

- **SQLite Team** for an amazing embedded database
- **Firebase & MongoDB Teams** for excellent documentation
- **Open Source Community** for invaluable learning resources
- **All Database Educators** who make complex concepts accessible

---

## 📅 **Weekly Progress Log**

### **Week 11, 2024 (Mar 11-17)**
- ✅ Completed complex JOIN exercises (20+ queries)
- ✅ Implemented transaction handling in SQLite
- 🔄 Working on Flask SQLite API authentication
- 📋 Planning Firebase learning path
- 🎯 **Goal**: Complete API project by Friday

### **Next Week Focus**
1. Finish Flask API with proper error handling
2. Start Firebase documentation study
3. Create 10 advanced SQL practice problems
4. Write blog post on SQL optimization tips

---

<div align="center">

## 🚀 *Building the Foundation for Scalable Systems*

⭐ **If you're on a similar journey, let's connect and learn together!** ⭐

</div>

---

**Last Updated**: Feb 01, 2026  
**Next Major Milestone**: Firebase Implementation (March 1, 2026)
