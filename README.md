# Rentevo – Rental and Contract Management Platform

## Description
Rentevo is a digital platform designed to manage rental properties, contracts, and tenant-landlord interactions.

The system allows property owners to publish listings and manage their assets, while tenants can access properties, manage their contracts, and interact with landlords. It includes features such as notifications, issue reporting, and contract tracking.

---

## Project Objectives
- Simplify rental property and contract management.
- Provide transparency between landlords and tenants.
- Enable digital contract handling and tracking.
- Improve communication and issue management.

---

## Role and Contribution
- Designed system architecture and data model.
- Developed initial proof-of-concept components.
- Defined workflows for contract and property management.
- Contributed to technical decisions regarding system design.

---

## System Architecture

The system follows a modular client-server architecture:

Frontend:
- User interface for landlords and tenants.

Backend:
- API for managing users, properties, contracts, and notifications.

Database:
- Stores structured data related to users, contracts, and properties.

Optional Blockchain Layer:
- Used conceptually for contract validation and integrity.

Flow:
User → Frontend → Backend → Database / Blockchain

---

## Technologies Used
- Languages: JavaScript, Python
- Backend: Node.js
- Database: PostgreSQL
- Blockchain: Ethereum (conceptual)
- Version Control: Git

---

## Key Features
- User roles: landlord and tenant
- Property listing and management
- Digital contract creation and management
- Notifications system
- Issue reporting (e.g., damages, emergencies)
- Contract tracking and updates

---

## Data Model (Simplified)
- Users (Landlords / Tenants)
- Properties
- Contracts
- Reports / Incidents
- Notifications

Relationships:
- Landlords manage multiple properties.
- Tenants are linked to contracts.
- Contracts connect tenants and properties.
- Reports are associated with contracts or properties.

---

## Project Status
Academic project focused on architecture and system design.

Implementation was partially developed as a proof of concept.

---

## Future Improvements
- Full smart contract implementation
- Mobile application support
- Advanced notification system
- Payment integration
- Enhanced security and authentication

---

## Notes
This repository documents the architecture and design of the platform as part of an academic project.
