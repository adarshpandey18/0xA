# **Right Outer Join**

- Returns all records from the **right** table and matching records from the **left** table.

```mermaid
flowchart LR
    subgraph T["Rows in the two tables"]
        L["Only in Left table"]
        M["Matching in both"]
        R["Only in Right table"]
    end
    R --> K["✅ In result<br/>Left columns = NULL"]
    M --> K2["✅ In result<br/>columns from both"]
    L --> X["❌ Not in result"]
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class R,M,K,K2 green
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class L,X red
```

```sql
SELECT emp.e_no, emp.e_name, dept.d_name 
FROM Employee emp 
RIGHT OUTER JOIN Department dept 
ON emp.d_no = dept.dept_no;
```

**Output** includes all departments, even if no employee is assigned.

---

# **Full Outer Join**

- Combines the results of **left** and **right** outer joins.
- Returns all records from both tables, with `NULL`s where there's no match.    

```sql
SELECT emp.e_no, emp.e_name, dept.d_name 
FROM Employee emp 
FULL OUTER JOIN Department dept 
ON emp.d_no = dept.dept_no;
```

---

