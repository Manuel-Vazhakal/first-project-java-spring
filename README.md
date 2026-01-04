# Task 1: First Spring Boot Application

## Description
This project was created for the Spring Framework Apps course. It demonstrates two ways of handling HTTP requests in Spring Boot:
1. Returning a simple text response body.
2. Returning a dynamic HTML view using Thymeleaf and static resources (images).

## Technologies
- Java
- Spring Boot
- Thymeleaf
- Maven

## How to Run
1. Open the project in IntelliJ IDEA.
2. Run `FirstProjectJavaSpringApplication`.
3. Verify that the application has started correctly in the console (as shown below).

![Console Output](screenshot/Run.png)

4. Open a browser and navigate to the URLs described in the Use Cases section.

## Use Cases

### Case 1: Simple Text Response
- **URL:** `http://localhost:8080/`
- **Method:** GET
- **Description:** This endpoint uses the `@ResponseBody` annotation to return a direct string message.

![Text Response Screenshot](screenshot/TextResponse.png)

### Case 2: Dynamic Greeting Page
- **URL:** `http://localhost:8080/greeting?name=Vistula`
- **Method:** GET
- **Description:** This endpoint uses the MVC pattern. It accepts a `name` parameter (defaults to "World" if missing) and renders the `greeting.html` template displaying the Vistula logo.

![Greeting Page Screenshot](screenshot/GreetingPage.png)