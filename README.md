# 🧩 Technical Interview

**⏱ Duration:** 1h50min  
**💻 Objective:** Evaluate your technical skills in logic, programming, web development, SQL, and API design.  
**📂 Instructions:**  
Please, at the end of your test, **upload the projects organized in separate folders** to your GitHub and **share the link with us**.

---

## 🧮 Algorithms

**🧠 Requires:** Logic, C#, Console Application  
**🎯 Purpose:** Test problem-solving and logical thinking skills.

### Tasks
1. Create an algorithm to **sum all numbers from 1 to 100**.  
2. Create an algorithm that **shows every number multiple of 7 less than 100**.  
3. Create an algorithm to **calculate the Fibonacci sequence**.

---

## 🌐 JavaScript

**🧠 Requires:** Bootstrap, JavaScript Framework (jQuery, Knockout, or Angular)  
**🎯 Purpose:** Build a small web app to consume and display data.

### Task
Create a **web application** that consumes the API:  
👉 [https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)

- Display the data to the user using any JS framework of your choice.  
- The UI should be functional and user-friendly.

![Project Architecture](./images/javascript-question.png)

---

## 🗄 Oracle

**🧠 Requires:** Oracle, PL/SQL  
**🎯 Purpose:** Test knowledge of PL/SQL procedures and queries.

### Task
Create a **procedure** that returns all records from the following query:

```sql
SELECT 'knockout'   FROM dual UNION ALL
SELECT 'angularjs'  FROM dual UNION ALL
SELECT 'jquery'     FROM dual UNION ALL
SELECT 'underscore' FROM dual;
```

---

## 🧰 CRUD API (C# / .NET)

**🧠 Requires:** Visual Studio Community or Visual Studio Code  
**🎯 Objective:** Develop a RESTful **Customer API** in .NET (C#), storing all data **in memory** and applying a **layered architecture**.

### 🧱 Context
The fictional company **ACME Solutions** needs a lightweight API to manage customers during internal testing.  
No external database should be used — all data must be stored **only in memory (cache)** and will be lost once the application stops.

---

### 🧩 Tasks
1. Understand the base code and ensure it runs correctly.  
2. Refactor the project to apply a **layered architecture**, separating responsibilities:
   - **Controller:** Handles HTTP requests and responses.  
   - **Service:** Contains the business logic and in-memory data handling.  
   - **Model:** Defines entities and DTOs.  

3. Implement or adjust the following endpoints:
   - `GET /api/customers` – List all customers.  
   - `GET /api/customers/{id}` – Get a customer by ID.  
   - `POST /api/customers` – Create a new customer.  
   - `PUT /api/customers/{id}` – Update an existing customer.  
   - `DELETE /api/customers/{id}` – Delete a customer.  

4. Add **basic validations:**
   - Name is required and must have at least **3 characters**.  
   - Email is required, must be **valid and unique**.  

5. Create a **README.md file** including:
   - Instructions on how to run the project (`dotnet run`).  
   - Explanation of the folder structure and layers.  
   - List of endpoints and example requests.  

---

### 📤 Deliverables
- Functional, **layered API project**.  
- A clear and concise **README.md** file with setup instructions and structure explanation.  

🔗 **Base project:** [https://github.com/ERRO202/customer-api-test](https://github.com/ERRO202/customer-api-test)

---

### ✅ Final Step
Please, at the end of your test, **upload the projects organized in separate folders** to your **GitHub** and **share the link** with us.
