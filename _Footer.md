## **Introduction**

IE Bank is a web-based banking solution that allows users to create and manage their bank accounts securely and efficiently. It supports a range of banking functions, including account creation, balance checking, and transactions such as transfers and payments. The platform is designed with a scalable and modular architecture, enabling it to grow and evolve with the needs of users and banks.


Key Features and Capabilities:

* Account Management: Users can create and manage personal and business bank accounts.
* User Authentication: Multi-factor authentication (MFA) to secure user logins.
* Transaction Management: Users can make secure transactions, including internal and external bank transfers.
* Responsive Design: Optimized for mobile, tablet, and desktop devices.
* Notifications: Email and SMS notifications for account activity.
* Audit Logging: Tracks all user activities for security and compliance.

**Project Objectives:**

* To deliver a reliable, secure, and scalable online banking platform.
* To ensure a high level of data integrity and security, especially for financial transactions.
* To provide a smooth and intuitive user experience, accessible from any device.
* To integrate with external systems through APIs for payments and additional banking services.
* To comply with international banking security standards (e.g., PCI DSS).

The decision to develop IE Bank as a web application was driven by the need for flexibility, scalability, and ease of access across different platforms. The choice of Vue.js for the frontend and Python for the backend ensures a modern, modular, and maintainable solution.


## **Assumptions and Constraints**

**Assumptions**
* Availability of Azure Resources: The project assumes that necessary Azure resources, including Azure Web Apps and PostgreSQL, are available and accessible for the development, testing, and production environments.
* Technology Compatibility: The project assumes that the chosen technology stacks (Node.js, Python, Azure) will remain compatible and supported for the duration of the project.
* Developer Access: The necessary personnel, including frontend, backend, and DevOps engineers, will be available to work on the project at all stages.
* Security Protocols: It is assumed that industry-standard security protocols, such as HTTPS, encryption, and secure authentication mechanisms, will be implemented throughout.
* Testing and Debugging Resources: Sufficient time and tools will be available for thorough testing and debugging during development.

**Constraints**

* Security Standards: The system must comply with strict security standards (e.g., PCI DSS) due to the sensitive nature of financial data.
* Azure Infrastructure: The project is limited to using Azure cloud services, which influences deployment strategies and infrastructure choices.
* Development Timeframe: The project must be completed within the academic year, limiting time for additional features.
* Programming Languages: Vue.js and Python are the required languages for the frontend and backend, respectively.
* Resource Budget: The budget for Azure resources, including cloud services and databases, is limited and must be optimized.


## **General System Description**

**System Context**

**Frontend:**

* Technology Stack: Vue.js, Node.js (v18.x)
* Build Process: The frontend is built and deployed via GitHub Actions. For both development and UAT environments, the Vue.js app is compiled using specific environment variables.
* Deployment: The frontend is deployed to Azure Web Apps with separate environments for development and UAT.

**Backend:**

* Technology Stack: Python (v3.11), Flask
* Build Process: The backend is also built and deployed using GitHub Actions. It includes dependency installation, linting, and testing before deployment.
* Deployment: The backend API is deployed to Azure Web Apps with distinct development and UAT environments.

**Database:**

* Technology Stack: Azure Database for PostgreSQL
* Purpose: Stores all user, account, and transaction data securely. The database is encrypted and accessed only through authenticated backend API requests.

## **Infrastructure Architecture Design**

**Overview:**

The system's infrastructure consists of cloud-based services that facilitate the smooth operation of both the frontend and backend. The following components are key to the system:

* Azure Web App (Frontend): Hosts the Vue.js-based frontend of the application. There are separate deployments for development and UAT environments.
* Azure Web App (Backend): Hosts the Python-based backend API services, handling business logic, user authentication, and transaction processing.
* Azure Database for PostgreSQL: The database stores all banking information, including user accounts and transactions. It supports high availability and disaster recovery mechanisms.
* CI/CD Pipelines (GitHub Actions): Automates the build, test, and deployment process for both frontend and backend.

**Architecture Diagram:**

## **Environments Design**

**Local Development Environment:**

* Purpose: Developers work on the application locally using Vue.js and Python development tools.
* Components:
_``Node.js for frontend development.``_
_``Python and Flask for backend development.``_
_``Docker for containerized development (optional).``_

**Cloud Development Environment:**

* Purpose: Hosted on Azure, the development environment serves as the first stage of deployment where new features are tested.
* Components:
_``Azure Web App for the frontend.``_
_``Azure Web App for the backend.``_
_``Azure Database for PostgreSQL.``_

**UAT (User Acceptance Test) Environment:**

* Purpose: Provides a staging environment where stakeholders and testers can validate the application before it moves to production.
* Components:
``_Azure Web App for the frontend._``
``_Azure Web App for the backend._``
``_Azure Database for PostgreSQL with test data._``


## **Release Strategy**

**Development Environment:**

* The system is deployed automatically to the development environment when code is pushed to any branch except main.
* Manual testing and debugging take place in this environment.

**UAT Environment:**

* Code is deployed to the UAT environment upon a pull request to the main branch.
* User acceptance tests are conducted to ensure the functionality meets the specified requirements.

**Deployment Process:**

* Frontend: Vue.js app is built and deployed via GitHub Actions. Separate builds are configured for the development and UAT environments.
* Backend: Python Flask app is built and deployed using GitHub Actions with automated tests to ensure code quality.

## **Functional Requirements**


1. The system shall allow users to create a bank account.
1. The system shall support secure login using multi-factor authentication.
1. The system shall allow users to view their account balance.
1. The system shall support bank transfers between accounts.
1. The system shall allow users to make payments to third-party accounts.
1. The system shall generate account statements for users.
1. The system shall notify users of transaction confirmations via email.
1. The system shall allow users to update personal details.
1. The system shall restrict access based on user roles (admin, customer).
1. The system shall log all transactions in a secure database.
1. The system shall allow administrators to manage user accounts.
1. The system shall allow administrators to view all transactions.
1. The system shall support multi-currency transactions.
1. The system shall generate daily and monthly reports for administrators.
1. The system shall allow users to set spending limits.
1. The system shall allow users to reset their passwords securely.
1. The system shall support API integrations for external services.
1. The system shall allow users to download their account statements.
1. The system shall validate all user inputs and notify users of errors.
1. The system shall allow users to enable or disable notifications.

## **Non-functional Requirements**

**Security**

1. The system must use SSL/TLS for all communications.
1. User passwords must be encrypted and stored securely.
1. API endpoints must validate and authenticate all requests.
1. The database must be secured with role-based access controls.
1. Regular security audits must be performed on both frontend and backend components.

**Availability and Reliability**

1. The system must maintain 99.9% uptime in production.
1. Maintenance windows should be scheduled during non-peak hours.
1. The system must be able to handle at least 500 concurrent users without degradation.
1. Failover mechanisms must be implemented for all critical services.
1. The frontend and backend must be monitored for performance issues.

**Recoverability**

1. Regular backups of the database must be taken.
1. Disaster recovery plans must be implemented to restore the system after major failures.
1. In the event of a failure, the system must be restored within 4 hours.
1. No more than 5 minutes of data should be lost in the event of a system crash.
1. Regular testing of backup and recovery processes must be conducted.

**Business Continuity**

1. The system must be accessible remotely by authorized personnel during a crisis.
1. Critical functions such as transaction processing must remain operational during outages.
1. Manual processing procedures must be established to handle transactions during downtime.
1. Regular business continuity drills must be performed.
1. A communication plan must be in place to notify users in case of service interruptions.

**Cost Management**

1. The system must optimize the use of Azure resources to minimize cost.
1. The development and UAT environments should be scaled down during off-peak hours.
1. The team must regularly monitor Azure costs and