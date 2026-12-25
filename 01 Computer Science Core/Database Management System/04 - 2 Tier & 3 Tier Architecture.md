# 2 Tier & 3 Tier Architecture

---
## 2 Tier Architecture

```mermaid
flowchart TB
    subgraph I["Interface"]
        C1["Client 1"]
        C2["Client 2"]
        C3["Client 3"]
    end
    DB[("Database System")]
    C1 <-.-> DB
    C2 <-.-> DB
    C3 <-.-> DB
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class C1,C2,C3 blue
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class DB green
```

In a 2-Tier or *Client-Server Architecture*, the client sends requests or **runs queries through the interface**, which are forwarded to the database system. The database processes the request and returns the result.  
### Advantages
- **Easy to maintain** due to a limited number of authorized clients and restricted data access.
### Disadvantages
- **Scalability:** Handling a large number of clients can be challenging.  
- **Security:** Since clients interact directly with the database, security risks are higher.

---
## 3 Tier Architecture

```mermaid
flowchart TB
    subgraph I["Client Layer (Interface)"]
        C1["Client 1"]
        C2["Client 2"]
        C3["Client 3"]
    end
    B["<b>Business Layer</b><br/>App Server"]
    DB[("<b>Data Layer</b><br/>Database System<br/>(Data Source)")]
    C1 <-.-> B
    C2 <-.-> B
    C3 <-.-> B
    B <--> DB
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class C1,C2,C3 blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class B amber
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class DB green
```

In a 3-Tier Architecture, the **client interacts with the application layer and sends requests or queries to the business layer**, which processes them. 
This **enhances security** as clients do not interact directly with the database. 
The business layer then forwards the queries to the data layer, retrieves the results, processes them into the desired format, and returns them to the user.
