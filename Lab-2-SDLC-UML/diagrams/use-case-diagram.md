# Use Case Diagram: Library Management System

```plantuml
@startuml
left to right direction
actor Member
actor Librarian
rectangle "Library Management System" {
  usecase "Borrow Book" as UC1
  usecase "Return Book" as UC2
  usecase "Search Catalog" as UC3
  usecase "Add Book" as UC4
}
Member -- UC1
Member -- UC2
Member -- UC3
Librarian -- UC1
Librarian -- UC2
Librarian -- UC4
@enduml
```
