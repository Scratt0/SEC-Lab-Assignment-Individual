
# Use Case Diagram: Library Management System

## Actors
- Librarian
- Member

## Use Cases
- Borrow Book
- Return Book
- Search Catalog
- Add Book

```mermaid
flowchart LR
    L[Librarian]
    M[Member]

    subgraph LMS[Library Management System]
        A((Borrow Book))
        B((Return Book))
        C((Search Catalog))
        D((Add Book))
    end

    M --- A
    M --- B
    M --- C
    L --- A
    L --- B
    L --- D
```
