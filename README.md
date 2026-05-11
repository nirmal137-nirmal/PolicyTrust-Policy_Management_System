# 🛡️ PolicyTrust — Insurance Policy Management System

> A full-stack insurance policy management platform built with Spring Boot, MySQL, and Thymeleaf — designed to streamline customer onboarding, scheme administration, policy lifecycle management, claim handling, and feedback tracking.

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Modules](#modules)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Database Design](#database-design)
- [API Overview](#api-overview)
- [Artifacts](#artifacts)
- [Contributing](#contributing)
- [License](#license)

---

## About the Project

**PolicyTrust** is a trusted insurance provider platform that automates key business operations across policy management, claims, and customer engagement. The system is built to serve both customers and administrators, providing a clean interface for managing insurance schemes, policies, payments, and feedback — all in one place.

---

## Modules

### 1. 👤 Customer Management
- Onboard new customers with auto-generated unique Customer IDs
- Update customer contact details (phone, email, address)
- Deactivate customer profiles while retaining historical records
- View full transaction history — claims, payments, and active policies

### 2. 📦 Scheme Management
- Create new insurance schemes with eligibility criteria, benefits, and terms
- Update existing scheme details (benefits, eligibility, etc.)
- Deactivate discontinued schemes while preserving historical data
- View all customers enrolled in a specific scheme

### 3. 📄 Policy Management
- Create policies with full details:
  - Policy ID, start date, premium amount, maturity amount
  - Number of years, policy status (`active` / `inactive` / `closed`)
  - Annuity term (`quarterly` / `half-yearly` / `annual` / `one-time`)
  - Linked customer and scheme
- Update policy terms, premiums, and status
- Close matured or terminated policies
- View detailed policy info including payment history and claims

### 4. 📝 Claim Management
- Register new claims with claim ID, date, description, amount, and status (`pending` / `paid` / `rejected`)
- Update claim details and status transitions
- View detailed claim history linked to each policy

### 5. 💬 Feedback Management
- Customers can submit ratings and comments on enrolled schemes
- Update previously submitted feedback
- Automatic acknowledgment message sent on feedback submission
- Administrators can mark feedback as `Reviewed`, `In Progress`, or `Resolved`

---

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Backend    | Java, Spring Boot                   |
| ORM        | Spring Data JPA (Hibernate)         |
| REST API   | Spring Boot REST Services           |
| Database   | MySQL                               |
| Frontend   | Thymeleaf (server-side templating)  |
| Build Tool | Maven                               |

---

## Project Structure

```
policytrust/
├── src/
│   ├── main/
│   │   ├── java/com/policytrust/
│   │   │   ├── controller/        # REST & MVC Controllers
│   │   │   ├── service/           # Business Logic Layer
│   │   │   ├── repository/        # Spring Data JPA Repositories
│   │   │   ├── model/             # Entity Classes
│   │   │   └── dto/               # Data Transfer Objects
│   │   └── resources/
│   │       ├── templates/         # Thymeleaf HTML Templates
│   │       ├── static/            # CSS, JS, Images
│   │       └── application.properties
├── pom.xml
└── README.md
```

---

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.8+
- MySQL 8.0+

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/policytrust.git
   cd policytrust
   ```

2. **Configure the database**

   Create a MySQL database:
   ```sql
   CREATE DATABASE policytrust_db;
   ```

   Update `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/policytrust_db
   spring.datasource.username=your_mysql_username
   spring.datasource.password=your_mysql_password
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   ```

3. **Build and run**
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

4. **Access the application**

   Open your browser and navigate to:
   ```
   http://localhost:8080
   ```

---

## Database Design

Key entities and their relationships:

| Entity     | Key Fields                                                              |
|------------|-------------------------------------------------------------------------|
| Customer   | customer_id (PK), name, email, phone, address, registration_date, status |
| Scheme     | scheme_id (PK), name, description, eligibility, benefits, terms, status  |
| Policy     | policy_id (PK), customer_id (FK), scheme_id (FK), start_date, premium, maturity_amount, years, status, annuity_term |
| Claim      | claim_id (PK), policy_id (FK), date, description, amount, status         |
| Payment    | payment_id (PK), policy_id (FK), amount, payment_date, payment_type      |
| Feedback   | feedback_id (PK), customer_id (FK), scheme_id (FK), rating, comments, status |

---

## API Overview

| Method | Endpoint                          | Description                      |
|--------|-----------------------------------|----------------------------------|
| POST   | `/api/customers`                  | Register a new customer          |
| PUT    | `/api/customers/{id}`             | Update customer details          |
| PATCH  | `/api/customers/{id}/deactivate`  | Deactivate a customer            |
| GET    | `/api/customers/{id}/history`     | View customer transaction history|
| POST   | `/api/schemes`                    | Create a new scheme              |
| GET    | `/api/schemes/{id}/customers`     | View customers in a scheme       |
| POST   | `/api/policies`                   | Create a new policy              |
| PUT    | `/api/policies/{id}`              | Update policy details            |
| PATCH  | `/api/policies/{id}/close`        | Close a policy                   |
| POST   | `/api/claims`                     | File a new claim                 |
| PATCH  | `/api/claims/{id}/status`         | Update claim status              |
| POST   | `/api/feedback`                   | Submit feedback                  |
| PUT    | `/api/feedback/{id}`              | Update feedback                  |
| PATCH  | `/api/feedback/{id}/status`       | Update feedback review status    |

---

## Artifacts

The following design artifacts are maintained in the `/docs` directory:

- [ ] Wireframes
- [ ] Database Design (ER Diagram)
- [ ] Use Case Diagram
- [ ] Class Diagram

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

> Built with ❤️ for PolicyTrust — Simplifying insurance, one policy at a time.
