## PRODUCT DESCRIPTION

### Purpose

The IE Bank Account Management System is being enhanced to meet evolving business needs and improve system reliability. This upgrade introduces new features such as the addition of a country field to bank accounts, enhances security, and improves scalability. It also aims to address technical debt, ensuring the system remains maintainable and efficient.

### Features and Capabilities

- **Home Page**: A user-friendly interface that provides easy access to account management functionalities.
- **Country Field**: Users can now input and manage the country associated with their bank accounts.
- **Back-End Enhancements**: The API supports full CRUD operations for bank accounts, including country data.
- **Testing and Monitoring**: Enhanced testing coverage (unit, functional) and monitoring using Azure Insights.

### Objective

The main objective is to improve user experience, ensure robust data handling with the new country field, and enhance system reliability by tackling technical debt, implementing comprehensive testing, and monitoring.

### Why?

IE Bank’s decision to upgrade aligns with their strategy to enhance digital infrastructure, improve customer satisfaction, and comply with regulations by capturing detailed account information, including country data.


## ASSUMPTIONS AND CONSTRAINTS

### Assumptions

It is assumed that the IE Bank project will have uninterrupted access to necessary hardware, software, and network infrastructure. The availability of a development and testing environment is considered critical for the project's success. Additionally, the team assumes that key personnel—developers, testers, and project managers—will remain available for the project's entire duration, with minimal turnover. 

The project presumes that end-users are familiar with digital banking platforms and have access to modern devices capable of supporting the system's requirements. It is expected that users will follow existing operational practices, which allows for streamlined workflows and minimal training for new features. The technical team assumes that the software will integrate smoothly with existing banking APIs and third-party services, such as those for authentication and international payments. Finally, the assumption is that the legal and compliance frameworks, especially related to global banking regulations, will remain relatively stable throughout the project's lifecycle.

### Constraints

- **Compliance**: All developments must adhere to international banking regulations, including GDPR and other regional compliance requirements.
- **Technology Stack**: The project will use the existing vue and Node.js for the front-end and Flask for the back-end, limiting the ability to switch to newer frameworks.
- **Budget**: A limited budget means that feature prioritization will be critical, with a focus on high-impact features in the current phase.
- **Timeline**: The project has strict deadlines, and missing key milestones could delay subsequent phases and affect overall delivery.
- **External Dependencies**: Integration with third-party APIs and service providers may introduce latency, availability issues, or other technical challenges outside the team's control.
- **Scalability**: The system’s design must account for future growth, but any major scaling efforts will be constrained by the current infrastructure and budget.


## GENERAL SYSTEM DESCRIPTION

### System Context

The IE Bank system is a comprehensive digital banking solution comprising three main components: a front-end (IE-BANK-FE), a back-end (IE-BANK-BE), and infrastructure management (IE-BANK-INFRA). These components work in tandem to provide users with banking services such as account management, secure transactions, and scalability. The front-end is built with Vue.js for user interactions, while the back-end, developed in Python, handles business logic and API management. The infrastructure is managed with Azure Bicep, ensuring scalability and deployment across environments.

### System Environments and Modes

The system operates across three main environments: development, user acceptance testing (UAT), and production. Each environment includes its own configurations and parameters, with separate instances to manage testing and deployment. The system supports various operational modes, including normal operations, maintenance, and disaster recovery, ensuring business continuity in the case of unforeseen events.

### User Characteristics

The system serves both internal and external users. External users are typically retail banking customers with basic IT knowledge who interact with the platform through the front-end for account management and transaction-related services. Internal users, such as system administrators and support staff, interact with both the back-end and infrastructure layers for configuration, monitoring, and maintenance tasks.

### Operational Scenarios

Key operational scenarios include users managing their bank accounts (viewing balances, transferring funds, updating personal information), admins deploying and managing infrastructure resources using the infrastructure-as-code (IaC) setup, and continuous integration/continuous deployment (CI/CD) pipelines automating testing and deployments across different environments.

### Standards, Procedures, and Processes Used in this Project

The project follows industry-standard procedures for development and deployment. Source control is handled through GitHub, with automated testing integrated via Pytest for the back-end and Jest for front-end testing. The infrastructure uses Azure Bicep for defining resources and pipelines, ensuring efficient and repeatable deployment processes. Agile methodologies guide the development cycle, with sprints organized for continuous improvement and delivery.


## FUNCTIONAL REQUIREMENTS

1. **Home Page**  
   The home page should feature navigation links to other sections and greet the user. It allows users to access and manage their accounts.

2. **Create Account**  
   Users can initiate account creation by entering their name, currency, and country. Input validation ensures the fields are correct. Once validated, the system generates the account and displays confirmation with the account number.

3. **View All Accounts**  
   Users can view a list of all their accounts, including account numbers, statuses, and associated countries. This data is retrieved from the backend and requires user authentication.

4. **View Account by ID**  
   Users can retrieve specific account details using an account number. The system checks the validity of the account and user permissions before displaying the information.

5. **Currency Field Management**  
   The system displays supported currencies for each account. This data is fetched from the backend and validated for accuracy.

6. **View Account Balance**  
   The system retrieves and displays the current balance of a user's account, ensuring that the user is authenticated and authorized.

7. **Account Status**  
   Users can check if their account is active or inactive. The system verifies that the user has permission before displaying this status.

8. **Delete Account**  
   Users can delete an account by providing the account ID. The system checks that the account exists and the user has permission to delete it before confirming the deletion.

9. **Update Account Name**  
   Users can modify their account name. The system validates the new name before saving changes and displays a success or error message.

10. **Backend Output**  
    When the API receives a GET request, it should respond with a JSON object containing all accounts and their details. API authentication is required.

11. **Backend Unit Testing**  
    Each backend function must undergo independent unit testing to verify correct functionality, with results indicating pass or fail.

12. **Functional Testing for Backend**  
    API routes should be tested to ensure they are functioning correctly. Each route should return accurate data and status codes, verified by automated testing.

13. **Frontend Real-time Updates**  
    The frontend should display real-time updates of the accounts as they are created or modified in the backend. This ensures that the displayed data is current.

14. **Infrastructure Output**  
    The database must be capable of storing and retrieving account information. This includes ensuring data integrity during storage and retrieval operations.

15. **Branch Security**  
    A protection rule should be set on the main branch that enforces pull requests for any code changes. Pull requests must be reviewed and approved before merging.

16. **Automated Backend Testing During Build**  
    Backend tests should automatically run whenever the backend is built, ensuring all tests pass before deployment.

17. **Automated Frontend Testing During Build**  
    Frontend tests must be run automatically during the build process. The build can only proceed if all tests pass successfully.

18. **Web Service Automation**  
    The resources in Azure must be provisioned automatically during deployment, utilizing the infrastructure-as-code files.

19. **Development Environment**  
    The development environment should deploy automatically when code is pushed to any branch, ensuring the latest version is always running.

20. **UAT Environment**  
    The UAT environment must deploy automatically when a pull request is made to merge into the main branch. The system validates the deployment and ensures the UAT environment is up-to-date.

Requirements Traceability Matrix (RTM) Purpose: This matrix will track each of the functional requirements against its corresponding implementation in the system, ensuring that all business needs are met and that testing covers each feature. Columns: Requirement ID (e.g., FR1, FR2…) Description of Requirement Source (e.g., business stakeholder) Test Cases Status (e.g., Implemented, Tested, Pending)

| Req. ID | Requirement                     | Source                | Test Case                                                   | Status   |
|---------|----------------------------------|-----------------------|--------------------------------------------------------------|----------|
| FR1     | Home Page                       | Business              | Home page loads with links and welcome message               | Pending  |
| FR2     | Create Account                  | Business              | User can create account with name, currency, country          | Pending  |
| FR3     | All Accounts                    | Business              | All user accounts are listed with details                    | Pending  |
| FR4     | Account by ID                   | Business              | User can retrieve account details by account number          | Pending  |
| FR5     | Currency Field Management       | Business              | User can view supported currencies for accounts              | Pending  |
| FR6     | View Account Balance            | Business              | Account balance is displayed correctly                       | Pending  |
| FR7     | Account Status                  | Business              | Account status (active/inactive) is displayed                | Pending  |
| FR8     | Delete Account                  | Business              | User can delete account using account ID                     | Pending  |
| FR9     | Name Change                     | Business              | User can update account name                                 | Pending  |
| FR10    | Backend Output                  | API Development Team  | JSON response contains all account details                   | Pending  |
| FR11    | Backend Unit Testing            | API Development Team  | Backend functions are tested independently                   | Pending  |
| FR12    | Functional Testing Backend      | API Development Team  | API routes are tested and functional                         | Pending  |
| FR13    | Frontend Output                 | Business              | Frontend shows real-time updates                             | Pending  |
| FR14    | Infrastructure Output           | Database Team         | Account details are stored and retrieved                     | Pending  |
| FR15    | Branch Security                 | DevOps Team           | Main branch has protection rules                             | Pending  |
| FR16    | Automated Build and Testing (BE)| DevOps Team           | Backend is tested during build                               | Pending  |
| FR17    | Automated Build and Testing (FE)| DevOps Team           | Frontend is tested during build                              | Pending  |
| FR18    | Web Service Automation (Azure)  | DevOps Team           | Azure resources are provisioned using IaC                    | Pending  |
| FR19    | DEV Environment Deployment      | DevOps Team           | Development environment is deployed                          | Pending  |
| FR20    | UAT Environment Deployment      | DevOps Team           | UAT environment is deployed                                  | Pending  |



## NON-FUNCTIONAL REQUIREMENTS

### Security
Configure Azure App Service to enforce HTTPS and use SSL certificates to block unsecured connections. Restrict access to Azure Database for PostgreSQL through firewall rules that limit access to specific IP addresses. Integrate Azure Active Directory to control user authentication and ensure only authorized users can modify the database. Sensitive information like API keys and connection strings should be managed securely via Azure Environment Variables. Use Azure App Service’s security features, such as Web Application Firewall (WAF) and Azure AD authentication, to protect against common vulnerabilities and provide secure user access.

### Availability and Reliability
Enable Azure Application Insights for continuous monitoring of both Azure App Services and PostgreSQL, ensuring early detection of issues during building, deployment, or runtime. Set up Azure Monitor alerts to notify the support team about problems with GitHub Actions, Azure App Services, or the database. Implement auto-scaling rules for Azure App Services to handle traffic spikes efficiently. Enhance database performance with read replicas for Azure PostgreSQL. Utilize deployment slots for blue-green deployments, minimizing downtime during updates. Regular load testing using Azure Load Testing will verify that the system can handle high traffic volumes. Review and apply recommendations from Azure Advisor to optimize performance and reliability.

### Recoverability
Use Resource Manager templates to automatically provision Azure App Services and the PostgreSQL database. The backend and frontend, hosted on Azure App Service, should be capable of quick rebuilding and redeployment in case of failure. Implement point-in-time restore for PostgreSQL to recover from data corruption or accidental deletion. Use deployment slots for quick rollbacks in case of faulty updates. All Azure resources must be deployable via GitHub Actions using Azure CLI or Azure PowerShell to minimize recovery time and reduce manual intervention.

## BUSINESS CONTINUITY

Data redundancy should be achieved by replicating the PostgreSQL database across multiple regional data centers for backups. Use load balancers and failover servers to reroute traffic during failures. Regular disaster recovery drills must be performed to ensure the effectiveness of recovery plans and readiness of staff. A communication strategy should inform users of service status and recovery timelines during disruptions. SLAs must define uptime guarantees and recovery objectives to maintain user trust.

## COST

- **Azure PostgreSQL Flexible Server**: Using the Burstable, Standard_B1ms plan (1 vCore, 2 GiB memory, 640 max IOPS) will cost approximately €25-30 monthly per environment. Committing to Azure Reserved Instances for one or three years can help reduce these costs.
  
- **Azure App Service Plan for Linux**: The Basic B1 plan (1 vCore, 1.75 GiB memory) is estimated at around €13-15 per month per environment. Utilizing Azure Dev/Test pricing for non-production environments will further reduce expenses.
  
- **Azure Application Insights**: The first 5 GB of data ingested monthly is free, and staying within this tier will keep costs at approximately €0. Exceeding this can be mitigated by batching API requests or adjusting polling intervals.

- **Optimization**: Cost efficiency can be improved by leveraging auto-scaling in App Services, monitoring costs with Azure’s cost management tools, and optimizing data retention for logs. Pricing differences across regions may also result in further savings.

The total estimated cost per environment (Production or UAT) ranges from €38 to €45 monthly, with an overall cost of €76 to €90 for both environments.

## SYSTEM MAINTENANCE

- **Software Updates**: Regularly schedule updates to ensure security patches and performance improvements with minimal user disruption.
  
- **Monitoring System**: Implement tools to monitor system performance, error logs, and health metrics to quickly identify and resolve issues.
  
- **User Support**: Provide customer support via a help desk or ticketing system to address user queries and technical issues.
  
- **Documentation**: Keep system architecture, APIs, and user guides updated to assist developers and users alike.
  
- **Disaster Recovery Plan**: Develop a comprehensive disaster recovery plan that includes procedures for restoring services and safeguarding data in the event of system failures.

## SOFTWARE MODELING

### Data Flow Diagram

#### Actors
- **User**: Interacts with the system to perform actions like creating, deleting, or editing accounts.

#### Processes
- **Account Management Process**: Manages account operations, including creating, deleting, and editing accounts.

#### Flow of Data

1. **User**: 
   - Initiates actions (Create, Delete, or Edit Account).
   - Sends requests to the Account Management System.
   - Receives success or failure responses.

2. **Account Management System**: 
   - Processes user requests.
   - Sends account data to the database.
   - Handles inputs such as account name, currency, and edits to existing accounts.

3. **Database**: 
   - Stores and processes account information.
   - Provides feedback on account actions (Created, Deleted, Edited).

## SQA

### Testing Approach

Our testing approach for the IE Bank Account Management System includes various layers to ensure thorough coverage:

- **Unit Testing**: Using pytest, we isolate and test components like the Account model.
- **Functional Testing**: Automated tests validate API endpoint behavior and responses.
- **Integration Testing**: Verifies interactions between the API and database for seamless communication.
- **User Acceptance Testing (UAT)**: Real users will test the system in a production-like environment to validate usability and functionality.

Key activities:
- Developing and maintaining automated test suites.
- Continuous integration tests on code push.
- Manual testing sessions.
- Periodic security and performance testing.

We use the following tools:
- **pytest** for unit and functional tests.
- **GitHub Actions** for continuous integration.
- **Bruno** for API testing and documentation.

### Tests to be Performed

The test suite consists of the following categories:

#### Unit Tests:
- **test_create_account**: Ensures the Account model is correctly initialized and behaves as expected.

#### Functional Tests:
- **Endpoint Tests**: Check basic routes like `/` and `/skull`.
- **Account Management**: Validate CRUD operations (GET, POST, PUT, DELETE) for accounts.
- **Error Handling**: Test 404 errors for invalid paths and 500 errors for improper account operations.

### Detailed Test Explanations

#### Functional Testing:
- **Basic Endpoint Tests**: Validate status codes and content for routes like `/` and `/skull`.
- **Account Management Tests**:
  - `GET /accounts`: Confirms the response returns a 200 OK status.
  - `POST /accounts`: Verifies successful account creation.
  - `GET /accounts/:id`: Ensures specific account retrieval.
  - `PUT /accounts/:id`: Tests update functionality.
  - `DELETE /accounts/:id`: Ensures successful deletion of accounts.
- **Error Handling**:
  - Test for 404 errors on invalid paths.
  - Verify 500 errors when operating on non-existent accounts or with missing fields.

#### Unit Testing:
- **test_create_account**: Validates that the Account model initializes fields like name, currency, and country. Confirms that account number generation, initial balance, and account status work as expected.

### User Acceptance Testing (UAT)

In this phase, real users will test the system in an environment that closely mirrors production. They will perform tasks such as account creation and transactions to ensure that all features work smoothly.









