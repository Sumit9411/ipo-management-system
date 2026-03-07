# IPO Management System

A comprehensive web application for managing the end-to-end Initial Public Offering (IPO) lifecycle. Built with **Spring Boot**, **Spring MVC**, **Thymeleaf**, and **MySQL**, this system facilitates interactions between Administrators, Issuers (Companies), and Investors, ensuring a seamless process from IPO creation to lottery-based allotment.

## 📌 Project Overview

The IPO Management System automates the complex workflows involved in listing and subscribing to IPOs. It features role-based access control (RBAC), SEBI-aligned lottery allotment logic, simulated payment processing, and audit trails for compliance.

### Key Features

* **Role-Based Access Control (RBAC):** Secure login and distinct dashboards for Admin, Issuer, and Investor.
* **IPO Lifecycle Management:** Create, update (before open), open, close, and finalize IPOs.
* **Investor Services:** Self-registration, view IPO details, subscribe with category selection (Retail, NII, QIB), and cancel subscriptions.
* **Automated Allotment:** Logic for handling oversubscription using a verifiable lottery system (one-lot-per-applicant logic).
* **Refund Processing:** Automated calculation of refund amounts for non-allotted or partially allotted applicants.
* **Compliance & Auditing:** Comprehensive audit trails for all critical actions and generation of compliance reports.
* **Simulated Payments:** Training-mode payment gateway integration (Success/Failure toggle).

## 🛠️ Tech Stack

* **Language:** Java 17
* **Framework:** Spring Boot 3+ (Spring MVC, Spring Security, Spring Data JPA)
* **Template Engine:** Thymeleaf (Server-side rendering)
* **Database:** MySQL
* **Build Tool:** Maven
* **Styling:** CSS / HTML5

## 📂 Project Structure

The project is organized into a clean, layered architecture separating concerns between the Web, Service, and Data layers.

### Backend Structure (`src/main/java`)

```text
com.ipomanagement.ipo_management_system
├── config/                  # Configuration Layer
│   ├── SecurityConfig.java  # Spring Security (RBAC, Login)
│   └── WebMvcConfig.java    # Web configurations
│
├── controller/              # Web Layer (Handles HTTP Requests)
│   ├── AdminController.java        # Allotment, Audit, Closing IPOs
│   ├── AuthController.java         # Login, Registration
│   ├── IpoController.java          # Public IPO listing & details
│   ├── IssuerController.java       # Company & IPO management
│   └── SubscriptionController.java # Investor actions
│
├── domain/                  # Domain Model
│   ├── entity/              # Database Tables (User, Ipo, Subscription, etc.)
│   └── enums/               # Constants (Role, IpoStatus, InvestorCategory)
│
├── repository/              # Data Access Layer (Spring Data JPA)
│   └── [Entity]Repository.java
│
├── service/                 # Service Layer (Business Logic)
│   ├── admin/               # Allotment algorithms & Compliance reports
│   ├── auth/                # User authentication & registration logic
│   ├── company/             # Company profile management
│   ├── ipo/                 # IPO lifecycle rules (Open/Close validation)
│   └── subscription/        # Subscription validation & payment simulation
│
├── web/                     # Data Transfer Objects
│   └── form/                # Form classes for data binding (Input validation)
│
└── util/                    # Utilities
    └── RandomUtil.java      # Seeded random number generator for Lottery
