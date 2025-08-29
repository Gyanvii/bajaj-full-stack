🚀 Bajaj BFHL – Spring Boot (Java)

REST API implementation for the BFHL Assignment using Java 17, Spring Boot 3, and Maven.
This service processes an input JSON array of strings and categorizes them into numbers, alphabets, and special characters, while also generating additional insights like concatenated strings and sums.

✨ Features

POST /bfhl
Accepts a JSON array of strings and returns:

🔢 Odd Numbers / Even Numbers (as strings, based on numeric value)

🔠 Alphabets (pure alphabetic tokens, converted to uppercase)

🔣 Special Characters (symbols or mixed tokens, e.g., a1, %, @)

➕ Sum of numeric tokens (string, BigInteger-safe)

🔗 Concatenated String built from alphabetic characters only:

Characters taken in order across all alphabetic tokens

Result is reversed

Formatted with alternating caps (Upper → lower → Upper → …)

✅ is_success, user_id, email, roll_number

🛠️ Tech Stack

Java 17

Spring Boot 3.x

Spring Web

Spring Validation

Maven

(Optional) Swagger UI via springdoc-openapi-starter-webmvc-ui

📦 Package Structure
com.gyanvi.bajaj
 ├── controller
 ├── service
 ├── model
 └── BajajApplication.java

🚀 Getting Started
1. Clone the repository
git clone https://github.com/<owner>/<repo>.git
cd <repo>

2. Build the project
mvn clean install

3. Run the application
mvn spring-boot:run

4. Test the API

Endpoint: POST http://localhost:8080/bfhl

Request Body Example:

{
  "data": ["1", "2", "a", "b", "c", "@", "a1"]
}


Response Example:

{
  "is_success": true,
  "user_id": "your_user_id",
  "email": "your_email@example.com",
  "roll_number": "your_roll_number",
  "odd_numbers": ["1"],
  "even_numbers": ["2"],
  "alphabets": ["A", "B", "C"],
  "special_characters": ["@", "a1"],
  "sum": "3",
  "concat_string": "cBa"
}

📖 API Documentation

If Swagger is enabled, you can access interactive docs at:
👉 http://localhost:8080/swagger-ui.html

🤝 Contributing

Contributions, issues, and feature requests are welcome!
Feel free to open a pull request or raise an issue.

📜 License

This project is licensed under the MIT License.
