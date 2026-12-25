### Question : 

What is the minimum number of tables required to represent this E-R model in the relational model?

```mermaid
flowchart LR
    A(["<u>A</u>"]) --- E1["E₁"]
    E1 ---|1| R1{"R₁"} ---|M| E2["E₂"]
    E1 ---|M| R2{"R₂"} ---|N| E2
    E2 --- B(["<u>B</u>"])
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class E1,E2 blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class R1,R2 amber
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A,B green
```

- a) 2
- b) 3
- c) 4
- d) 5

### Answer: b) 3
##  **Step-by-Step Analysis**

###  **Entities:**

1. `E₁(A)` → Entity table
    
2. `E₂(B)` → Entity table
    

These **must be converted** to two separate tables.

---

###  **Relationships:**

#### 🔹 **R₁: 1 to M (E₁ → E₂)**

- One-to-Many → can be **implemented by adding a foreign key**
    
- Add **E₁'s key** as a **foreign key** in the **E₂ table** (since many E₂ instances refer to one E₁)
    

 **No separate table** needed for this relationship.

#### 🔹 **R₂: M to N (E₁ ↔ E₂)**

- Many-to-Many → **requires a separate table**
    
- Create a new table with **foreign keys** from both **E₁** and **E₂**
    

 **One additional table** required

---

###  **Final Tables Required:**

| Table Type             | Count  |
| ---------------------- | ------ |
| Entity Tables (E₁, E₂) | 2      |
| R₁ (1:M)               | 0      |
| R₂ (M:N)               | 1      |
| **Total**              | **3**  |