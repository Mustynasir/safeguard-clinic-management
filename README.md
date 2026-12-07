
# Safeguard Clinic Management System

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Development-orange?style=for-the-badge)

## Project Overview

Safeguard Clinic Management System is a web-based healthcare
management application designed to streamline clinical,
administrative and financial operations within healthcare
facilities.

The system integrates patient management, clinical consultations,
pharmacy operations, healthcare billing and health insurance
management into a centralized platform.

## Project Objectives

- Digitize healthcare facility operations.
- Improve patient records management.
- Streamline clinical and administrative workflows.
- Support accurate healthcare billing.
- Improve pharmacy inventory management.
- Implement secure, role-based access to healthcare information.

## Core Modules

### 1. Patient Management

- Patient registration
- Unique patient identification numbers
- Patient demographic information
- Patient records and visit history
- Patient insurance management

### 2. Appointment and Queue Management

- Appointment scheduling
- Patient queue management
- Consultation workflow
- Patient visit tracking

### 3. Clinical Management

- Vital signs recording
- Nursing notes
- Doctor consultations
- Clinical documentation
- Ophthalmology workflows
- Electronic prescriptions

### 4. Pharmacy Management

- Medicine registration
- Medicine batch management
- Inventory and stock movements
- Prescription dispensing
- Dispensing history
- Pharmacy billing

### 5. Billing and Payments

- Invoice generation
- Patient billing
- Pharmacy invoice generation
- Payment recording
- Receipt generation
- Payment history

### 6. Health Insurance Management

- Health Maintenance Organizations (HMOs)
- National Health Insurance Authority (NHIA) workflows
- Corporate insurance plans
- Patient insurance enrollment
- Coverage percentages and co-payments
- Authorization and referral requirements

### 7. User and Access Management

- Role-based access control (RBAC)
- Permission-based authorization
- Authentication
- Protected application routes
- Unauthorized access prevention

### 8. Reporting and Administration

- Administrative dashboard
- Operational reports
- Financial reports
- Staff earnings reporting
- Departmental management

## Technology Stack

| Component | Technology |
|-----------|------------|
| Backend | PHP 8.2 |
| Framework | Laravel 12 |
| Frontend | Blade, Bootstrap 5 |
| Client-side scripting | JavaScript |
| Database | MySQL |
| ORM | Laravel Eloquent |
| Authentication | Laravel Authentication |
| Authorization | Custom Role-Based Access Control |
| Dependency Management | Composer |
| Deployment | cPanel Shared Hosting |
| Version Control | Git and GitHub |

## System Architecture

The application follows Laravel's Model-View-Controller
(MVC) architectural pattern.

```mermaid
flowchart TD
    A[Healthcare Staff] --> B[Web Application]
    B --> C[Authentication]
    C --> D[Role and Permission Middleware]
    D --> E[Laravel Controllers]
    E --> F[Business Logic]
    F --> G[Eloquent Models]
    G --> H[(MySQL Database)]
    E --> I[Blade Views]
    I --> A
```

## Healthcare Workflow

```mermaid
flowchart TD
    A[Patient Registration] --> B[Appointment or Queue]
    B --> C[Vital Signs and Nursing]
    C --> D[Doctor Consultation]
    D --> E[Prescription]
    E --> F[Pharmacy Dispensing]
    F --> G[Invoice Generation]
    G --> H[Payment]
    H --> I[Receipt]
```

## User Roles

| Role | Primary Responsibilities |
|------|--------------------------|
| Administrator | System administration and access management |
| Doctor | Consultations and prescriptions |
| Nurse | Vital signs and nursing documentation |
| Receptionist | Registration, appointments and billing |
| Pharmacist | Medication dispensing and inventory |

## Security and Privacy

The project incorporates security mechanisms including:

- Authentication and session management
- Role-based access control
- Permission middleware
- Protected routes
- Server-side authorization
- Database access through Laravel Eloquent

This public repository is intended for professional portfolio
and demonstration purposes.

Production credentials, real patient records, confidential
healthcare information and institutional data are not included.

Any demonstration data will be fictional.

## Project Status

The application is under active development and testing.

Development and testing activities include:

- Patient registration
- Clinical consultation workflows
- Prescription management
- Pharmacy dispensing
- Pharmacy invoice generation
- Payment recording
- Role-based authorization

Additional modules and improvements are being developed.


## Application Screenshots

The following screenshots demonstrate the application's
interface and healthcare management workflows.

Sensitive information has been redacted for privacy.

### Login Interface

![Login](screenshots/01-login.png)

### Administrator Dashboard

![Dashboard](screenshots/02-administrator-dashboard.png)

### Patient Management

![Patients](screenshots/03-patient-management.png)

### Patient Registration

![Registration](screenshots/04-patient-registration.png)

### Appointment Scheduling

![Appointments](screenshots/05-appointment-scheduling.png)

### Doctor Consultation Worklist

![Consultations](screenshots/06-doctor-consultation-worklist.png)

### Electronic Prescription Management

![Prescriptions](screenshots/07-prescription-management.png)

### Pharmacy Management

![Pharmacy](screenshots/08-pharmacy-management.png)

### Medicine Inventory Detail

![Inventory](screenshots/09-medicine-inventory-detail.png)

### Billing and Invoice Creation

![Billing](screenshots/10-create-invoice.png)

### Health Insurance Providers

![Insurance](screenshots/11-insurance-providers.png)

### Reports and Analytics

![Reports](screenshots/12-reports-and-analytics.png)

### Staff and Role Management

![Staff](screenshots/13-staff-role-management.png)

### System Settings

![Settings](screenshots/14-system-settings.png)

### Dark Mode Dashboard

![Dark Mode](screenshots/15-dark-mode-dashboard.png)


## Installation

Installation instructions will be provided when a sanitized
demonstration version of the source code is available.

## Developer

**Mustapha Muhammad Nasir**

Software Developer | Healthcare IT Specialist

B.Sc. Computer Science

Technical expertise:

- PHP and Laravel
- MySQL and database design
- REST API integration
- Healthcare information systems
- Web application deployment
- Technical support

GitHub: https://github.com/Mustynasir

## Repository Purpose

This repository demonstrates practical experience in healthcare
software development, database design, application architecture,
clinical workflow implementation and software deployment.

---

*Building practical technology solutions for healthcare.*
