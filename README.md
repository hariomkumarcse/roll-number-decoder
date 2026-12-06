# Roll Number Decoder

> A full-stack Java web application that decodes a 13-digit college roll number into the admission year, college, branch, serial number and admission type (Regular / Lateral).

**Live demo:** https://roll-number-decoder-production.up.railway.app/

[![Java](https://img.shields.io/badge/Java-17%2B-orange)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Backend-brightgreen)](https://spring.io/projects/spring-boot)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-Templates-green)](https://www.thymeleaf.org/)
[![Maven](https://img.shields.io/badge/Maven-Build-red)](https://maven.apache.org/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-blue)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-Educational-lightgrey)](#license)

---

## About the Project

Many colleges generate roll numbers in a fixed format, where each part of the number carries information. **Roll Number Decoder** takes a roll number, validates it, splits it into its parts and shows what each part means.

The project started as a Core Java program and was rebuilt as a Spring Boot web application with a MySQL database and a Thymeleaf web interface.

---

## Roll Number Format

A roll number is exactly **13 digits**:

```text
2402920100075
```

| Positions | Digits | Meaning        | Example | Decoded                                  |
| --------- | ------ | -------------- | ------- | ---------------------------------------- |
| 1-2       | 2      | Admission year | `24`    | 2024                                     |
| 3-6       | 4      | College code   | `0292`  | 292 - MIT Meerut                         |
| 7-9       | 3      | Branch code    | `010`   | 10 - Computer Science & Engineering (Core) |
| 10-13     | 4      | Serial number  | `0075`  | 75                                       |

```text
┌────┬──────┬─────┬──────┐
│ 24 │ 0292 │ 010 │ 0075 │
└────┴──────┴─────┴──────┘
  │      │      │      │
  │      │      │      └── Serial number
  │      │      └───────── Branch code
  │      └──────────────── College code
  └─────────────────────── Admission year (20YY)
```

### Admission type

* Serial number **below 9001** → `Regular`
* Serial number **9001 or above** → `Lateral`

Example: `2402920109005` → serial `9005` → **Lateral** entry.

### Supported codes

| Type    | Code | Name                                       |
| ------- | ---- | ------------------------------------------ |
| College | 292  | MIT Meerut                                 |
| Branch  | 10   | Computer Science & Engineering (Core)      |
| Branch  | 153  | Artificial Intelligence & Machine Learning |
| Branch  | 154  | Data Science                               |

Any other college or branch code is still decoded and shown as `Unknown College` / `Unknown Branch`.

---

## Features

* Decode a roll number from the web page
* Input validation: empty input, non-digit characters and wrong length are rejected with a clear message
* REST API that returns the decoded result as JSON
* Every search (successful or failed) is saved to MySQL
* Home page shows the 10 most recent searches
* About page
* Global exception handling for the REST API (clean JSON errors, no raw Java stack traces)
* Unit tests with JUnit 5 and Mockito

---

## Technology Stack

| Layer       | Technology                                  |
| ----------- | ------------------------------------------- |
| Language    | Java 17+                                    |
| Framework   | Spring Boot (Spring Web / MVC)              |
| Persistence | Spring Data JPA, Hibernate                  |
| Database    | MySQL                                       |
| Frontend    | Thymeleaf templates, HTML5, CSS3            |
| Build       | Maven                                       |
| Testing     | JUnit 5, Mockito                            |
| Deployment  | Railway                                     |
| Tools       | Eclipse IDE, VS Code, Git, GitHub, Postman  |

---

## Architecture

```text
Browser
   │
   ▼
Controllers ── RollNumberViewController (Thymeleaf pages)
   │           RollNumberApiController  (REST JSON)
   ▼
Service ────── RollNumberDecoderService / RollNumberDecoderServiceImpl
   │           (validation + decoding logic)
   ▼
Constants ──── CollegeCodes, BranchCodes (code → name lookup)
   │
   ▼
Repository ─── RollNumberSearchLogRepository (Spring Data JPA)
   │
   ▼
MySQL ──────── roll_number_search_log table
```

---

## Repository Structure

```text
roll-number-decoder/
│
├── full_stack/                         # Spring Boot application
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/hariom/rolldecoder/
│       │   │   ├── RollDecoderApplication.java
│       │   │   ├── controller/
│       │   │   │   ├── RollNumberApiController.java
│       │   │   │   └── RollNumberViewController.java
│       │   │   ├── service/
│       │   │   │   ├── RollNumberDecoderService.java
│       │   │   │   └── impl/RollNumberDecoderServiceImpl.java
│       │   │   ├── repository/
│       │   │   │   └── RollNumberSearchLogRepository.java
│       │   │   ├── model/
│       │   │   │   ├── constants/   (CollegeCodes.java, BranchCodes.java)
│       │   │   │   ├── dto/         (DecodedRollNumberDto.java)
│       │   │   │   └── entity/      (RollNumberSearchLog.java)
│       │   │   └── exception/
│       │   │       ├── GlobalExceptionHandler.java
│       │   │       └── InvalidRollNumberException.java
│       │   └── resources/
│       │       ├── application.properties
│       │       ├── static/css/style.css
│       │       └── templates/
│       │           ├── index.html
│       │           ├── result.html
│       │           ├── about.html
│       │           └── fragments/layout.html
│       └── test/java/com/hariom/rolldecoder/
│           └── RollNumberDecoderServiceImplTest.java
│
├── legacy/
│   └── core-java/src/in/ac/mitmeerut/  # Original Core Java version (v1.0.0)
│       ├── analytics/
│       ├── main/
│       └── student/
│
├── .gitignore
└── README.md
```

---

## Web Pages

| Method | URL       | Description                                       |
| ------ | --------- | ------------------------------------------------- |
| GET    | `/`       | Home page with the input form and recent searches |
| POST   | `/decode` | Decodes the submitted roll number, shows result   |
| GET    | `/about`  | About page                                        |

---

## REST API

### Decode a roll number

```http
GET /api/roll/{rollNumber}
```

Example:

```http
GET /api/roll/2402920100075
```

Response `200 OK`:

```json
{
  "rollNumber": "2402920100075",
  "yearOfAdmission": 24,
  "fullYear": 2024,
  "collegeCode": 292,
  "collegeName": "MIT Meerut",
  "branchCode": 10,
  "branchName": "Computer Science & Engineering (Core)",
  "serialNumber": 75,
  "admissionType": "Regular"
}
```

### Error response

Invalid input returns `400 Bad Request`:

```http
GET /api/roll/12345
```

```json
{
  "timestamp": "2026-12-06T15:48:00.000",
  "message": "Roll number must be exactly 13 digits long (got 5)."
}
```

| Case                  | Message                                             |
| --------------------- | --------------------------------------------------- |
| Empty input           | `Roll number must not be empty.`                    |
| Letters or symbols    | `Roll number must contain digits only.`             |
| Not 13 digits         | `Roll number must be exactly 13 digits long (got N).` |
| Any unexpected error  | `500` - `Something went wrong while decoding the roll number.` |

---

## Database

The application stores every search in one table, created automatically by Hibernate (`spring.jpa.hibernate.ddl-auto=update`).

**Table: `roll_number_search_log`**

| Column           | Type         | Description                          |
| ---------------- | ------------ | ------------------------------------ |
| `id`             | BIGINT (PK)  | Auto-increment ID                    |
| `roll_number`    | VARCHAR(32)  | The roll number that was searched    |
| `searched_at`    | DATETIME     | Time of the search                   |
| `successful`     | BOOLEAN      | Whether decoding succeeded           |
| `failure_reason` | VARCHAR(255) | Error message if decoding failed     |

College and branch names are not stored in the database. They come from `CollegeCodes` and `BranchCodes` in the code.

---

## Testing

Unit tests are in `RollNumberDecoderServiceImplTest` (JUnit 5 + Mockito). They cover:

* Valid regular roll number
* Lateral-entry roll number
* Wrong length
* Non-numeric input
* Empty input
* Unknown college and branch codes (graceful fallback)

Run them with:

```bash
cd full_stack
mvn test
```

---

## Running Locally

### Requirements

* JDK 17 or newer
* Maven
* MySQL running on `localhost:3306`
* Git

### Steps

1. Clone the repository:

```bash
git clone https://github.com/hariomkumarcse/roll-number-decoder.git
cd roll-number-decoder/full_stack
```

2. Open `src/main/resources/application.properties` and set your own MySQL username and password:

```properties
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/rolldecoder?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.thymeleaf.cache=false
```

The `rolldecoder` database is created automatically if it does not exist.

3. Run the application:

```bash
mvn spring-boot:run
```

4. Open http://localhost:8080 in your browser.

> **Security note:** Never commit real database passwords to GitHub. For production, read credentials from environment variables (for example `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`) and set them in your hosting dashboard.

---

## Deployment

The application is deployed on **Railway**:

https://roll-number-decoder-production.up.railway.app/

---

## Project History

| Version  | Stage       | Description                                                  |
| -------- | ----------- | ------------------------------------------------------------ |
| `v1.0.0` | Core Java   | Original roll number decoder (kept in `legacy/core-java/`)   |
| `v2.0.0` | Spring Boot | Spring Boot + MySQL + Thymeleaf web application (`full_stack/`) |

The legacy Core Java version is kept for reference. The Spring Boot version ports its logic (college code `292`, branch codes `10` / `153` / `154`) into lookup tables so more colleges and branches can be added easily.

---

## Future Improvements

* [ ] Move college and branch codes from code into database tables
* [ ] Support more colleges and branches
* [ ] Read database credentials from environment variables
* [ ] Swagger / OpenAPI documentation
* [ ] Integration tests for the controllers
* [ ] Docker support
* [ ] Rate limiting and an admin view for search history

---

## Contributing

This is a personal learning project. Suggestions and improvements are welcome.

```bash
git clone https://github.com/hariomkumarcse/roll-number-decoder.git
git switch -c feature/your-feature-name
```

Make your changes, test them, commit, and open a pull request.

---

## License

This project is intended for educational purposes. A formal open-source license may be added later.

---

## Author

**Hariom Kumar** - Computer Science Engineering student
Java | Spring Boot | SQL | Git | Full-Stack Development

GitHub: https://github.com/hariomkumarcse

**Repository:** https://github.com/hariomkumarcse/roll-number-decoder