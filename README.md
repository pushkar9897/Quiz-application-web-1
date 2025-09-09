Quiz Application (Web)

    This is a full-stack Quiz Application built with:

Frontend: HTML, CSS, JavaScript

Backend: Spring Boot (Java, Maven)

Database: Configurable in Spring Boot (application.properties)

🚀 Features

    User login functionality
    
    Multiple quizzes (Java, Python, React, etc.)
    
    Timer-based quiz questions
    
    Score calculation with results page

Responsive UI

📂 Project Structure

    Quiz-application-web-1-main/
    │── quix-app/                # Frontend (HTML, CSS, JS, Images)
    │   ├── index.html
    │   ├── java-quiz.html
    │   ├── java-quiz.js
    │   ├── style.css
    │   └── images/
    │
    │── quiz/                    # Backend (Spring Boot Project)
    │   ├── src/main/java/com/genie/quiz/
    │   │   ├── QuizApplication.java
    │   │   ├── controller/      # REST Controllers
    │   │   ├── service/         # Business Logic
    │   │   ├── repo/            # JPA Repositories
    │   │   ├── entity/          # Database Entities
    │   │   └── config/          # Configurations
    │   ├── src/main/resources/
    │   │   └── application.properties
    │   └── pom.xml

⚡ Installation & Setup
🔹 Backend (Spring Boot)

Go to the backend folder:

    cd quiz


Build & run using Maven:

    ./mvnw spring-boot:run


Backend will start at:

    👉  http://localhost:8080

🔹 Frontend

Navigate to frontend folder:

    cd quix-app


Open index.html in browser
(Optional: Use Live Server extension in VS Code for auto reloads)

🖼️ Screenshots

(Add some screenshots of the quiz UI and results page here)

🛠️ Tech Stack

Frontend: HTML, CSS, JavaScript

Backend: Spring Boot, Spring MVC, Spring Data JPA

Database: MySQL / H2 (configurable)

Build Tool: Maven

🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.
