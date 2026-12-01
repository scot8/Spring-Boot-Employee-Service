# Spring Boot Employee Service

A Spring Boot app with an employee service and pages for login, orders and repairs.

## Structure

- `MainController.java` - web routes
- `services/Employee.java`, `services/EmployeeService.java` - employee model and service, injected into the controller
- `src/main/resources/static/` - `index.html` and `login.html`
- `src/main/resources/templates/` - `orders.html`, `repairs.html` and `empty.html`

## Run it

```bash
./mvnw spring-boot:run
```
