
# Left Outer Join

- Returns all records from the **left** table and matching records from the **right** table.
- Fills with `NULL` if there’s no match.

```mermaid
flowchart LR
    subgraph T["Rows in the two tables"]
        L["Only in Left table"]
        M["Matching in both"]
        R["Only in Right table"]
    end
    L --> K["✅ In result<br/>Right columns = NULL"]
    M --> K2["✅ In result<br/>columns from both"]
    R --> X["❌ Not in result"]
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class L,M,K,K2 green
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class R,X red
```

```sql
SELECT emp.emp_no, emp.e_name, dept.d_name, dept.loc 
FROM Employee emp 
LEFT OUTER JOIN Department dept 
ON emp.dept_no = dept.dept_no;
```

**Output Example**:

|emp_no|e_name|d_name|loc|
|---|---|---|---|
|e1|Varun|IT|Delhi|
|e2|Amrit|HR|Hyd|
|e3|Ravi|IT|Delhi|
|e4|Nitin|NULL|NULL|

---

