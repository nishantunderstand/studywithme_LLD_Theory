
Scaler : Last Session Recap


Class Relationship 
1. IS-A  : Inheritance, Implementation
2. HAS-A : Association, Aggregation , Composition
3. USES-A

---

What am I designing ?
1. Entity System
2. Management System

Data need to be persistent or InMemory ?
1. Persisted
2. In-Memory

How will User Interact with it ?
1. RESTAPI
2. CLI
3. Hard Code Main()

---

LLD 6 Step Framework
1. Problem Statement & Aligment
2. Gather Requirements (5-6)
3. Clarify Requirements & Edge Cases
4. Class Diagram
5. End-to-End Working Coding

Alignment -> gather -> clarify -> class diagram -> schema -> working code

---
MVC

Package Name 
- Model
	- Enum
- View
- Controller
- Service
- Reposistory
- strategy

As soon it explode, 
You start creating package to Handle the overload.




----
How to implement InMemory ?
```java
private final Map<Long, Room> rooms = new ConcurrentHashMap<>();
private final AtomicLong idCounter = new AtomicLong(0);

```


String -> Enum 
Both are not Same 
Sometime you need to convert String to Enum