# Expense Tracker
Live Demo: https://https://expense-tracker-j8my.onrender.com
A full-stack web application to record daily expenses and understand where your money goes.

## Features

- Add and delete expenses (title, amount, category)
- Category-wise spending summary with percentage bars
- "This Month" spending total
- Data stored permanently in a database
- Keyboard-friendly form (press Enter to move to the next field)
- Responsive design for mobile and desktop

## Tech Stack

- Frontend: HTML, CSS, JavaScript
- Backend: Java, Spring Boot, Spring Data JPA
- Database: H2 (file-based)
- Build Tool: Maven

## REST API

- GET /api/expenses : get all expenses
- POST /api/expenses : add a new expense
- DELETE /api/expenses/{id} : delete an expense

## How to Run

1. Install JDK 21 or higher
2. Clone the repository: git clone https://github.com/vaishnavitechdev-jpg/expense-tracker.git
3. Go into the folder: cd expense-tracker
4. Run the app: .\mvnw spring-boot:run (Windows) or ./mvnw spring-boot:run (Mac/Linux)
5. Open http://localhost:8080 in your browser

## Author

Vaishnavi M
GitHub: https://github.com/vaishnavitechdev-jpg