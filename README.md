# Item Management System (Spring Boot Edition)
## 📌 Project Overview
The **Item Management System** is a lightweight, modern web application designed to demonstrate the power of the **Spring Boot** ecosystem. It serves as a sophisticated template for data entry and persistence, focusing on a multi-layered architecture that ensures scalability and high maintainability.
## 🛠 Technical Architecture & Spring Concepts
The system leverages the latest Java enterprise standards to streamline development:
 * **Spring Boot Framework:** Provides a "convention over configuration" approach, allowing for rapid application development with an embedded **Apache Tomcat** server.
 * **Spring MVC (Model-View-Controller):** Adheres to a strict architectural pattern where:
   * **Model:** Represented by POJOs (Plain Old Java Objects) defining the data structure.
   * **View:** Handled via **JSP** and **CSS** for a clean, user-friendly graphical interface.
   * **Controller:** Managed by ItemController.java, which acts as the application's brain, routing HTTP requests and managing data flow.
 * **Service Layer:** A dedicated layer that decouples business logic from the web controller, promoting loose coupling.
 * **Lombok Integration:** Significantly reduces boilerplate code. By using annotations like @Data, @AllArgsConstructor, and @NoArgsConstructor, the project maintains a professional and highly readable codebase without manual getters, setters, or constructors.
 * **Externalized Configuration:** Utilizes application.properties to manage environmental settings, such as database credentials and server ports, ensuring the app is portable across different environments.
## 🗄 Data Persistence & Storage
 * **Spring JDBC:** Ensures secure and reliable communication between the Java backend and the data layer. It simplifies low-level JDBC tasks like opening connections and handling exceptions.
 * **MySQL Database:** Acts as the persistent storage engine, housing all registered item data in a structured relational format.
 * **Data Integrity:** Implements a structured flow from the client-side browser to the server-side database to ensure data is processed and stored without loss or corruption.
## 🏗 Design Philosophy
 * **Modular Framework:** Built with a multi-layered approach (Controller -> Service -> DAO) to ensure each component has a single responsibility.
 * **Loose Coupling:** The integration of Spring’s Dependency Injection ensures that components are not hard-coded to their dependencies, making the system easier to test and evolve.
 * **Professional Tooling:** Employs modern build tools and libraries to minimize manual coding and maximize architectural efficiency.
## 🚀 Setup & Execution
 1. **Database:** Configure a MySQL schema and update the application.properties file with your specific URL and credentials.
 2. **Build:** Use Maven or Gradle to resolve dependencies (including Spring Boot Starters and Lombok).
 3. **Launch:** Run the Spring Boot application class; the embedded server will host the application at localhost:8080.
