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

* The development costs must not exceed 3000 euros.

## Development and Version Control

The GitHub repository is structured into four distinct branches: main, frontend, backend, and infrastructure, each corresponding to a specific service (except for the main branch). Development work is carried out within the respective service branches.

A pull request (PR) strategy is employed to ensure code quality and stability. Developers create PRs to merge changes from the service branches into the protected main branch. This strategy ensures that code is thoroughly tested and requires merge conflicts to be solved to enforce quality. Once changes are merged into main, they are considered production-ready.

To test the holistic application, developers merge updates from main back into their respective service branches, ensuring that the services remain in sync with the latest stable version of the application. This cyclical process promotes continuous integration while maintaining a clean and reliable codebase. This is crucial, as code will only be considered production-ready (and mergeable) if it matches the current state of main.

You can see the flow of the CI/CD pipeline developed below:

![GH_FLOW](https://github.com/ramcav/ie-bank/blob/main/GITHUB.drawio.png?raw=true)

## General System Description

### System Context

This wiki, despite describing a larger, whole entity—IE Bank—refers to a project that has different working parts. Thus, the software in this repository does not compose the complete software package. The system is divided into three main components: the backend, the frontend, and the infrastructure.

The backend will host an API that will handle the logic of the system, including the database reads and writes, and authentication, among other important tasks. These different tasks will each be handled through a respective endpoint. The frontend will serve as an interface for users to effectively interact with the backend, from an intuitive, graphical, perspective. Finally, the infrastructure will guarantee an effective deployment and maintenance of the code in both components.

### Infrastructure Architecture Design

![IE-BANK INFRASTRUCTURE ARCHITECTURE DESIGN](https://github.com/ramcav/ie-bank/blob/main/DIAGRAM_ARCHI.drawio.png?raw=true)

#### Azure Subscription

The architecture is deployed within a single Azure Subscription identified by the subscription ID `e0b9cada-61bc-4b5a-bd7a-52c606726b3b`.

#### Development Environment (DEV)

##### App Service Plan (F1 Tier)

Estimated Cost: $0.00 (Free Tier)

- **Name:** `rmendez-asp-dev`
- **Resources:** 1 vCPU (shared) / 1 GB RAM. This is part of the Free Tier, where the compute resources are shared.

###### Hosted Services
- **Backend Service:** `rmendez-be-dev`
- **Frontend Service:** `rmendez-fe-dev`

Both services interact with each other and are hosted on the same app service plan.

##### Azure PostgreSQL Flexible Server (F1 Tier)

Estimated Cost: $0.00 (Free Tier)

- **Name:** `rmendez-db-dev`
- **Resources:** 1 vCPU / 2 GB RAM

This database is connected to the backend service to handle data storage needs for the development environment.

#### UAT Environment (User Acceptance Testing)

##### App Service Plan (B1 Tier)

Estimated Cost: $54.75 per month

- **Name:** `rmendez-asp-uat`
- **Resources:** 1 vCPU (dedicated) / 1.75 GB RAM. The B1 tier provides dedicated resources for better performance compared to the shared Free Tier.

###### Hosted Services
- **Backend Service:** `rmendez1-be-uat`
- **Frontend Service:** `rmendez1-fe-uat`

Both services interact with each other and are hosted on the same dedicated app service plan.

##### Azure PostgreSQL Flexible Server (B1 Tier)

Estimated cost: $12.41 per month

- **Name:** `rmendez-db-uat`
- **Resources:** 1 vCPU / 2 GB RAM

This database serves the UAT environment, connected to the backend service for data storage during testing.

##### Final Cost Estimate

The total estimated cost for the UAT environment is $67.16 per month, which includes the App Service Plan and the Azure PostgreSQL Flexible Server. Salaries for developers and other operational costs are not included in this estimate, as the project was made by a single full-stack developer. However, as an estimate, a full-stack developer salary (per hour) can range from 50 to 100 dollars, or even more. Thus, for a month, considering 5 hour days, 5 days a week, the cost can range from 5000 to  dollars to 10000 dollars. Despite this, the project was relatively simple, thus, the labor cost would be placed at around 3000 euros.

#### GitHub Integration

- **GitHub Account:** The architecture is connected to the GitHub account `ramcav` with the repository `ie-bank`.

The repository is organized into the following branches:
- **Main Branch:** For the production-ready code.
- **Frontend Branch:** For managing the frontend codebase.
- **Backend Branch:** For managing the backend API services.
- **Infrastructure Branch:** For managing infrastructure-as-code resources (Bicep) and deployment scripts.

This setup provides a clear separation between development and UAT environments, each with their respective backend, frontend, and database services. The use of different App Service Plans for development and UAT ensures resource allocation and scalability according to the needs of each environment. The PostgreSQL Flexible Servers provide reliable database services for both environments, tailored to the respective resource needs.

### Environment Design

The environment design is separated in three: local, development, and UAT. The local environment is used for development purposes, while the development and UAT environments are used for testing and deployment.

#### Local Environment

The local environment is used for development purposes and is set up on the developer's local machine. It is used to test code changes before pushing them to the development environment. The local environment uses the following configuration:

- **Variables:**
  - `DBHOST`: `localhost`
  - `DBNAME`: `ie-bank`
  - `ENV`: `local`
  - `FLASK_APP` : `app`
  - `FLASK_DEBUG` : `1`

#### Development Environment (ie-bank-backend-dev)

The development (ie-bank-backend-dev) environment is designed to provide a shared resource environment for developers to work on the backend and frontend services. The App Service Plan is part of the Free Tier, allowing developers to test and deploy their code without incurring additional costs. The Azure PostgreSQL Flexible Server is also part of the Free Tier, providing a cost-effective database solution for development purposes.

The name of the environment is `ie-bank-backend-dev`, because GitHub limits the ability to rename environments once they are created. It sames the same purpose, tho, for the development environment.

In terms of environment variables, it uses the following configuration:

- **Variables:**
  - `DBHOST`: `rmendez-db-dev.postgres.database.azure.com`
  - `DBNAME`: `rmendez-db-dev`
  - `ENV`: `dev`
  - `FLASK_APP` : `app`
  - `FLASK_DEBUG` : `1`

#### UAT Environment (ie-bank-backend-uat)

The User Acceptance Testing (UAT) environment is designed to provide a dedicated resource environment for testing the backend and frontend services. The App Service Plan is part of the B1 Tier, offering dedicated resources for better performance compared to the shared Free Tier. The Azure PostgreSQL Flexible Server is also part of the B1 Tier, providing a more robust database solution for UAT purposes.

In terms of environment variables, it uses the following configuration:

- **Variables:**
  - `DBHOST`: `rmendez-db-uat.postgres.database.azure.com`
  - `DBNAME`: `rmendez-db-uat`
  - `ENV`: `uat`
  - `FLASK_APP` : `app`
  - `FLASK_DEBUG` : `0``


#### Repository Level Secrets

The following repository-level secrets are used to manage sensitive information:

- **AZURE_CREDENTIALS:** The Azure service principal credentials used for GitHub Actions workflows.
- **DBUSER:** The username for the Azure PostgreSQL Flexible Server.
- **DBPASS:** The password for the Azure PostgreSQL Flexible Server.

### Release Strategy

The release strategy for the IE Bank Project is structured in 4 main stages: Local Development, Development and User Acceptance Testing (UAT), Production.

#### Local Development

The local development stage is where developers work on their local machines to develop and test new features or bug fixes. Developers create feature branches from the main branch, work on their changes, and test them locally. Once the changes are tested and ready, developers push their feature branches to the remote repository and create pull requests to merge them into the development branch.

#### Development

Once a feature branch is pushed to the remote repository, a corresponding github action flow is triggered. This flow runs unit tests and linters to ensure the code quality. If the tests pass, the feature branch and its contents get deployed to a development app service plan. The development environment is used for integration testing and to ensure that the new feature works as expected with the rest of the application.

#### User Acceptance Testing (UAT)

After the development branch is tested and approved, the changes are merged into the main branch. This triggers a github action flow that deploys the main branch to the UAT app service plan. The UAT environment is used for user acceptance testing, where stakeholders can test the new features and provide feedback. If the UAT testing is successful, the changes are ready to be deployed to the production environment.

#### Production

The release strategy for production code is still to be defined.

## Functional Requirements

### Create Account Objects

The system shall allow users to create account objects with the following attributes:

- **Account ID:** A unique identifier for the account object.
- **Account Name:** The name of the account holder.
- **Account Number:** The account number associated with the account.
- **Country:** The country where the account is registered. 
- **Balance:** The current balance of the account.
- **Currency:** The currency used for the account.
- **Status:** The status of the account (e.g., Active, Inactive).
- **Created At:** The date and time when the account was created.

The `country` attribute is a new field that is added to the account object. Users must be able to submit the account country when they are creating a new account. Furthermore, the system will automatically generate the account number as well as the account ID and Created At. The Status attribute will be set to Active by default.

### Update Account Objects

The system shall allow users to update account objects with the following attributes:

- **Account Name:** The name of the account holder.
- **Country:** The country where the account is registered.
- **Currency:** The currency used for the account.

### Delete Account Objects

The system shall allow users to delete account objects by providing the account ID.

### Retrieve Account Objects

The system shall allow users to retrieve account objects by providing the account ID. The system shall return the account object with all its attributes. Users can also retrieve all account objects in the system.

### Home Screen

The system shall display a home page when users enter the root URL of the website. The home page shall provide information about the bank and its services, as well as links to other pages of the website.

### Future Requirements

The following requirements are not implemented in the current version of the software but are considered for future development:

- **Transaction History:** The system shall allow users to view the transaction history of their accounts, including deposits, withdrawals, and transfers.
- **Account Statements:** The system shall allow users to generate account statements for a specific period, showing the account balance and transaction history.
- **Notifications:** The system shall send notifications to users for important events, such as low balance alerts, account updates, and security alerts.
- **Multi-Currency Support:** The system shall support multiple currencies for accounts, allowing users to hold balances in different currencies.
- **Authentication and Authorization:** The system shall implement user authentication and authorization mechanisms to secure user data and transactions.
- **Transfer Funds:** The system shall allow users to transfer funds between accounts, both within the bank and to external accounts.
- **Search and Filter:** The system shall provide search and filter functionality to help users find specific accounts or transactions quickly.
- **Generate Reports:** The system shall allow users to generate reports on account activity, balances, and trends for analysis and decision-making.
- **Filter Accounts by Status:** The system shall allow users to filter accounts by status (e.g., Active, Inactive) to view specific account types.
- **Export Data:** The system shall allow users to export account data and reports in different formats (e.g., CSV, PDF) for external use.
- **Soft Delete:** The system shall implement soft delete functionality to mark accounts as deleted without permanently removing them from the system.
- **Account Locking:** The system shall allow users to lock accounts temporarily to prevent unauthorized access or transactions.
- **Account Alerts:** The system shall provide alerts to users for specific account events, such as low balance, high balance, and account activity.
- **Account Types:** The system shall support different types of accounts, such as savings accounts, checking accounts, and investment accounts.
- **Interest Calculation:** The system shall calculate and display interest earned on accounts based on the account balance and interest rate.

### Requirements Traceability Matrix

The following table shows the traceability between the functional requirements and the components of the system:

| Requirement ID | Requirement Description | Component | Statu |
|----------------|-------------------------|-----------| ------ |
| FR-1 | Create Account Objects | Backend - The backend component is responsible for handling the creation of account objects. It receives the necessary information from the frontend and performs the necessary operations to create a new account object in the system. | Completed |
| FR-2 | Update Account Objects | Backend - The backend component is responsible for handling the updating of account objects. It receives the updated information from the frontend and performs the necessary operations to update the corresponding account object in the system. | Completed |
| FR-3 | Delete Account Objects | Backend - The backend component is responsible for handling the deletion of account objects. It receives the account ID from the frontend and performs the necessary operations to delete the corresponding account object from the system. | Completed |
| FR-4 | Retrieve Account Objects | Backend - The backend component is responsible for handling the retrieval of account objects. It receives the account ID from the frontend and performs the necessary operations to retrieve the corresponding account object from the system. It also provides functionality to retrieve all account objects in the system. | Completed |
| FR-5 | Home Screen | Frontend - The frontend component is responsible for displaying the home screen of the website. It provides information about the bank and its services, as well as links to other pages of the website. | Completed |
| FR-6 | Transaction History | Provide a transaction history for accounts. | Backend - The backend component is responsible for handling the retrieval of transaction history for accounts. It receives the account ID from the frontend and performs the necessary operations to retrieve the transaction history for the corresponding account. | Future |
| FR-7 | Account Statements | Generate account statements for a specific period. | Backend - The backend component is responsible for generating account statements for a specific period. It receives the account ID and the period from the frontend and performs the necessary operations to generate the account statement. | Future |
| FR-8 | Notifications | Send notifications to users for important events. | Backend - The backend component is responsible for sending notifications to users for important events. It receives the necessary information from the frontend and performs the necessary operations to send notifications to users. | Future |
| FR-9 | Multi-Currency Support | Support multiple currencies for accounts. | Backend - The backend component is responsible for handling multiple currencies for accounts. It receives the necessary information from the frontend and performs the necessary operations to support multiple currencies for accounts. | Future |
| FR-10 | Authentication and Authorization | Implement user authentication and authorization mechanisms. | Backend - The backend component is responsible for implementing user authentication and authorization mechanisms. It receives the necessary information from the frontend and performs the necessary operations to authenticate and authorize users. | Future |
| FR-11 | Transfer Funds | Allow users to transfer funds between accounts. | Backend - The backend component is responsible for handling fund transfers between accounts. It receives the necessary information from the frontend and performs the necessary operations to transfer funds between accounts. | Future |
| FR-12 | Search and Filter | Provide search and filter functionality. | Frontend - The frontend component is responsible for providing search and filter functionality to help users find specific accounts or transactions quickly. | Future |
| FR-13 | Generate Reports | Allow users to generate reports on account activity. | Backend - The backend component is responsible for generating reports on account activity. It receives the necessary information from the frontend and performs the necessary operations to generate reports on account activity. | Future |
| FR-14 | Filter Accounts by Status | Allow users to filter accounts by status. | Frontend - The frontend component is responsible for providing functionality to filter accounts by status (e.g., Active, Inactive) to view specific account types. | Future |
| FR-15 | Export Data | Allow users to export account data and reports. | Backend - The backend component is responsible for handling the export of account data and reports in different formats (e.g., CSV, PDF) for external use. | Future |
| FR-16 | Soft Delete | Implement soft delete functionality. | Backend - The backend component is responsible for implementing soft delete functionality to mark accounts as deleted without permanently removing them from the system. | Future |
| FR-17 | Account Locking | Allow users to lock accounts temporarily. | Backend - The backend component is responsible for handling account locking functionality to prevent unauthorized access or transactions. | Future |
| FR-18 | Account Alerts | Provide alerts to users for specific account events. | Backend - The backend component is responsible for providing alerts to users for specific account events, such as low balance, high balance, and account activity. | Future |
| FR-19 | Account Types | Support different types of accounts. | Backend - The backend component is responsible for supporting different types of accounts, such as savings accounts, checking accounts, and investment accounts. | Future |
| FR-20 | Interest Calculation | Calculate and display interest earned on accounts. | Backend - The backend component is responsible for calculating and displaying interest earned on accounts based on the account balance and interest rate. | Future |

## Non-functional Requirements

### Security

For security, as it stands, the system does not implement any significant security measure apart from setting CORS policies (Cross-Origin Resource Sharing) to prevent unauthorized access to the API, as well as using HTTPS to encrypt data in transit. However, the system should implement additional security measures to protect user data and transactions. These measures include:

- **Authentication and Authorization:** Implement user authentication and authorization mechanisms to ensure that only authorized users can access the system and perform specific actions. This can be achieved using JWT (JSON Web Tokens) for authentication and role-based access control for authorization.

- **Data Encryption:** Encrypt sensitive data, such as user passwords and account information, to protect it from unauthorized access. This can be achieved using encryption algorithms like AES (Advanced Encryption Standard) or RSA (Rivest-Shamir-Adleman).

- **Input Validation:** Validate user input to prevent common security vulnerabilities, such as SQL injection and cross-site scripting. Implement input validation mechanisms to prevent malicious input from compromising the system.

- **Audit Logging:** Log all user activities and system events to track changes and detect suspicious behavior. Implement audit logging mechanisms to monitor system activity and identify security incidents.

- **Security Patching:** Regularly update system components and dependencies to patch security vulnerabilities and protect against known threats. Implement security patching mechanisms to keep the system up-to-date and secure.

### Availability and Reliability

For availability and reliability, the system should ensure that it is always accessible to users and that it can handle a high volume of requests without downtime. The system should implement the following measures to improve availability and reliability:

- **Load Balancing:** Distribute incoming traffic across multiple servers to prevent overload and ensure that the system remains responsive under heavy load. Implement load balancing mechanisms to distribute requests evenly and improve system performance. This would mean that more instances of the backend service would be created to handle the load.

- **Monitoring and Alerting:** Monitor the system's performance and availability in real-time to detect issues and respond proactively. Implement monitoring and alerting mechanisms to notify administrators of potential problems and take corrective actions.

- **Fault Tolerance:** Design the system to be fault-tolerant and resilient to failures. Implement redundancy and failover mechanisms to ensure that the system can recover from failures and continue to operate without interruption.

- **Scalability:** Scale the system horizontally and vertically to handle increased traffic and user demand. Implement scalability mechanisms to add resources dynamically and adjust capacity based on workload.

- **Multi-Region Deployment:** Deploy the system across multiple regions to improve availability and reduce latency for users in different geographic locations. Implement multi-region deployment mechanisms to distribute the system's components across data centers and ensure high availability.

### Recoverability

For recoverability, the system should implement backup and disaster recovery mechanisms to prevent data loss and ensure system availability. The system should implement the following measures to improve recoverability:

- **Regular Backups:** Backup critical data and configurations regularly to prevent data loss in case of system failures or disasters. Implement backup mechanisms to create copies of data and store them securely.

- **Disaster Recovery Plan:** Develop a disaster recovery plan to guide the response to system failures and disasters. Implement disaster recovery mechanisms to restore the system to a functional state in case of catastrophic events.

- **Automated Recovery:** Automate recovery processes to reduce downtime and minimize the impact of failures. Implement automated recovery mechanisms to restore the system quickly and efficiently.

- **Data Replication:** Replicate data across multiple data centers to ensure data availability and durability. Implement data replication mechanisms to synchronize data between locations and prevent data loss.

- **Version Control:** Maintain version control for code and configurations to track changes and revert to previous versions if needed. Implement version control mechanisms to manage changes and ensure system stability.

### Business Continuity

For business continuity, the system should implement measures to ensure that critical business operations can continue in case of disruptions or disasters. The system should implement the following measures to improve business continuity:

- **Redundancy:** Design the system with redundancy to ensure that critical components have backup systems in place. Implement redundant components to maintain system availability and reliability. F.e.: the system should have multiple instances of the backend service running to handle requests.

- **Failover:** Implement failover mechanisms to switch to backup systems automatically in case of failures. Implement failover mechanisms to ensure that critical operations can continue without interruption.

- **Disaster Recovery Plan:** Develop a disaster recovery plan to guide the response to system failures and disasters. Implement disaster recovery mechanisms to restore the system to a functional state in case of catastrophic events.

- **Business Impact Analysis:** Conduct a business impact analysis to identify critical business functions and prioritize recovery efforts. Implement business impact analysis mechanisms to assess the impact of disruptions and prioritize recovery tasks.

- **Incident Response Plan:** Develop an incident response plan to address security incidents and system failures. Implement incident response mechanisms to detect, respond to, and recover from incidents effectively.x

### Cost Management

For cost management, the system should implement cost-effective solutions to optimize resource usage and reduce operational costs. The system should implement the following measures to manage costs effectively:

- **Resource Optimization:** Optimize resource usage to reduce costs and improve efficiency. Implement resource optimization mechanisms to scale resources based on demand and reduce idle capacity. This would mean running analytics to determine the optimal number of instances of the backend and frontend services, as well as the database, to handle the load.

-  **Deallocate Resources:** Deallocate resources when they are not in use to reduce costs and prevent unnecessary charges. Implement resource deallocation mechanisms to release resources when they are no longer needed.

- **Leverage Free Tier:** Utilize free-tier services and credits to reduce costs and take advantage of cost-effective solutions. Implement free-tier services to minimize costs and maximize benefits.

- **Dynamic Scaling:** Implement dynamic scaling mechanisms to scale resources based on demand and reduce costs. Implement auto-scaling mechanisms to adjust resource allocation dynamically and optimize costs.

- **Cost Monitoring:** Monitor costs and usage patterns to identify opportunities for cost savings and optimization. Implement cost monitoring mechanisms to track expenses and analyze usage data.

### System Maintenance and Support

- **Documentation:** Maintain comprehensive documentation for the system to facilitate maintenance and support activities. Document system architecture, components, configurations, and procedures to guide administrators and developers.

- **Training:** Provide training and support for administrators and developers to ensure that they can effectively maintain and support the system. Offer training programs and resources to help users understand the system and perform maintenance tasks.

- **Continuous Improvement:** Continuously improve the system based on feedback and performance metrics to enhance reliability, availability, and performance. Implement continuous improvement mechanisms to optimize system operations and address issues proactively.

- **Open Feedback Loop:** Establish an open feedback loop with users and stakeholders to gather feedback and suggestions for system improvements. Implement feedback mechanisms to collect user input and incorporate it into system updates.

- **24/7 Support:** Provide 24/7 support for critical issues and emergencies to ensure that the system remains operational at all times. Implement support mechanisms to address urgent issues and maintain system availability.

## Software Modelling

Here, use case and sequential models, as well as entity relationship diagrams and data flow diagrams, will be presented.

### Use Case and Sequential Model

### Use Case 1. Create Account

| Use Case Name | Create Account |
|-------------|------|
| Summary | This use case describes the process of creating a new account in the system. |
| Basic Flow | 1. The user reaches the Home Page <br> 2. The user clicks "Manage Accounts" <br> 3. The user clicks "Create Account" <br> 4. The user inputs his name, country, and currency <br> 5. The user creates a new account |
| Alternative Flow | 4a. The user does not input all required fields <br> 4b. The user inputs invalid data <br> 4c. The user inputs duplicate data |
| Pre-Conditions | None, as currently there is no authentication nor admin account for creating an account. |
| Post-Conditions | A new account is created in the system. |
| Business Rules | The account number is generated automatically. The account status is set to Active by default. 


<div align="center">
  <img src="https://github.com/ramcav/ie-bank/blob/main/use_case_1.drawio.png?raw=true" alt="UC 1">
</div>


### Use Case 2. Update Account

| Use Case Name | Update Account |
|-------------|------|
| Summary | This use case describes the process of updating an existing account in the system. |
| Basic Flow | 1. The user reaches the Home Page <br> 2. The user clicks "Manage Accounts" <br> 3. The user selects an account to update <br> 4. The user updates the account information <br> 5. The user saves the changes |
| Alternative Flow | 4a. The user does not input all required fields <br> 4b. The user inputs invalid data <br> 4c. The user inputs duplicate data |
| Pre-Conditions | An existing account must be selected for updating. |
| Post-Conditions | The account information is updated in the system. |
| Business Rules | The account number cannot be updated. The account status remains unchanged. |

<div align="center">
  <img src="https://github.com/ramcav/ie-bank/blob/main/use_case_2.drawio.png?raw=true" alt="UC 2">
</div>

### Use Case 3. Delete Account

| Use Case Name | Delete Account |
|-------------|------|
| Summary | This use case describes the process of deleting an existing account in the system. |
| Basic Flow | 1. The user reaches the Home Page <br> 2. The user clicks "Manage Accounts" <br> 3. The user selects an account to delete <br> 4. The user confirms the deletion |
| Alternative Flow | 4a. The user cancels the deletion |
| Pre-Conditions | An existing account must be selected for deletion. |
| Post-Conditions | The account is deleted from the system. |
| Business Rules | The account balance is set to zero. The account status is set to Inactive. The object is destroyed. |

<div align="center">
  <img src="https://github.com/ramcav/ie-bank/blob/main/use_case_3.drawio.png?raw=true" alt="UC 3">
</div>

### Use Case 4. Retrieve Accounts

| Use Case Name | Retrieve Accounts |
|-------------|------|
| Summary | This use case describes the process of retrieving account information from the system. |
| Basic Flow | 1. The user reaches the Home Page <br> 2. The user clicks "Manage Accounts" <br> 3. The user views the list of accounts |
| Alternative Flow | None |
| Pre-Conditions | None |
| Post-Conditions | The user can view the list of accounts in the system. |
| Business Rules | The account information is displayed in a tabular format. The account balance is shown in the account currency. |

<div align="center">
  <img src="https://github.com/ramcav/ie-bank/blob/main/use_case_4.drawio.png?raw=true" alt="UC 4">
</div>

### Use Case 5. View Home Page

| Use Case Name | View Home Page |
|-------------|------|
| Summary | This use case describes the process of viewing the home page of the website. |
| Basic Flow | 1. The user enters the root URL of the website <br> 2. The user views the home page |
| Alternative Flow | None |
| Pre-Conditions | None |
| Post-Conditions | The user can view information about the bank and its services. |
| Business Rules | The home page provides links to other pages of the website. The home page is accessible to all users. |

<div align="center">
  <img src="https://github.com/ramcav/ie-bank/blob/main/use_case_5.drawio.png?raw=true" alt="UC 5">
</div>

### Entity Relationship Diagram

The ER diagram is composed of a single entity, the Account entity, which contains the following attributes:

<div align="center">
  <img src="https://github.com/ramcav/ie-bank/blob/main/Screenshot%202024-10-14%20at%2021.44.02.png?raw=true" alt="ERD">
</div>

### Data Flow Diagram

The data flow diagram shows the flow of data between the different components of the system, modelling the interaction between the user, the system, and the database.

<div align="center">
  <img src="https://github.com/ramcav/ie-bank/blob/main/data_flow_diagram.drawio.png?raw=true" alt="DFD">
</div>

In this case, operations are straightforward, as the user can only perform CRUD operations on the account entity.

## Software Quality Assurance (SQA) requirements

### Testing Approach

The testing approach for the IE Bank project includes unit and functional testing, integration testing, end-to-end testing, and manual testing to ensure the quality and reliability of the software. The testing approach is as follows:

- **Unit and Functional Testing:** Developers write unit tests for individual components of the system, such as functions, classes, and modules. Unit tests verify that each component works correctly in isolation and meets the specified requirements. Functional tests relate more closely to HTTP requests and responses, and they test the system as a whole.

- **Integration Testing:** Developers write integration tests to verify that different components of the system work together as expected. Integration tests validate the interactions between components and ensure that the system functions correctly as a whole.

- **End-to-End Testing:** Testers write end-to-end tests to validate the entire system from the user's perspective. End-to-end tests simulate user interactions with the system and verify that all components work together seamlessly to achieve the desired outcomes.

- **Manual Testing:** Testers perform manual testing to validate the system's usability, accessibility, and user experience. Manual testing involves exploring the system's features, identifying issues, and providing feedback on the user interface and functionality.

### Test Cases

The following test cases are used to validate the functionality of the system:

#### Unit Test Cases

1. **Test Case Name:** Create Account
   - **Description:** Verify that a new account can be created successfully.
   - **Input:** Account name, country, and currency.
   - **Expected Output:** New account is created with the specified attributes.

#### Functional Test Cases

1. **Test Case Name:** Get Accounts
   - **Description:** Verify that the system can retrieve all accounts.
   - **Input:** None.
   - **Expected Output:** List of all accounts in the system.
2. **Test Case Name:** Test Wrong Path
   - **Description:** Verify that the system returns a 404 error when an invalid path is requested.
   - **Input:** Invalid path.
   - **Expected Output:** 404 error response.
3. **Test Case Name:** Get Account
   - **Description:** Verify that the system can retrieve a specific account by ID.
   - **Input:** Account ID.
   - **Expected Output:** Account object with the specified ID.
4. **Test Case Name:** Create Account
   - **Description:** Verify that a new account can be created successfully.
   - **Input:** Account name, country, and currency.
   - **Expected Output:** New account is created with the specified attributes.
5. **Test Case Name:** Delete Account
   - **Description:** Verify that an existing account can be deleted successfully.
   - **Input:** Account ID.
   - **Expected Output:** Account is deleted from the system.
6. **Test Case Name:** Update Account
    - **Description:** Verify that an existing account can be updated successfully.
    - **Input:** Account ID, updated account information.
    - **Expected Output:** Account information is updated in the system.
7. **Test Case Name:** Create Account Data
    - **Description:** Verify that the account data is correct after creating a new account.
    - **Input:** Account name, country, and currency.
    - **Expected Output:** Account data is correct and matches the input values.

#### Integration Test Cases

Currently, there are no integrations test cases as there are minimal integrations in the system. However, the following test cases can be considered for future integration testing, considering the functional requirements mentioned earlier:

1. **Test Case Name:** Transfer Funds
   - **Description:** Verify that funds can be transferred between accounts successfully.
   - **Input:** Source account ID, destination account ID, amount.
   - **Expected Output:** Funds are transferred from the source account to the destination account.
2. **Test Case Name:** Generate Account Statement
   - **Description:** Verify that an account statement can be generated for a specific period.
   - **Input:** Account ID, start date, end date.
   - **Expected Output:** Account statement is generated with the specified period.
3. **Test Case Name:** Authenticate User
    - **Description:** Verify that a user can authenticate successfully.
    - **Input:** Username, password.
    - **Expected Output:** User is authenticated and granted access to the system.

#### End-to-End Test Cases

1. **Test Case Name:** User Creates Account From the Frontend
   - **Description:** Verify that a user can create a new account successfully.
   - **Input:** Account name, country, currency.
   - **Expected Output:** New account is created with the specified attributes.

#### Manual Test Cases

1. **Test Case Name:** User Interface Testing
   - **Description:** Verify that the user interface is intuitive and user-friendly.
   - **Input:** User interactions with the system.
   - **Expected Output:** User interface is easy to navigate and understand.
2. **Test Case Name:** Accessibility Testing
    - **Description:** Verify that the system is accessible to users with disabilities.
    - **Input:** Assistive technologies.
    - **Expected Output:** System is accessible and complies with accessibility standards.
3. **Test Case Name:** Usability Testing
    - **Description:** Verify that the system is easy to use and understand.
    - **Input:** User interactions with the system.
    - **Expected Output:** System is user-friendly and intuitive.
4. **Test Case Name:** Performance Testing
    - **Description:** Verify that the system performs well under different load conditions.
    - **Input:** Varying levels of traffic.
    - **Expected Output:** System responds quickly and efficiently to user requests.
5. **Test Case Name:** Security Testing
    - **Description:** Verify that the system is secure and protects user data.
    - **Input:** Security testing tools.
    - **Expected Output:** System is secure and complies with security standards.
6. **Test Case Name:** Compatibility Testing
    - **Description:** Verify that the system works correctly on different devices and browsers.
    - **Input:** Various devices and browsers.
    - **Expected Output:** System is compatible with different platforms and browsers.
7. **Test Case Name:** Availability Testing
    - **Description:** Verify that the system is available and responsive under different conditions.
    - **Input:** Varying levels of traffic and system load.
    - **Expected Output:** System is available and responsive at all times.

### Current Test Coverage

The current test coverage for the IE Bank project includes unit tests for the backend API services and functional tests for the frontend components. The unit tests cover the core functionality of the backend services, such as creating, updating, deleting, and retrieving account objects. The functional tests validate the frontend components, such as the home page and account management features. Below, the results of the current test coverage are presented:

![testing](https://github.com/ramcav/ie-bank/blob/main/Screenshot%202024-10-14%20at%2022.08.02.png?raw=true)