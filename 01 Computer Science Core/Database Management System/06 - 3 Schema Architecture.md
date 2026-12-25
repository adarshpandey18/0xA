# 3 Schema Architecture 

```mermaid
flowchart TB
    subgraph V["View Level"]
        E1["External Schema<br/>User 1, ex. Student"]
        E2["External Schema<br/>User 2, ex. Professor"]
        E3["External Schema"]
    end
    CS["<b>Logical Level</b><br/>Conceptual Schema"]
    PS["<b>Physical Level</b><br/>Physical Schema"]
    DB[("Database (Disk)")]
    E1 <--> CS
    E2 <--> CS
    E3 <--> CS
    CS <--> PS
    PS <--> DB
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class E1,E2,E3 blue
    classDef violet fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class CS violet
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class PS amber
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class DB green
```

## **Main Goal: Data Independence**
- Users should **not interact directly with the data**.
- **Data Abstraction** hides implementation details such as:
    - Where data is stored
    - How it is structured or indexed
- Allows changes at one level without affecting others.

---
##  **Levels of Data Abstraction**

### 1. **View Level** (External Schema)
- Defines **how data is presented** to individual users.
- **User-specific views** based on roles, permissions, and needs.
-  _Example:_  
    In a University Management System:
    - Students see grades and courses
    - Teachers see class lists and schedules
    - Admins manage users and academic records    

---
### 2. **Logical Level** (Conceptual Schema)
- Describes **what data is stored** and the **relationships** among the data.
- Focuses on the **structure** of the entire database.
- Includes:
    - Tables
    - Attributes
    - Relationships
    - Constraints
- _Example:_  
    ER Diagrams or Relational Models defining entities like Students, Courses, and Enrollments.

---
### 3. **Physical Level** (Physical Schema)
- Deals with **how data is stored** in the system.
- Specifies:
    - File structures
    - Indexing methods
    - Storage paths
-  _Example:_  
    Data stored in B-trees, hash indexes, or SSDs in a specific directory path.

---
