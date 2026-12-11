# STUDENT MANAGEMENT REST API USING SPRING BOOT

## Assignment Report

**Submitted By:** Sabbir Mohatab
**Department:** Information and Communication Technology (ICT)
**University:** Mawlana Bhashani Science and Technology University (MBSTU)

**Course Title:** [Software Engineering Project Management and Lab](https://canvaslite.instructure.com/courses/9174)
**Student ID:**  IT24038\


---

# 1. Introduction

The Student Management REST API is a simple web application developed using Java and the Spring Boot framework. The main purpose of this project is to manage student information through RESTful API endpoints.

The application provides five basic CRUD (Create, Read, Update, Delete) operations. Users can add new students, retrieve all student records, search for a student using their ID, update existing information, and delete student records.

The application uses Spring Web to develop REST APIs and an ArrayList to store student information temporarily. Postman is used to test the API endpoints.

# 2. Objectives

The main objectives of this assignment are:

1. To understand the fundamentals of RESTful web services.
2. To create a Spring Boot application using Maven.
3. To develop REST API endpoints using `@RestController`.
4. To implement CRUD operations using HTTP methods.
5. To handle JSON request and response data.
6. To test REST APIs using Postman.

# 3. Technologies Used

| Technology    | Purpose                         |
| ------------- | ------------------------------- |
| Java          | Programming language            |
| Spring Boot   | Application framework           |
| Spring Web    | REST API development            |
| Maven         | Dependency management and build |
| IntelliJ IDEA | Development environment         |
| Postman       | API testing                     |
| ArrayList     | Temporary data storage          |

# 4. Project Structure

The project follows a simple layered structure.

```text
StudentManagementAPI/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/studentapi/
│       │       ├── StudentApiApplication.java
│       │       ├── model/
│       │       │   └── Student.java
│       │       └── controller/
│       │           └── StudentController.java
│       │
│       └── resources/
│           └── application.properties
│
├── pom.xml
└── README.md
```

### Description of Main Files

- **StudentApiApplication.java:** Main entry point of the Spring Boot application.
- **Student.java:** Defines the student information, including ID, name, email, department, and semester.
- **StudentController.java:** Handles HTTP requests and implements CRUD operations.
- **application.properties:** Contains application configuration.
- **pom.xml:** Contains Maven dependencies and project configuration.

# 5. Student Information Model

The Student model contains the following attributes:

| Attribute  | Data Type | Description           |
| ---------- | --------- | --------------------- |
| id         | Long      | Unique student ID     |
| name       | String    | Student name          |
| email      | String    | Student email address |
| department | String    | Student department    |
| semester   | String    | Current semester      |

# 6. REST API Endpoints

The application provides five REST API endpoints.

| HTTP Method | Endpoint             | Description                |
| ----------- | -------------------- | -------------------------- |
| POST        | `/api/students`      | Add a new student          |
| GET         | `/api/students`      | Retrieve all students      |
| GET         | `/api/students/{id}` | Retrieve a student by ID   |
| PUT         | `/api/students/{id}` | Update student information |
| DELETE      | `/api/students/{id}` | Delete a student           |

### 6.1 Add a Student (POST)

This endpoint adds a new student to the application.

**URL:** `http://localhost:8080/api/students`

**Request Body:**

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

### 6.2 View All Students (GET)

This endpoint retrieves all available student records.

**URL:** `http://localhost:8080/api/students`

### 6.3 View Student by ID (GET)

This endpoint retrieves a particular student using their unique ID.

**URL:** `http://localhost:8080/api/students/101`

### 6.4 Update Student (PUT)

This endpoint updates the information of an existing student.

**URL:** `http://localhost:8080/api/students/101`

**Request Body:**

```json
{
  "name": "Rahim Ahmed",
  "email": "rahim.new@gmail.com",
  "department": "ICT",
  "semester": "6th"
}
```

### 6.5 Delete Student (DELETE)

This endpoint deletes a student using their ID.

**URL:** `http://localhost:8080/api/students/101`

# 7. Implementation of CRUD Operations

The application uses the `@RestController` annotation to create RESTful endpoints.

The following Spring Boot annotations are used:

- `@RestController`: Defines a REST controller.
- `@RequestMapping`: Defines the common API URL.
- `@PostMapping`: Handles POST requests.
- `@GetMapping`: Handles GET requests.
- `@PutMapping`: Handles PUT requests.
- `@DeleteMapping`: Handles DELETE requests.
- `@PathVariable`: Extracts values from URL paths.
- `@RequestBody`: Receives JSON request data.

An ArrayList is used to store student objects during application execution. The controller performs the required operations on the collection.

# 8. API Testing Using Postman

Postman is used to verify that all five API operations work correctly.

The following test cases are included:

| Test Case          | HTTP Method | Expected Result                |
| ------------------ | ----------- | ------------------------------ |
| Add student        | POST        | Student information is saved   |
| View all students  | GET         | List of students is returned   |
| View student by ID | GET         | Specific student is returned   |
| Update student     | PUT         | Student information is updated |
| Delete student     | DELETE      | Student record is deleted      |

### Postman Testing Screenshots

**Screenshot 1: Add Student (POST)**

[Insert Postman screenshot here]

**Screenshot 2: View All Students (GET)**

[Insert Postman screenshot here]

**Screenshot 3: View Student by ID (GET)**

[Insert Postman screenshot here]

**Screenshot 4: Update Student (PUT)**

[Insert Postman screenshot here]

**Screenshot 5: Delete Student (DELETE)**

[Insert Postman screenshot here]

# 9. Expected Results

After successful implementation, the application should be able to:

1. Add new student information.
2. Display all available student records.
3. Search for individual students using their IDs.
4. Update existing student information.
5. Delete student records.

The application demonstrates how RESTful web services can be developed using Spring Boot and tested through Postman.

# 10. Conclusion

In this assignment, I learned how to develop a Student Management REST API using Java Spring Boot. I implemented the five basic CRUD operations and understood how different HTTP methods work in RESTful web services.

I also learned how to create REST controllers, handle JSON data, manage student information using an ArrayList, and test API endpoints using Postman.

This project helped me understand the fundamentals of Spring Boot application development and provided practical experience in building RESTful web services.

# 11. References

1. GitHub Repository: [https://github.com/rahmanziaur/TestSpringREST](https://github.com/rahmanziaur/TestSpringREST)
2. Spring Boot Documentation: [https://docs.spring.io/spring-boot/](https://docs.spring.io/spring-boot/)
3. Spring Web Documentation: [https://docs.spring.io/spring-framework/reference/web/webmvc.html](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
4. Postman Documentation: [https://learning.postman.com/](https://learning.postman.com/)
5. Spring Initializr: [https://start.spring.io/](https://start.spring.io/)
