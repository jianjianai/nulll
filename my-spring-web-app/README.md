# My Spring Web App

This is a simple Spring Web application that demonstrates the basic structure and functionality of a Spring Boot project.

## Project Structure

```
my-spring-web-app
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── example
│   │   │           └── demo
│   │   │               ├── DemoApplication.java
│   │   │               └── controller
│   │   │                   └── HelloController.java
│   │   └── resources
│   │       ├── application.properties
│   │       └── static
│   └── test
│       └── java
│           └── com
│               └── example
│                   └── demo
│                       └── DemoApplicationTests.java
├── pom.xml
├── mvnw
├── mvnw.cmd
├── .mvn
│   └── wrapper
│       └── maven-wrapper.properties
├── .gitignore
└── README.md
```

## Getting Started

To run the application, you can use the following command:

```
./mvnw spring-boot:run
```

Make sure you have Java and Maven installed on your machine.

## Endpoints

- **GET /**: Returns a greeting message from the `HelloController`.

## Configuration

You can configure the application properties in the `src/main/resources/application.properties` file. This file allows you to set various settings such as server port and other configurations.

## Testing

The application includes a test class located at `src/test/java/com/example/demo/DemoApplicationTests.java` to ensure the functionality of the application.

## License

This project is licensed under the MIT License.