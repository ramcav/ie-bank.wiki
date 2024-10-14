# Welcome to IE Bank's official Wiki!

## Product Description

The software in question is a banking system that allows users to register, create an account, and keep track of their accounts. Furthermore, implementations outside of the product itself include: unit testing for the software, GitHub flow as the branch-based flow strategy, monitoring using Azure Insights, and more.

## Team Members

Ricardo Andres Mendez Cavalieri updated the current software version

## Assumptions and Constraints

### Assumptions

* The necessary IaaS, SaaS, and PaaS services are provided to guarantee deployment and success. This principally refers to Azure.

* The software will be continuously maintained and upgraded using the established CI/CD pipeline in this repository.

* Encryption and security protocols (e.g., SSL, data encryption, two-factor authentication) will be in place to protect user data.

* The system will be scalable to handle user growth without performance degradation.

* The system will comply with relevant regulations (e.g., GDPR, PCI DSS) for data protection and banking operations.

* Backup and disaster recovery mechanisms will prevent data loss and ensure system availability.

* Third-party integrations with payment gateways or financial systems will be supported as required.

* The system will maintain 24/7 availability with 99.9% uptime, leveraging Azure infrastructure.

### Constraints

The following requirements were set as constraints for a successful system deployment:

* The web application must show a home page when they enter the root URL of the current website.

* The web application must allow the user to add a new field into bank account data: country. The users must be able to submit the account country when they are creating a new account.

* The project must have a Software Requirements Specification document.

* Unit and functional tests must be used to test the backend API.

* GitHub flow must be set as the branch-based workflow strategy.

* Azure Application Insights must be used to enable monitoring of the application.

* The project must be deployed in the User Acceptance Testing (UAT) environment.

## Development and Version Control

The GitHub repository is structured into four distinct branches: main, frontend, backend, and infrastructure, each corresponding to a specific service (except for the main branch). Development work is carried out within the respective service branches.

A pull request (PR) strategy is employed to ensure code quality and stability. Developers create PRs to merge changes from the service branches into the protected main branch. This strategy ensures that code is thoroughly tested and requires merge conflicts to be solved to enforce quality. Once changes are merged into main, they are considered production-ready.

To test the holistic application, developers merge updates from main back into their respective service branches, ensuring that the services remain in sync with the latest stable version of the application. This cyclical process promotes continuous integration while maintaining a clean and reliable codebase. This is crucial, as code will only be considered production-ready (and mergeable) if it matches the current state of main.

## General System Description

### System Context

This wiki, despite describing a larger, whole entity—IE Bank—refers to a project that has different working parts. Thus, the software in this repository does not compose the complete software package. The system is divided into three main components: the backend, the frontend, and the infrastructure.

The backend will host an API that will handle the logic of the system, including the database reads and writes, and authentication, among other important tasks. These different tasks will each be handled through a respective endpoint. The frontend will serve as an interface for users to effectively interact with the backend, from an intuitive, graphical, perspective. Finally, the infrastructure will guarantee an effective deployment and maintenance of the code in both components.

### Infrastructure Architecture Design

![IE-BANK INFRASTRUCTURE ARCHITECTURE DESIGN](https://github.com/ramcav/ie-bank/blob/main/DIAGRAM_ARCHI.drawio.png?raw=true)

The proposed architecture leverages

### Environment Desgign

### Release Strategy

## Functional Requirements

## Non-functional Requirements

### Security

### Availability and Reliability

### Recoverability

### Business Continuity

### Cost Management

### System Maintenance and Support

## Software Modelling

### Use Case and Sequential Model

### Entity Relationship Diagram

### Data Flow Diagram

## Software Quality Assurance (SQA) requirements

### Test plan
