### **Introduction**

IE Bank is a web-based banking solution designed to address the growing need for secure, scalable, and efficient digital banking services. It allows users to create and manage their personal and business bank accounts, providing a range of critical banking functions such as account creation, balance inquiries, and secure transactions like transfers and payments. The development of IE Bank responds to the increasing demand for flexible, cross-platform banking solutions that can easily adapt to user and institutional needs.

The platform's architecture is both scalable and modular, enabling it to evolve as new features or integrations are required. This makes it not only a current solution but also a future-proof one that can grow with users and banks alike.

## **Key Features and Capabilities:**

* Account Management: Users can create and manage personal and business accounts seamlessly.
* User Authentication: Multi-factor authentication (MFA) ensures secure access to accounts.
* Transaction Management: Users can perform secure transactions, including internal and external transfers.
* Responsive Design: The platform is optimized for mobile, tablet, and desktop devices.
* Notifications: Users receive email and SMS notifications for important account activities.
* Audit Logging: Tracks all user activities for security and compliance purposes.

## **Project Objectives:**

* Deliver a reliable, secure, and scalable online banking platform.
* Ensure data integrity and high security, particularly for financial transactions.
* Provide a smooth and intuitive user experience accessible from any device.
* Integrate with external systems through APIs for additional banking services and payments.
* Comply with international banking security standards (e.g., PCI DSS).

## **Decision to Develop IE Bank as a Web Application:**

IE Bank was conceived as a web-based platform to offer flexibility, scalability, and accessibility across multiple devices. The choice of Vue.js for the frontend and Python for the backend allows for a modern, maintainable, and modular solution, ensuring ease of development and future expansion. These technologies were selected for their ability to handle complex interactions while offering fast, reliable performance, aligning with the project's goals of delivering a seamless and secure user experience.



### **Assumptions and Constraints**

## **Assumptions**

* Availability of Azure Resources: The project assumes that necessary Azure resources, including Azure Web Apps and PostgreSQL, are available and accessible for the development, testing, and production environments.
* Technology Compatibility: The project assumes that the chosen technology stacks (Node.js, Python, Azure) will remain compatible and supported for the duration of the project.
* Developer Access: The necessary personnel, including frontend, backend, and DevOps engineers, will be available to work on the project at all stages.
* Security Protocols: It is assumed that industry-standard security protocols, such as HTTPS, encryption, and secure authentication mechanisms, will be implemented throughout.
* Testing and Debugging Resources: Sufficient time and tools will be available for thorough testing and debugging during development.

## **Constraints**

* Security Standards: The system must comply with stringent security standards, including PCI DSS, due to the sensitive nature of financial data. This limits design flexibility as additional security measures, such as encryption, monitoring, and auditing, are mandatory, increasing development complexity.

* Azure Infrastructure: The project is constrained to using Azure cloud services, influencing deployment strategies, infrastructure architecture, and scalability options. The reliance on Azure may also restrict the choice of third-party services and integrations, as they must be compatible with Azure’s ecosystem.

* Development Timeframe: The project must be completed within the academic year, meaning additional features or unplanned development iterations are unlikely to be accommodated. This timeframe constrains how much testing, optimization, and feature expansion can occur before deployment.

* Programming Languages: Vue.js and Python are mandated as the frontend and backend programming languages, respectively. This restricts the use of other potential technologies that may offer different advantages, such as React for the frontend or Node.js for backend logic.

* Resource Budget: The project operates under a limited budget for Azure resources, meaning cloud services, databases, and infrastructure must be optimized to avoid overspending. This may limit the use of higher-cost services or features that could enhance performance but exceed the budget.



### **General System Description**

## **System Context**

The infrastructure for the IE Bank project consists of multiple environments (Development, UAT) and relies on Azure cloud services for hosting the frontend, backend, and database components. Each environment contains several distinct components to ensure that the system is scalable, secure, and properly isolated during different stages of the development lifecycle.

## **Frontend:**

* Technology Stack: Vue.js, Node.js (v18.x)
* Build Process: The frontend is built and deployed via GitHub Actions. For both development and UAT environments, the Vue.js app is compiled using specific environment variables.
* Deployment: The frontend is deployed to Azure Web Apps with separate environments for development and UAT.

## **Backend:**

* Technology Stack: Python (v3.11), Flask
* Build Process: The backend is also built and deployed using GitHub Actions. It includes dependency installation, linting, and testing before deployment.
* Deployment: The backend API is deployed to Azure Web Apps with distinct development and UAT environments.

## **Database:**

* Technology Stack: Azure Database for PostgreSQL
* Purpose: Stores all user, account, and transaction data securely. The database is encrypted and accessed only through authenticated backend API requests.


### **Infrastructure Architecture Design**

<img width="615" alt="Screenshot 2024-10-14 at 12 03 06" src="https://github.com/user-attachments/assets/9c809d6b-1177-49f0-b1e8-3fcf77064199">

* Frontend: Built with Vue.js and hosted on Azure Web App services, separated into two environments (Development and UAT). It uses environment-specific build commands (npm run build:dev for Development and npm run build:uat for UAT) and is connected to the backend APIs.

* Backend: Built with Python Flask and deployed via Azure Web Apps. The backend processes API requests and communicates with the PostgreSQL database for storing and retrieving banking-related data.

* Azure Database for PostgreSQL: A relational database shared between the environments, securely configured to handle sensitive financial information. Access to this database is strictly limited to the backend application.

* CI/CD Pipelines: GitHub Actions automates testing, builds, and deployments. Separate pipelines for the frontend and backend ensure that changes in one component do not affect the others without proper testing.


### **Architecture Components:**

## **Azure Web App (Frontend):**

* Purpose: The frontend application, built with Vue.js, is deployed as a web app on Azure.
* Configuration:
1. Development Environment: The Vue.js app is deployed using the environment-specific variables in the .env.development file. The web app name is set to kmouchantaf-fe-dev.
1. UAT Environment: The UAT build of the Vue.js app is deployed with .env.uat variables. The web app name is kmouchantaf-fe-uat.

* Deployment Process: The frontend is automatically deployed to Azure Web Apps after a successful build and test pipeline run, using GitHub Actions. Artifacts are built using npm, and the app is packaged and deployed to the corresponding environment.

## **Azure Web App (Backend):**

* Purpose: The backend API, built using Python (Flask), is deployed as a web app on Azure.
* Configuration:

1. Development Environment: The backend web app is configured with specific environment variables and deployed under the name kmouchantaf-be-dev.
1. UAT Environment: For UAT, the backend is deployed under the name kmouchantaf-be-uat.

* Deployment Process: GitHub Actions automatically builds, tests, and deploys the backend to Azure Web Apps. Artifacts are uploaded from the python-app and deployed using the respective environment-specific configurations.

## **Azure Database for PostgreSQL:**

* Purpose: Stores all account and transaction data in a secure, relational database.
* Configuration:
* Development and UAT environments both rely on Azure PostgreSQL as their database service. The connection credentials, such as the database host, name, user, and password, are passed as environment variables during deployment.
* Azure PostgreSQL ensures high availability, redundancy, and automated backups, critical for a financial application.

* Data Security: Data is encrypted in transit (using SSL) and at rest. Azure’s role-based access control is used to ensure that only authorized services (i.e., the backend API) can access the database.

## **GitHub Actions (CI/CD Pipelines):**

Purpose: Automates the build, test, and deployment processes for both frontend and backend applications across the development and UAT environments.

**Pipeline Flow:**

Frontend:
* On a push event, the pipeline checks out the code, installs dependencies, builds the Vue.js app for either development or UAT, and then uploads the artifact.
* The artifact is then deployed to the Azure Web App for either the development or UAT environment.

Backend:
* On a push or pull_request event, the backend pipeline installs dependencies, runs lint checks and tests, and uploads the Python-based backend artifact.
* The artifact is then deployed to Azure Web Apps for development or UAT, using environment-specific configurations.

Artifacts: All build artifacts (i.e., the compiled frontend and backend code) are stored temporarily and used in deployment steps to the respective web apps.

## **Overview:**

The system's infrastructure consists of cloud-based services that facilitate the smooth operation of both the frontend and backend. The following components are key to the system:

* Azure Web App (Frontend): Hosts the Vue.js-based frontend of the application. There are separate deployments for development and UAT environments.
* Azure Web App (Backend): Hosts the Python-based backend API services, handling business logic, user authentication, and transaction processing.
* Azure Database for PostgreSQL: The database stores all banking information, including user accounts and transactions. It supports high availability and disaster recovery mechanisms.
* CI/CD Pipelines (GitHub Actions): Automates the build, test, and deployment process for both frontend and backend.



### **Environments Design**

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


### **Release Strategy**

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


**[FR-001] Create Bank Account**

* Description: The system shall allow users to create a bank account by providing their personal details.
* Input: User data (name, address, date of birth, etc.) via manual entry.
* Validation: All fields must be validated for accuracy (e.g., valid email format, minimum age requirement).
* Processing: The system will create a new account entry in the database, assign a unique account number, and send a confirmation email.
* Output: Confirmation message with account details.

**[FR-002] Secure Login with Multi-factor Authentication**

* Description: The system shall support secure login using multi-factor authentication (MFA).
* Input: Username, password, and a second factor (e.g., one-time passcode via SMS or email).
* Validation: Validates both username/password and the second factor before granting access.
* Processing: Validates credentials against the database and generates a session token for the user.
* Output: Successful login message or error message for failed login attempts.

**[FR-003] View Account Balance**

* Description: The system shall allow users to view their current account balance.
* Input: User selects account to view from the dashboard.
* Validation: Ensure the user is authenticated and authorized to access the account.
* Processing: Retrieve the current balance from the database.
* Output: Display account balance on the user dashboard.

**[FR-004] Transfer Between Accounts**

* Description: The system shall support bank transfers between user-owned accounts.
* Input: Source account, destination account, and transfer amount.
* Validation: Ensure sufficient funds in the source account and validate account numbers.
* Processing: Debit the source account, credit the destination account, and update transaction records.
* Output: Confirmation message and updated account balances.

**[FR-005] Payment to Third-party Accounts**

* Description: The system shall allow users to make payments to third-party accounts.
* Input: Third-party account details (account number, name, bank code) and payment amount.
* Validation: Ensure correct payment details and sufficient funds in the user's account.
* Processing: Process the payment and log the transaction in the database.
* Output: Payment confirmation and receipt.

**[FR-006] Generate Account Statements**

* Description: The system shall generate account statements for users, covering specified periods.
* Input: User selects date range for the statement.
* Validation: Validate the date range input.
* Processing: Retrieve transaction data from the database for the selected period and format it.
* Output: PDF or downloadable statement.

**[FR-007] Transaction Confirmation via Email**

* Description: The system shall notify users of transaction confirmations via email.
* Input: Completed transaction triggers an email notification.
* Validation: Validate email address format.
* Processing: Send transaction details via email to the user.
* Output: Email confirmation of the transaction.

**[FR-008] Update Personal Details**

* Description: The system shall allow users to update their personal details.
* Input: User-provided personal information (address, phone number, etc.).
* Validation: Ensure correct data formats (e.g., phone number, postal code).
* Processing: Update the user’s profile in the database.
* Output: Confirmation message for successful update.

**[FR-009] Role-based Access Control**

* Description: The system shall restrict access to certain features based on user roles (admin, customer).
* Input: User login triggers role-based access control.
* Validation: Validate the user’s role based on database records.
* Processing: Grant or deny access to certain areas of the system based on role.
* Output: Appropriate access to features based on user role.

**[FR-010] Transaction Logging**

* Description: The system shall log all transactions in a secure database.
* Input: Every transaction triggers logging.
* Validation: Ensure logging is successful for each transaction.
* Processing: Log transaction details (amount, date, source, destination) in the database.
* Output: Logged data for auditing purposes.

**[FR-011] Admin User Account Management**

* Description: The system shall allow administrators to manage user accounts (create, update, suspend).
* Input: Admin provides user account details or actions (e.g., suspend account).
* Validation: Ensure the admin has the necessary permissions.
* Processing: Perform the requested action on the user’s account.
* Output: Confirmation of the performed action.

**[FR-012] Admin Transaction Viewing**

* Description: The system shall allow administrators to view all transactions across all accounts.
* Input: Admin selects a user or account to view.
* Validation: Ensure the admin has permission to view the data.
* Processing: Retrieve and display transaction data.
* Output: Detailed transaction history for the selected user/account.

**[FR-013] Multi-currency Transactions**

* Description: The system shall support transactions in multiple currencies.
* Input: User selects currency type and enters transaction amount.
* Validation: Ensure that the selected currency is supported and exchange rates are up-to-date.
* Processing: Perform currency conversion and execute the transaction.
* Output: Confirmation message and transaction details with converted amounts.

**[FR-014] Daily and Monthly Reports for Admins**

* Description: The system shall generate daily and monthly transaction reports for administrators.
* Input: Admin selects report type (daily or monthly).
* Validation: Ensure correct date range.
* Processing: Aggregate transaction data and format it into a report.
* Output: Downloadable report (PDF, CSV).

**[FR-015] Spending Limits**

* Description: The system shall allow users to set spending limits on their accounts.
* Input: User specifies the spending limit and timeframe (daily, monthly).
* Validation: Ensure valid spending limit input (non-negative).
* Processing: Apply the limit to transactions and prevent exceeding it.
* Output: Confirmation message when the limit is set or exceeded.

**[FR-016] Password Reset**

* Description: The system shall allow users to securely reset their passwords.
* Input: User enters email and receives a password reset link.
* Validation: Validate user email and ensure the reset token is valid.
* Processing: Send a password reset link and allow the user to change their password.
* Output: Confirmation of password reset.

**[FR-017] API Integration with External Services**

* Description: The system shall support API integrations for third-party services (e.g., payment gateways).
* Input: API request from an external service.
* Validation: Validate the request signature and credentials.
* Processing: Handle the API request, interact with the database, and return the appropriate response.
* Output: API response (success or error).

**[FR-018] Account Statement Downloads**

* Description: The system shall allow users to download their account statements as PDF files.
* Input: User selects the date range for the statement.
* Validation: Ensure the user has the necessary permissions and the date range is valid.
* Processing: Generate the statement in PDF format.
* Output: Downloadable PDF file.

**[FR-019] Input Validation and Error Notification**

* Description: The system shall validate all user inputs and notify users of any errors.
* Input: User-provided data (e.g., form submissions).
* Validation: Validate fields based on type (e.g., email format, required fields).
* Processing: Display appropriate error messages and prevent submission until inputs are corrected.
* Output: Real-time error messages or success confirmation.

**[FR-020] Notification Preferences**

* Description: The system shall allow users to enable or disable notifications (email/SMS).
* Input: User selects notification preferences from the settings page.
* Validation: Validate input and ensure that communication channels (e.g., email) are correctly set.
* Processing: Update user preferences in the database.
* Output: Confirmation message when preferences are saved.

## **Requirements Traceability Matrix (RTM):**

The RTM can map each of the above functional requirements to corresponding business needs, design components, and test cases to ensure full traceability throughout the software development process. Each requirement can be tracked using its unique identifier.

### **Non-functional Requirements**

**Security**

1. The system must use SSL/TLS for all communications.
1. User passwords must be encrypted and stored securely.
1. API endpoints must validate and authenticate all requests.
1. The database must be secured with role-based access controls.
1. Regular security audits must be performed on both frontend and backend components.

## **Availability and Reliability**

1. The system must maintain 99.9% uptime in production.
1. Maintenance windows should be scheduled during non-peak hours.
1. The system must be able to handle at least 500 concurrent users without degradation.
1. Failover mechanisms must be implemented for all critical services.
1. The frontend and backend must be monitored for performance issues.

## **Recoverability**

1. Regular backups of the database must be taken.
1. Disaster recovery plans must be implemented to restore the system after major failures.
1. In the event of a failure, the system must be restored within 4 hours.
1. No more than 5 minutes of data should be lost in the event of a system crash.
1. Regular testing of backup and recovery processes must be conducted.

## **Business Continuity**

1. The system must be accessible remotely by authorized personnel during a crisis.
1. Critical functions such as transaction processing must remain operational during outages.
1. Manual processing procedures must be established to handle transactions during downtime.
1. Regular business continuity drills must be performed.
1. A communication plan must be in place to notify users in case of service interruptions.

## **Cost Management**

1. The system must optimize the use of Azure resources to minimize cost.
1. The development and UAT environments should be scaled down during off-peak hours.
1. The team must regularly monitor Azure costs and

## **Non-functional Requirements - System Maintenance and Support**

1.**Automated Monitoring and Alerts**
   - **Description**: The system must have automated monitoring and alerts to track performance issues and notify administrators of outages or anomalies.
   - **Implementation**: 
     - Use **Azure Monitor** to track key metrics like CPU usage and response times.
     - Set up alerts to notify the team of critical issues via email or SMS.
   - **Purpose**: Enables proactive detection of problems, reducing downtime.

2. **Logging and Error Tracking**
   - **Description**: The system shall have detailed logging to track errors and performance issues.
   - **Implementation**: 
     - Use **Azure Application Insights** for logging errors and performance metrics.
     - Use **Log Analytics** for centralizing and analyzing logs from all components.
   - **Purpose**: Helps in quickly identifying and resolving production issues.

3. **Scheduled Maintenance and Patching**
   - **Description**: The system must support regular maintenance windows for applying updates and patches.
   - **Implementation**:
     - Schedule updates during non-peak hours using **Azure Automation** to apply patches and upgrades.
   - **Purpose**: Ensures security and performance while minimizing disruptions.

4. **Backup and Disaster Recovery**
   - **Description**: Regular backups and disaster recovery plans must be in place to ensure data integrity and system recoverability.
   - **Implementation**:
     - Use **Azure Backup** for automatic daily backups.
     - Implement disaster recovery with **Azure Site Recovery**.
   - **Purpose**: Minimizes data loss and ensures quick recovery from failures.

5. **Scalability and Performance Management**
   - **Description**: The system must support auto-scaling to handle increasing loads.
   - **Implementation**:
     - Use **Azure Auto-Scaling** to dynamically scale the system based on demand.
   - **Purpose**: Ensures the system maintains performance under high traffic without manual intervention.

### **Software modelling**


<img width="579" alt="Screenshot 2024-10-14 at 12 48 34" src="https://github.com/user-attachments/assets/0d102881-1218-4c4a-abff-18f074901ca1">
<img width="572" alt="Screenshot 2024-10-14 at 12 55 58" src="https://github.com/user-attachments/assets/bac1c2d8-b828-49f6-ba6b-59a05a794138">
<img width="570" alt="Screenshot 2024-10-14 at 12 58 35" src="https://github.com/user-attachments/assets/e2497b35-c066-48b6-91c5-41c0592f41ab">

## **Entity Relationship Diagram**

<img width="698" alt="Screenshot 2024-10-14 at 13 06 00" src="https://github.com/user-attachments/assets/7452d9f4-2872-4653-9f9c-d268ddf658a7">

## **Data Flow Diagram**
<img width="692" alt="Screenshot 2024-10-14 at 13 06 24" src="https://github.com/user-attachments/assets/c82eb96f-d30e-4eb4-8066-a3c3faebf975">

### Software Quality Assurance (SQA) Requirements

---

### Test Plan

#### 1. **Testing Approach**

The primary approach to testing for the IE Bank application involves both **unit testing** and **integration testing**. The testing will be performed using the **Pytest** framework to ensure that all the functionality of the banking system works as expected. Below is the outline of the testing approach:

- **Unit Testing**: This will focus on testing individual components of the system, such as functions, models, and APIs. Each component will be tested in isolation to verify that it behaves as expected.
- **Integration Testing**: This will ensure that the different modules work together as a cohesive system. For instance, testing will cover how the account creation feature interacts with the database and how transactions are logged.
- **Automated Testing**: The use of **pytest** and **Flask's test client** will allow for automated running of tests. The tests will be executed in a continuous integration environment to ensure that changes do not introduce new bugs.
- **Test Coverage**: The tests will cover key functionalities of the system, including:
  - User registration and login
  - Account creation and management
  - Transaction processing (transfers, deposits)
  - Error handling for incorrect or invalid operations
  - Edge cases for both valid and invalid input

#### Testing Techniques:
- **White-box Testing**: Used for testing the internal structure and logic of the system (e.g., ensuring proper account creation logic).
- **Black-box Testing**: Focused on testing the system’s functionality without knowledge of the internal code (e.g., API endpoint responses).
- **Boundary Testing**: Ensures that edge cases are handled correctly, such as invalid or missing inputs for creating accounts or performing transactions.
- **Error and Exception Handling**: Tests will check for proper handling of unexpected inputs or errors, including 404 responses and invalid form submissions.

#### Tools:
- **Pytest**: The primary framework for running unit and integration tests.
- **Flask Testing Client**: Used to simulate HTTP requests to the web app and check responses.
- **Coverage.py**: Used to measure the code coverage of the tests to ensure that all important areas of the code are tested.

---

### 2. **Tests to be Performed**

The following tests have been developed for the IE Bank system:

1. **API Tests for Account Creation and Management**  
   - **Test Case**: `test_get_accounts`  
     **Description**: Ensures that the API correctly retrieves the list of accounts from the system.  
     **Expected Result**: HTTP status code `200` should be returned, and the account list should be in the response body.
     **Implementation**: The Flask test client is used to send a GET request to `/accounts`.
     ```python
     def test_get_accounts(testing_client):
         response = testing_client.get('/accounts')
         assert response.status_code == 200
     ```

2. **API Test for Invalid Route**  
   - **Test Case**: `test_dummy_wrong_path`  
     **Description**: Ensures that the system correctly handles requests to invalid routes.  
     **Expected Result**: HTTP status code `404` should be returned.  
     **Implementation**: The test simulates a request to an undefined route (`/wrong_path`).
     ```python
     def test_dummy_wrong_path():
         with app.test_client() as client:
             response = client.get('/wrong_path')
             assert response.status_code == 404
     ```

3. **Account Creation via API**  
   - **Test Case**: `test_create_account`  
     **Description**: Tests the account creation feature by sending a POST request to the `/accounts` endpoint.  
     **Expected Result**: HTTP status code `200`, and the account should be successfully created in the system with the correct attributes.
     ```python
     def test_create_account(testing_client):
         response = testing_client.post('/accounts', json={'name': 'John Doe', 'currency': '€', 'country': 'Lebanon'})
         assert response.status_code == 200
     ```

4. **Model Test for Account Creation**  
   - **Test Case**: `test_create_account_model`  
     **Description**: Tests the **Account** model directly by ensuring that when an account is created, all the fields (name, currency, account number, balance, and status) are correctly set.  
     **Expected Result**: The account should be initialized with the correct values, and the balance should default to `0.0`, while the status should be set to `Active`.
     ```python
     def test_create_account():
         account = Account('John Doe', '€', 'Lebanon')
         assert account.name == 'John Doe'
         assert account.currency == '€'
         assert account.country == 'Lebanon'
         assert account.account_number != None
         assert account.balance == 0.0
         assert account.status == 'Active'
     ```

---

### Test Results and Reporting

Once the tests are run using `pytest`, results will be logged and reported. For automated testing in a continuous integration environment, a test report will be generated with details about:
- **Passed tests**: All tests that returned the expected result.
- **Failed tests**: Any tests that failed, along with error messages and traceback information.
- **Code Coverage**: Using `Coverage.py`, we will measure how much of the codebase is covered by tests, aiming for at least 80% coverage.



