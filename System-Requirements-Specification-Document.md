## Introduction

<!-- product description:
-->
The IE Bank Corp is a web application designed for bank account management within the IE Institute. The website intends to offer customers including the IE students and staff capabilities to create bank accounts to manage and organize their funds.
<!-- Why the software (or upgrade) is being developed:
 -->
The current IE Bank Corp web application requires an update to implement additional features and functionalities as requested by the business analyst for enhanced customer experience. Additionally, the IT director has requested an examination of the web application's technical debt, including an emphasis on testing the web application post-update. This includes deploying the software into a User Testing Environment (UAT). 
<!-- List the most important features and capabilities:
-->
The key features and capabilities required by the updated web application include: 
 1. The development of a homepage for the web application when users access the root URL of the website serving as the entry point for users 
    to access and navigate their bank accounts.
 2. A new input field, ‘Country' at the time of user account creation.
 3. Unit and functional testing for the backend API code.
 4. Deployment of GitHub flows as a branch-based workflow strategy. 
 5. Use of Azure Insights to enable monitoring of the application 
 6. Deployment of the Acceptance Testing (UAT) environment to test the application before its release to production.
 7. Branch Protection Rules configuration.
<!-- What is the software project intended to accomplish (objectives)
-->
The objectives of the update include: 
 1. Enhanced user experience: by facilitating new functionalities including implementing a homepage, the website will be easier to navigate 
    thereby enhancing user experience. Additionally, by adding a country field to the web application, users will be able to receive a more 
    personalized experience according to their region.
 2. Enhanced system quality: by assessing the technical debt of the IE Bank Corp web app and implementing GitHub flow, collaboration and 
    streamlining enhances as a result.
 3. Enhanced security/testing: with the deployment of the web app into a UAT environment, the risk of crashing and bugs is reduced significantly thereby allowing for quality assurance and smooth deployment during release.
<!-- This section should also summarize the decision to develop software of a particular type. 
For some software types, certain sections are not applicable
 -->
The decision to develop and upgrade the IE Bank Corp web app is rooted in the need for additional functionalities, reliability of deployment, and support in future scaling. 


## Assumptions and Constrains

### Assumptions

<!-- TODO: Provide a list of assumptions that are made in the design of the software.

Assumptions are statements about future situations, beyond the control of the project, 
whose outcome influence the success of a project. Identify basic assumptions upon which 
the specific software requirements depend such that if the assumptions change, the 
requirements also change.

Assumptions include:  
- Availability of a hardware / software platform  
- Developments in technology  
- Availability of personnel 
- Availability of specific equipment
 -->
The development of the upgraded bank account management system is based on the following assumptions:

**1. Availability of a Hardware/Software Platform:**
- It is assumed that the necessary hardware infrastructures will be available for use the whole time until the project is completed, such as the hardware tools needed for deploying the web app onto a User Acceptance Testing (UAT). 
- It is also assumed that the software platform, such as the servers for the web app, the database, and any additional software tools needed will be available and compatible with the features being updated. 

**2. Developments in Technology:**
- It is assumed that there will be no major changes in the technologies used during the deployment of the updates and that if major changes were to arise, the web app would be able to handle possible developments in technology, avoiding unexpected crashes. 

**3. Availability of Personnel:**
- It is assumed that the availability of personnel including the IT Director, Data Analyst, developers, and other members of the project team will be available and active for the entirety of the project up until its completion. 

**4. Availability of Specific Equipment:**
- It is assumed that all necessary equipment, including servers, networking equipment, and testing environments will be available for use for the entirety of the project until completion.

**5. Browser Compatibility:**
- It is assumed that the web application will be compatible with most web browsers and devices and no significant compatibility issues will arise especially on the user’s end. 

**6. Effective Communication Between Departments:**
- It is assumed that there will be constant collaboration between the IT department, business analysts, and other members working on the project. Poor communication between departments could lead to unexpected conflicts and a potential delay in implementing the requirements.

**7. Project Deadline & Completion of Update:**
- It is assumed that the update will be completed by the expected deadline and that no time extension will be required due to unexpected delays. 


### Constraints

<!-- TODO: Provide a list of constraints that are imposed on the design of the software.

Constraints are conditions outside the control of the project that limit the design 
alternatives. Describe any high level items that limit the developer's options for designing 
the software such as: 
- Standards (including hardware and software) Imposed on the Solution  
- Schedule  
- Budget  
- Preferred Software Programming Language(s)  
- Required Development Tools  
- Handling of Security Requirements (if any)  
- Potential Risks 
- Policy and Regulation
 -->
The constraints that may hinder the development of the necessary updates, are outside the control of the project, and potentially may limit the design alternatives include:
 
**1. Standards (including hardware and software) Imposed on the Solution:**
The web application must be compatible with the following software and hardware standards:
- Operating System: Linux-based servers running Ubuntu 22.04 LTS.
- Database: PostgreSQL Flexible Server on Azure, configured with 1 vCore, 2 GiB memory, and 640 max IOPS.
- Application Hosting: Azure App Service Plan (Basic B1 tier). 

**2. Schedule:**
The project follows the following timeline:
1. Analysis: September 4-10, 2024.
2. Design: September 11-15, 2024.
3. Development: September 15-25, 2024
4. Testing: September 26-30, 2024
5. Deployment: October 1-13, 2024
6. Maintenance: as long as the project lives. 

**3. Budget:**
The total allocated budget for this project is $5,454.34 which will be distributed accordingly: 
- All prices are set on the assumption that the project will be completed within the allocated 1-month timeframe.

1. Azure Services: 
- Azure PostgreSQL Flexible Server  Burstable B1ms instance (1 vCore, 2 GiB memory):
    - Development Environment: $12.41/month
    - UAT Environment: $12.41/month
    - Total PostgreSQL (2GB) Cost: $24.82 
- Azure App Service Plan (B1 - 1 Core, 1.75 GB RAM, 10GB storage)
    - Development Environment: $54.75/month
    - UAT Environment: $54.75/month
    - Total App Service Plan Cost: $109.5
- Azure Insights(Auxiliary Logs)
   - Assuming 100 GB of log data /month
    - Development Environment: 100 GB x $0.10/GB = $10 per month
    - UAT Environment: 100 GB x $0.10/GB = $10 per month
    - Total Application Insights Cost: $20 
- Total Azure Services Cost: $154.34

2. Salaries:
    - Backend Developer: $50/hour, 50 hours
       - Total: $2,500
    - Frontend Developer: $45/hour, 40 hours
       - Total: $1,800
    - QA Engineer: $40/hour, 25 hours
       - Total: $1,000
    - Total Salaries: $5,300
- **Total Project Estimated Cost: $5,454.34**

**4. Preferred Software Programming Language(s):**
- The following technologies/languages are needed for the development of the project:
   - Backend: Python, using Flask as the web framework.
   - Frontend: HTML+CSS, JavaScript, Vue (Vue.js framework).
   - Database: SQL (PostgreSQL in production, SQLite for local and testing environments)

**5. Required Development Tools:**
- Version Control: Git.
- Frontend Development: Visual Studio Code with support for Vue.js, HTML, CSS, and JavaScript.
- Backend Development:
   - Python 3.11.5 with Flask, Flask-SQLAlchemy, and associated libraries.
   - PostgreSQL (for production) and SQLite (for local).
- Package Management:
   - Node.js (for managing frontend dependencies and running Vue.js applications).
   - npm (Node.js package manager).
- CI/CD and Deployment:
   - GitHub Actions for Continuous Integration/Continuous Delivery (CI/CD).
- Cloud Infrastructure:
   - Azure App Service for hosting.
   - Azure PostgreSQL Flexible Server for the database.
   - Azure Application Insights for monitoring.
- Development Environment:
   - Visual Studio Code as the IDE for both backend and frontend development.
   - Python Virtual Environments on the backend.

**6. Potential Risks:**
1. Unexpected bugs and crashes: Developers may encounter unexpected bugs or crashes throughout the project development and must be prepared with a problem-solving approach.
2. Delays: A potential risk includes setbacks that may delay project completion.
3. Unfamiliar tools: Developers may encounter and have to work with tools that they are unfamiliar with.
4. Inefficient coding: A potential common risk includes coders being too invested in a specific section of code which may lead to extensive coding with no added value. 
5. Failure with testing: Developers may encounter failed attempts with testing and must be able to resolve the errors and ensure adequate and proper testing of the system. 
6. Deployment Issues: A common potential risk includes multiple setbacks when attempting to deploy the environment into different environments - project members must be prepared to deal with such setbacks and ensure enough time is allocated to deal with them

**7. Policies and regulations:**
- GitHub Flow: All development must follow the GitHub Flow branch-based workflow strategy. This includes working on feature branches, creating pull requests for review, and merging into the main branch only after the code has been reviewed and tested.
- Code Reviews: based on the branch protection rules configured, all code changes require approvals. Changed code must be reviewed and approved before merging, this is to ensure everyone is on the same page and up to date as well as to ensure extra caution to changes being made. The change will undergo peer review before being merged into the main branch to ensure code quality and prevent bugs.


## General System Description

### System Context

<!-- TODO: Describe the functions of each component and identify the respective interfaces (frontend, backend, database)
 -->
**1. Frontend:**
- Function: The front end works as the user interface for the web application, it allows users to access and manage their bank accounts and submit data such as creating new accounts and specifying their country. Users interact directly with the front end via a web browser.
- Interfaces: The front end communicates with the backend through RESTful APIs. It makes requests to the backend and receives JSON responses from the API.

**2. Backend:**
- Function: The backend is responsible for processing business logic, handling requests from the frontend, performing operations, and ensuring that the data is passed to and from the database. The backend interacts with the front end (through APIs) and the database (through SQLAlchemy).
- Interfaces: The backend exposes RESTful APIs that the frontend calls to fetch or update data. It also interfaces with the database (PostgreSQL in production, SQLite in development) using SQLAlchemy.

**3. Database:**
- Function: The database stores all the data, such as user information, account details, and any additional data related to the bank accounts. The backend communicates with the database to retrieve the data needed.
- Interfaces: The backend interacts with the database to retrieve, insert, update, and delete records. SQLAlchemy is used to abstract the database interactions.

### Infrastructure Architecture design

<!-- TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview
-->
![IMG_98605813E045-1 2](https://github.com/user-attachments/assets/ecbb8612-ce03-4e06-a21e-7ddcccb90afa)

**Necessary Components:**
1. GitHub Repositories: 
   - Frontend: ie-bank-fe-2024
   - Backend: ie-bank-be-2024
   - Infrastructure: ie-bank-infra-2024

2. Azure Secrets and Environmental Variables:
   - The Azure credentials and environment variables are necessary to deploy to the development and UAT environments.

3. Resource Groups:
   - DEV environment: BCSAI2024-DEVOPS-STUDENTS-A-DEV
   - UAT environment: BCSAI2024-DEVOPS-STUDENTS-A-DEV

4. Azure App Service:
   - Frontend: hosts the Vue.js frontend for both the development (Akhreiche-fe-dev) and the UAT (Akhreiche-fe-uat).
   - Backend: hosts the Flask API backend for both the development (Akhreiche-be-dev) and the UAT (Akhreiche-be-uat).

5. Azure PostgreSQL Flexible Server:
   - Database for Development: Akhreiche-dbsv-dev is a PostgreSQL flexible server to store the user account information in the DEV environment.
   - Database for UAT: Akhreiche-dbsv-uat is a PostgreSQL flexible server instance for UAT that mirrors the production setup for testing purposes.

- Necessary Configurations:
   - GitHub Actions: must be configured for CI/CD pipelines to automate testing and deployment whenever changes are committed to a branch.
   - Azure Credentials: The Azure credentials must be configured as secrets to ensure we do not expose the sensitive data. 
   - The resource groups listed above must be configured.

### Environments design

<!-- TODO: Describe the environments the proposed system requires: local development environment, cloud  development environment and user acceptance test environment.

Describe the purpose of each environments and the components they are made of.
-->
**1. Local development environment:**
- Purpose of the Environment: The purpose of the local development environment is to build, test, and debug the codes locally before we deploy them to the cloud or UAT environment. This is to ensure everything works on our local computers first, so we can make all the necessary changes, updates, or fix the errors encountered without affecting the other environments. 
- Components: 
   - Frontend: The components of the local development environment are firstly the frontend which includes the Vue.js application running locally through Node.js allowing us to run JavaScript code outside the browser. 
   - Backend: The backend consists of a Flask API, which runs locally using Python.
   - Database: A lightweight SQLite database used for local data storage.

**2. Cloud Development Environment:**
- Purpose of the Environment: The purpose of the cloud environment is to test the application that we have developed locally on a cloud setup. This is done to ensure that the application is able to run in different environments and to detect if there are any issues that appear when trying to deploy them so that they can be taken care of early in the development process. This helps us identify and fix problems that would not appear in the local environment.
- Components:
   - Frontend: Deployed via Azure App Service, running the Vue.js frontend in a cloud setting.
   - Backend: The Flask API is deployed to the cloud using Azure App Service, where Python is configured to run Flask on a scalable server.
    - CI/CD: GitHub Actions are used for continuous integration and continuous deployment to the cloud environment when code is pushed to the relevant branches (non-main branches).

**3. User Acceptance Environment (UAT):**
- Purpose of UAT environment: this environment serves as the last final test environment before the system is deployed to production. End users, stakeholders, and others are able to interact with the application at this point to make reviews, provide feedback, and more. The UAT environment mimics the actual production environment as closely as possible allowing for a preview of what will happen on production day. 
- Components:
   - Frontend: Deployed on Azure App Service with the same configurations as the production environment ensuring consistency.
   - Backend: Flask API deployed on Azure App Service (same as production). Azure PostgreSQL Flexible Server is used for the database, using the same configuration as production (Burstable Standard_B1ms tier).
   - Azure Application Insights is used to monitor the performance and check for errors, and user behavior in the UAT environment (ensures that any issues are detected before production release)
   - CI/CD: GitHub Actions used for automated deployment to UAT upon merging code into the main branch / triggering a pull request to main.

### Release strategy

<!-- TODO: Describe how you have designed your release strategy. Include a description of the elements you need in order to deploy your code and infrastructure to each of the environments you have defined.
-->
The release strategy is designed to ensure a smooth deployment of the code and infrastructure onto the 3 environments: local development, cloud development, and UAT environment. GitHub Actions are used for Continuous Integration/Continuous Deployment (CI/CD) and the GitHub Flow branching model is used to manage changes and releases. 


**- Stage 1: Development:**
  - The new features and required changes will be integrated/developed in a branch separate from the main and every time new changes are made locally, they are committed and pushed to the branch in GitHub. 
  - Code is then merged into the development branch when the feature developments are complete and the tests are passed.

**- Stage 2: Deploying to development environment:**
- Once the code is committed to the branch, it will automatically be deployed to the development environment using Actions on GitHub.
- In this stage, any issues identified are fixed and resolved before moving on to deploying on to the UAT environment. 

**- Stage 3: Deploying to UAT:**
- Once the code has been tested, a pull request is created to merge the changes from the development branch into the main branch. 
- When the pull request is approved, the development branch will be merged to the main branch which then  GitHub Actions will trigger its deployment to the UAT environment.

**- Stage 4: Validation Stage:**
- Everything will get reviewed by end users, stakeholders, and especially the business analyst to make sure that all the requirements are met before deploying to production. 
- If any issues or necessary changes are identified, they will be fixed and, merged into the main branch. 

**- Stage 5 (final stage): release to production:**
- Once all 4 stages have been completed, the code will be ready to be released to the production environment, where it will be open and available for use. 

Elements needed for each stage:

**- stage 1:**
- GitHub Flow branching model: A separate branch is created for new changes/features to be committed to.
- Node.js and Vue.js: for frontend development running locally on the app.
- Flask and SQLite: for backend and local database usage.
- Local Testing Tools: PyTest for the backend.

**- stage 2:**
- Github Secrets and environment variables.
- GitHub Actions: allows to automatically trigger deployments to the cloud environment after successfully committing to the development branch.
- Azure App Service (Cloud Development): where the frontend is hosted (Vue.js) and backend (Flask) applications in a cloud environment.
- Azure PostgreSQL: used for testing with a cloud-based database rather than SQLite used locally.
- Monitoring Tools: Application Insights to track performance and errors during testing.

**- stage 3:**
- GitHub: a pull request is created to merge the changes from the development branch to the main branch.
- Code Review Process: the code is reviewed to ensure there are no issues before deploying to UAT.
- GitHub Actions: automatically deploys the code to the UAT environment once the pull request is approved. 
- Azure App Service (UAT): hosts the UAT environment for testing with stakeholders.
- Azure PostgreSQL (UAT): the UAT database.

**- Stage 4:**
- Stakeholders and Business Analysts: they will perform user acceptance testing to make sure that all the features meet business requirements - and provide feedback/request changes if necessary.

**- stage 5:**
- Not in the scope of the required update for October 13, but it is assumed to follow the same strategy used in this project such that GitHub - Actions will be used to trigger the final deployment to the production environment after all validations and tests are done and passed.

## Functional requirements

<!-- TODO: describe 20 functional requirements. These requirements should describe high-level business functions performed by the system. Each requirement should be uniquely numbered and identified for traceability.  
- Describe engineering algorithms and business rules to be used in general terms  
- Describe sources of inputs (manual data entry, read files, etc.) 
- Describe the range of validity of input and validation  
- Describe any processing requirements: such as validity checks, sequence of operations, error handling, or responses to abnormal situations and degraded operations  
- Describe the outputs required: such as report formats, plotting, etc. 
- Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM) helps track the requirements and features of the software throughout the software process.
-->

**1 - Create Account**  
Description: Users must be able to create a bank account.  
Input: Users must manually enter their data (full name, country, currency.  
Validation: Ensure all entered details are valid.  
Output: The user's bank account is created, and a notification of verification is displayed on the screen.  
Processing Requirements: Error handling for invalid inputs.

**2 - Delete Account**  
Description: Users are able to delete their accounts from the system.  
Input: The user selects "delete".  
Validation: Ensure the account has been removed from data stores.  
Output: A confirmation message and removal of the account from the system.

**3 - Login**  
Description: Existing users are able to log into their accounts in the system.  
Input: User’s username and password.  
Validation: Ensure the user has entered the correct credentials.  
Output: The home page of the user account has user details.  
Processing Requirements: Error handling for incorrect/unknown credentials.

**4 - User Logout from Session**  
Description: The system must allow users to log out of their session.  
Input: User pressing the logout button.  
Output: The user is logged out, and the session is terminated.  
Processing Requirements: Terminate the session and redirect to the general homepage.

**5 - Change Username/Password**  
Description: The system allows users to change their password or username.  
Input: Manually entered data by user - (email, new password/username).  
Validation: Ensure the email exists, the user has a valid account, and the password/username meets requirements.  
Output: Confirmation message of the change.  
Processing Requirements: Validity checks for email, strong password, and username uniqueness. Error handling for invalid email or weak password/unavailable username.

**6 - Notifications**  
Description: The system notifies users with important information (e.g., recent transactions, deposits).  
Output: Email notification.  
Processing Requirements: Notifications are triggered based on predefined events.

**7 - Two-Factor Authentication**  
Description: The system requires two-factor authentication for account login and money transfers.  
Input: Verification code entered by the user.  
Validation: Ensure the code entered is valid.  
Output: The user is allowed to proceed with the action.

**8 - Deposit into Account**  
Description: Users can deposit money into their bank accounts.  
Input: The user enters the amount to be deposited.  
Validation: Ensure the amount is greater than zero.  
Output: Account balance is updated, and a confirmation notification is sent via email.  
Processing Requirements: Error handling for invalid amounts.

**9 - Transfer Money**  
Description: Users can transfer money to other users' accounts.  
Input: Amount of money to transfer and recipient details.  
Validation: Ensure the user has sufficient funds and the recipient is a valid user.  
Output: Updated balances for both accounts and a confirmation message.  
Processing Requirements: Ensure the recipient account exists and the sender has sufficient funds. Error handling for insufficient funds or invalid recipient.

**10 - Withdraw from Account**  
Description: Users can withdraw money from their bank accounts.  
Input: The user enters the amount to withdraw.  
Validation: Ensure the amount requested is available in the account and is greater than zero.  
Output: Updated account balance and a confirmation message sent via email.  
Processing Requirements: Error handling for insufficient funds.

**11 - Add a Limit on Max Transactions per Day**  
Description: The system allows users to set a maximum transaction limit per day.  
Input: Maximum amount entered by the user.  
Validation: Ensure the limit is greater than zero.

**12 - See Transaction History**  
Description: The system allows users to see their transaction history with the date, amount, and description.  
Input: 'See transaction history' button pressed by the user.  
Output: A list of the user's transactions ordered by the latest transaction first.

**13 - Request Money from Another Account**  
Description: Users can request money from another user in the same banking system.  
Input: User selects the amount and the account from which they are requesting money.  
Output: The recipient receives a request notification, and the transaction is completed once the recipient approves the request.

**14 - Create a Savings Account**  
Description: The system allows users to create a savings account, separate from their main account.  
Input: User selects the option to create a savings account.  
Output: A new savings account is created and displayed in the user's list of accounts.

**15 - View Account Details**  
Description: Users can view all the information about their account, including the account number, current balance, interest rates, and recent activity.  
Input: User selects an account to view.  
Output: The system displays the full account details, including transaction history.

**16 - Edit Account Details**  
Description: The system allows users to edit their account details, including their country, name, and currency.  
Input: The user inputs the changes by selecting the "Edit" button.  
Output: The system updates the user's profile with the new details.

**17 - Export/Download Transaction History**  
Description: Users can export or download their transaction history as a PDF.  
Input: User selects an account and a date range, and chooses to download the transaction history.  
Output: The system generates a downloadable file of the transaction history.

**18 - Set Up Automatic Payments**  
Description: Users can set up automatic payments for recurring bills (e.g., rent, utilities).  
Input: User selects an account, sets the recipient, amount, and schedule.  
Output: The system processes payments on set dates and notifies the user after completion.

**19 - Lock/Unlock Card**  
Description: Users can temporarily lock or unlock their bank card.  
Input: User selects the card to lock/unlock.  
Output: Card is locked, preventing transactions, or unlocked to allow transactions, with user notification.

**20 - Session Time-out**  
Description: After 30 minutes of inactivity, the session ends, the user is logged out, and a "session timeout" message is displayed.  
Input: No input for 30 minutes.  
Output: User is logged out of the account and the session-timeout message is displayed.

# Requirements Traceability Matrix (RTM)

| **Requirement ID** | **Description** | **Input** | **Validation** | **Processing** | **Output** | **Engineering Algorithms/Business Rules** |
|--------------------|-----------------|-----------|----------------|----------------|------------|------------------------------------------|
| FR1 | Create Account | Name, Country, Currency (manual entry) | Ensure that all fields are filled correctly (non-empty) | Error handling for invalid data. Account creation logic | User account is created, and confirmation is displayed | Account creation algorithm generates a unique account number; business rules include ensuring user is above the minimum age (18+) and each currency must be from a pre-approved list |
| FR2 | Delete Account | User selects "Delete" | Validate account existence and removal | Remove account from database | Confirmation of account deletion | Deletion requires verification, and business rules include preventing deletion if there are unresolved transactions |
| FR3 | Login | Username, Password | Ensure credentials are valid | Validate user credentials against stored data, handle failed attempts | User logged in or error message for invalid credentials | Algorithm includes hashing passwords with encryption (e.g., SHA-256); 3 failed attempts trigger account lock |
| FR4 | User Logout from Session | Logout button press | No validation required | Terminate session and redirect to homepage | User logged out, redirected to general page | Session handling algorithm clears session data and cookies, ensuring no active tokens remain after logout |
| FR5 | Change Username/Password | Email, new username/password | Ensure valid account, email exists, and password is strong | Error handling for invalid email or password strength | Confirmation message of updated credentials | Password change follows security rules like password length (min 8 characters), must contain alphanumeric symbols, and username cannot be reused |
| FR6 | Notifications | No input (triggered by system events) | No validation required | Trigger based on system events like deposits, withdrawals, etc. | Email notification sent to the user | Notification system uses business rules to trigger based on event types and user preferences (email/SMS alerts) |
| FR7 | Two-Factor Authentication | Verification code entered by user | Ensure correct verification code | Verify user’s code for login or money transfers | User proceeds with login or transfer | Business rules require two-factor codes to expire after 5 minutes, and only two attempts are allowed before the code is invalidated |
| FR8 | Deposit into Account | Deposit amount (manual entry) | Ensure amount is greater than zero | Validate amount and update balance | Updated balance and email confirmation sent to user | Deposit algorithm ensures transaction log is updated and generates receipt confirmation; deposits greater than $10,000 trigger a fraud check per compliance rules |
| FR9 | Transfer Money | Amount, recipient details | Ensure sufficient balance and valid recipient | Validate recipient’s existence and sender's balance | Updated balances for sender and recipient, confirmation sent | Transfer algorithm verifies sender’s balance, ensures recipient exists, and records transaction history in both accounts; transfers above a threshold (e.g., $5,000) may require manager approval |
| FR10 | Withdraw from Account | Withdrawal amount (manual entry) | Ensure sufficient funds and amount is greater than zero | Validate balance and process withdrawal | Updated account balance, email confirmation | Withdrawal algorithm updates account balance in real-time and records transaction; withdrawals over the daily limit trigger alerts |
| FR11 | Add a Limit on Max Transactions per Day | Maximum limit amount (manual entry) | Ensure amount is greater than zero | Validate limit and apply for user account | Maximum limit is set, confirmation displayed | Rule engine restricts user from performing transactions that exceed daily limits, and logs rejected transactions for auditing |
| FR12 | See Transaction History | No input (user clicks to view) | No validation required | Query transaction history from the database | Display user's transaction history, ordered by date | Transaction history query fetches records based on time period and account type; maximum transaction history retrieval is limited to 12 months unless extended |
| FR13 | Request Money from Another Account | Amount, requesting user details | Ensure valid account and sufficient funds | Process request and notify the user | Request sent to recipient, transaction processed upon approval | Request algorithm ensures recipient consent before transaction, and pending requests are stored until accepted or rejected by the recipient |
| FR14 | Create a Savings Account | User selects "Create Savings Account" | No validation required | System creates new savings account | New savings account is displayed in the user's accounts list | Savings account creation follows rules like minimum deposit requirement and interest rate configuration based on account type |
| FR15 | View Account Details | User selects an account | No validation required | Fetch account details from the database | Display full account details to the user | Account detail retrieval includes fetching current balance, interest rate, and last transaction date, ensuring data is up to date in real time |
| FR16 | Edit Account Details | User inputs changes (country, name, currency) | Ensure fields are valid and non-empty | Update user profile and account details | Confirmation of updated account details | Editing requires verification via email or SMS for sensitive fields (name, currency); changes are logged for compliance |
| FR17 | Export/Download Transaction History | User selects account, date range | Validate date range selection | Fetch and export transaction history to PDF | PDF generated and downloaded by the user | Export function compresses data into a PDF, ensuring formatting consistency; business rule restricts export to transactions up to 24 months old unless an admin override is applied |
| FR18 | Set Up Automatic Payments | Account, recipient details, amount, schedule | Ensure valid recipient and schedule | Schedule recurring payments based on user input | Payments processed, notification sent after each | Scheduler sets up recurring transactions, ensuring sufficient balance before each payment, with a reminder sent 1 day before each transaction |
| FR19 | Lock/Unlock Card | User selects the card | No validation required | Process lock/unlock request in the system | Card status updated, notification sent | Lock/unlock function immediately prevents or enables transactions using the card; business rules apply for fraud detection, alerting the user if suspicious activity is found |
| FR20 | Session Timeout | No input (triggered by inactivity) | No validation required | End session after 30 minutes of inactivity | User is logged out of the account and the session-timeout message is displayed | Session timeout algorithm triggers automatically after 30 minutes of inactivity, with alerts logged in the system for security compliance |



## Non-functional requirements

### Security

<!-- TODO: describe 5 non functional requirements for application system security controls applied for each environment;

Reference links:
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview-security
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security
-->
1. Authentication 
- Description: The system must implement an authentication mechanism so that no unauthorized users access any of the environments.
- Authentication of coders, using Azure Active Directory to manage access permissions and Role-Based Access Control (RBAC) to decide who can change certain critical resources.

2. Data Encryption
- Description: All important user data, such as personal details and account information, must be encrypted to keep it secure.
- Encrypt data in the SQLite database for testing, and ensure all communication between the backend and front end uses HTTPS protocol for secure transmission.

3. Logging and Monitoring
- Description: The system must monitor and log activity to catch any unauthorized access or breaches.
- Using basic logging during testing and using Azure’s application insights and logs to detect such breaches. 

4.  Firewalls
- Description: The system requires firewalls to block unauthorized users from accessing critical data from the backend and database.
- Using Azure Firewall & restricting API & restricting API access to specific IP addresses. 

5. Secure Remote Access (VPN)
- Description: using Virtual Private Networks (VPNs) to provide secure remote access for employees working remotely.
- A VPN will encrypt the internet traffic, ensuring that sensitive data transmitted over public network is protected from interception. 


### Availability and reliability

<!-- TODO: describe 5 non functional requirements for system availability, which is the time when the application must be available for use and times that are most acceptable for maintenance; and for system reliability, which is the probability that the system will operate without failure over a specified time period. Reliability aims to minimize system failures and downtime, while availability aims to maximize operational time.

Reference links:
- Service Level Agreements (SLA) for Azure Services: https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1
- Product availability: https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/
- Azure reliability documentation: https://learn.microsoft.com/en-us/azure/reliability/overview
- Reliability guides by service: https://learn.microsoft.com/en-us/azure/reliability/overview-reliability-guidance
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server

-->

1. System Availability:
- Description: The system must be available 24/7.
- Maintenance should happen outside business hours, outside of peak time. 
- Azure App Service and Azure PostgreSQL must meet the 100% uptime

2. Recovery from crashes: 
- Description: In case the system crashes, the system must recover in a maximum of 3 minutes.   
- using Azure Availability Zones for redundancy and automatic failover for Azure PostgreSQL.

3. Scheduled Downtime:
- Description: Maintenance cannot last for more than 5 hours per month and must only take place after peak times (1 AM-6 AM)  
- Users must be notified about any scheduled downtime users 72 hours before its schedule. 

4. System Monitoring and Alerts:
- Description: The system must have real-time monitoring to detect any issues.
- Using Azure Application Insights to track the system with alerts for any problems.

5. Backup System: 
- Description: The system must have backups to ensure no critical data loss.
- Enable Point-in-Time Recovery (PITR) for PostgreSQL and Auto-Scaling for Azure App Service.

### Recoverability

<!-- TODO: describe 5 non functional requirements for system recoverability, which is the ability to restore the system to a specified operational level after a disaster or other failure. Recoverability aims to minimize the time and data lost during a system failure.

Reference links:
- Disaster recovery overview: https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server
-->

1. Point-in-Time Recovery (PITR) for Database:
- Description: In case of any crash, the system must be able to recover the database to any instance in the past week to minimize data loss. 
- Enable PITR for PostgreSQL with automated backups.

2. Automated Backups:
- Description: Daily automated backups must be enabled for the database. 
- Backups must be stored in a secure location and available for use at the point of failure.  

3. regular recovery testing:
- Description: the recovery strategies should be regularly tested so that at times of crashes, the appropriate measures can be taken and we are ensured that they will work as expected. 
- Weekly recovery testing will take place to simulate failures and ensure the system can meet the recovery goals.

4. Crash Alerts:
- Description: The system must have automatic immediate alerts when a crash happens so that it can be attended to as quickly as possible.  
- real-time alerts using Azure Monitor or Application Insights to receive notifications of any problems in the system in real-time. 

5. Data Integrity Verification:
- Description: After any recovery that takes place due to problems, the system must ensure that the integrity of the recovered data is maintained to prevent any data corruption.
- Automated integrity checks after recovery to verify that the restored database is accurate and consistent. 


### Business Continuity

<!-- TODO: describe 5 non functional requirements for business continuity, which is the ability of an organization to maintain essential functions during, as well as after, a disaster has occurred. Business continuity aims to minimize the impact of a disaster on the organization.

Reference links:
- Business Continuity Management Program: https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program
-->
1. Constant Availability of Services:
- Description: essential services like login and account management must always be available, even during a disaster.
- Using Azure Availability Zones to ensure 24/7 access to critical services.

2. Disaster Recovery Plan 
- Description: The system must have a disaster recovery plan and mechanisms to switch to backup servers in case of a system failure or crash.
- Using cloud-based services such as Azure Availability Zones ensures that the system can still be used even if one region fails. This strategy helps maintain service continuity, prevent data loss, and ensure users have full-time access to essential services.

3. Protection of Data During Disaster: 
- Description: The system must implement a mechanism to ensure that all important data does not get lost during and after a disaster.  
- Using a mechanism such as data replication ensures that critical data is continuously copied to different locations. Azure Geo-Redundant Storage allows us to do this by automatically replicating data to other regions. 

4. Notifications During Disaster:
- Description: There must be a notifying mechanism used to alert stakeholders and users during large system crashes.
- Automated notifications can be sent through email to keep everyone updated about the status of the system so that the appropriate actions can take place quickly. 

5. Regular Testing
- Description: there must be regular testing done to ensure that there are no weaknesses in the system that could lead to disasters.  
- Using Azure Security Center, we can run regular diagnostics on the system to test everything from the network security to performance bottlenecks. 

### Cost management

<!-- TODO: describe 5 non functional requirements for cost management, which is the process of planning and controlling the budget of a project or business. Cost management aims to minimize the cost of the project or business.

Reference links:
- Gets started: Manage cloud costs: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/manage-costs
- Azure App Service: https://azure.microsoft.com/en-us/pricing/details/app-service/linux
- PostgreSQL: https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/
-->

1. Cloud Cost Monitoring and Alerts:
- Description: The system must use real-time cost monitoring tools to track usage of cloud resources and send alerts when spending exceeds a set budget.  
- using Azure Cost Management, allows teams to monitor their current cloud resource usage and spending in real-time. 

2. Deallocation of unused/inactive resources:
- Description: The system must automatically deallocate unused resources to avoid unnecessary spending.
Resources such as virtual machines that are left running for a long time and are not being used will result in high costs. Implementing automated deallocation for non-essential services outside of peak outers will help reduce the high costs of resources. 
- Using Azure Automation or AWS Auto-Scaling to manage this ensuring resources are only active when needed/are being used. 

3. Using free plans: 
- Description: The system should use the available free plans of cloud providers whenever possible to reduce costs.
- By leveraging free plans for non-critical jobs, costs will significantly reduce - Use Azure Free Services. 

4. Monthly Spending Reports:
- Description: Monthly spending reports should be generated to be able to identify where high costs are coming from and identify if unnecessary spending on resources is taking place. 
- Using Azure Cost Management to produce these detailed spending reports. Allows us to identify where and how budgets are budgets spent. 

5. Scaling Resources during peak times: 
- Description: the system should be able to automatically allocate and deallocate resources based on demand. During peak hours, more resources should be allocated and then deallocated when they are not needed anymore. 
- Azure Autoscaling allows for dynamic scaling of resources based on demand and ensures that you only pay for the resources you use. 


### System maintenance and support

<!-- TODO: describe 5 non functional requirements for system maintenance and support, which is the process of maintaining and supporting the system for end users in production. System maintenance and support aims to minimize the time and effort required to maintain and support the system.

Reference links:
- Azure Monitor overview: https://learn.microsoft.com/en-us/azure/azure-monitor/overview
- Azure Application Insights overview: https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview
- Overview of Log Analytics in Azure Monitor: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
- Apply design principles and advanced operations: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/design-principles
- Workload operations in cloud management: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/considerations/workload

-->

1. Regular Updates:
- Description: the system must be constantly up to date with new technologies integrated to support functionality, ease of use, system features, security measures, and more to enhance user experience. 
- Using Azure's automatic patching will help ensure that the critical systems are updated regularly without having to do it manually.

2. Customer Feedback-Loop:
- Description: a customer feedback loop should be used to maintain customer loyalty and support and enhance system quality by implementing requested features and improvements. 

3. Monthly system performance reports:
- Description: The system should generate monthly reports indicating frequently seen issues, vulnerabilities, or bizarre activity seen during that month.
- This allows for regular issues to be addressed and prevention strategies to be implemented to ensure vulnerabilities do not cause problems in the future. 
- Using tools such as Azure Monitor or AWS CloudWatch allows us to gather the system performance data needed so vulnerabilities and weaknesses can be identified and prevention strategies can be applied.

4. Using Version Control
- Description: All changes made to the software must be documented and version-controlled in case of a crash or incorrect implementation of something, it can be traced and viewed to fix the error-causing changes. 
- Using version control such as Git - Git takes ‘screenshots’ of the code at each stage of development. These snapshots allow us to have history logs of the code in case any change causes some time of error that can be reversed or fixed. 

5. Database Maintenance 
Description: The databases must be regularly maintained and checked to ensure that it is working properly and is optimized to ensure performance doesn't worsen over time.
Regular database maintenance such as clearing unused data is crucial to ensure fast and reliable access to the database. Tools like Azure SQL Database Advisor can be used to maintain the database and the chance of downtime. 


## Software modelling

### Use Case and Sequential model

<!-- TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (*), street, city, state, zipcode(*), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

-->

| Use Case 1  | Create a User Account |
|----------------|-----------------------|
| **Summary**    | In order for a user to be able to utilize the system and its functions, a new user must create an account. |
| **Basic Flow** | 1. The user selects ‘Manage Accounts’ from the home page. <br> 2. The system redirects the user to the Account Management page. <br> 3. The user selects ‘Create Account’. <br> 4. The system requests a Name, Currency & Country. <br> 5. The user enters their name, currency, and country. <br> 6. The system checks that all fields have been entered with user data. <br> 7. The system assigns the user a unique account number/ID. <br> 8. The system displays the user's Account Name, Number, Balance, Currency, Country, Status, and Actions (Edit/Delete), as well as an “Account Created Successfully!” message. |
| **Alternative Flows** | **Step 4**: If the user fails to enter any of the fields, a “please fill in this field” message is displayed, and the use case repeats from step 4. |
| **Extension Points** | None |
| **Preconditions** | The user must have an internet connection. |
| **Postconditions** | The user can now edit or delete their account details if they wish to. |

![IMG_92A7A3CAAADD-1](https://github.com/user-attachments/assets/6d5a4a83-3ae9-44e0-8471-8d2e41991476)


| Use Case 2  | Update User Account Name |
|----------------|--------------------------|
| **Summary**    | A user can update their account Name. |
| **Basic Flow** | 1. The user navigates to the home page. <br> 2. The user selects ‘Manage Accounts’. <br> 3. The system redirects the user to the Account Management page. <br> 4. The user navigates to their account details and enters ‘Edit’ under Actions. <br> 5. The system requests the new input for ‘Name’. <br> 6. The user enters their Name with the changes wanted. <br> 7. The system checks that the input has not been left empty. <br> 8. The system displays the user’s account information with the updated name and an “Account Updated Successfully” message. |
| **Alternative Flows** | **Step 6**: If the user attempts to modify the account name and leaves the field empty, a “please fill in this field” message is displayed, and the use case repeats from step 7. |
| **Preconditions** | The user must have already created an account. |
| **Postconditions** | The user’s account details are saved with the latest changes. |

![IMG_BBF06270ADA7-1](https://github.com/user-attachments/assets/c8d4480c-740a-40d6-a7b6-2c5d1ee9cb27)

| Use Case 3  | Delete User Account |
|----------------|---------------------|
| **Summary**    | A user can delete their existing account. |
| **Basic Flow** | 1. The user navigates to the home page. <br> 2. The user selects ‘Manage Accounts’. <br> 3. The system redirects the user to the Account Management page. <br> 4. The user navigates to their account details and enters ‘Delete’ under Actions. <br> 5. The system deletes the account, removes it from the display, and outputs an “Account Deleted Successfully!” message. |
| **Alternative Flows** | None |
| **Preconditions** | The user must have already created an account. |
| **Postconditions** | The user’s account is deleted from the system. |

![IMG_5852ACC8C9D7-1](https://github.com/user-attachments/assets/dcf5ddcc-9188-47f7-a383-0ed32fe3e158)


### Entity relationship diagram

<!-- TODO: Add an entity relationship diagram that represents the data model of the system. -->

<img width="866" alt="Screenshot 2024-10-14 at 12 36 37" src="https://github.com/user-attachments/assets/8d473276-784f-4274-a267-710f64d480fd">


### Data flow diagram

<!-- TODO: Add a data flow diagram that represents the data flow of the system. -->
Context Diagram (level 0 DFD):
<img width="976" alt="Screenshot 2024-10-14 at 13 13 26" src="https://github.com/user-attachments/assets/d37a805d-9aa1-42f9-a649-7bc688a0c628">


## Software Quality Assurance (SQA) requirements

### Test plan

<!-- TODO: The following Test Plan sections contain a project-specific description of testing for this project.
- Testing Approach: A general overview of the plan for testing the entire system is given here. Included are how each major group of software features will be tested, major testing activities, techniques, and testing tools to be used.
- Tests to be Performed: This describe a detailed explanation of the tests that have been developed for the system, including links to each of the tests and to the test results.
-->

Testing Approach and Tests to be Performed: 
- The testing techniques are used to ensure that the web Application works as expected and does not have any major issues. These tests focus on the backend, frontend, integration, and deployment:

**1. Unit Testing (Backend):**
- Purpose: unit testing is used to validate that the individual units or modules of code such as the API endpoints are performing as expected in isolation from the rest of the code.
- Example: each RESTful API method is tested for user management (ex: account creation and account deletion)
- Tools: Pytest for testing the FlaskAPI endpoints 

**2. Functional Testing (Backend):**
Purpose: the functional tests are used to ensure that the entire process works end-to-end in the backend. 
Example: testing account creation by inputting user data and ensuring that the data is being stored in the database. 
Tools: Postman for testing the API endpoints.

**3. Integration Testing (Frontend and Backend):**
- Purpose: integration testing is used to ensure that the integration between the front end (Vue.js) and the back end (Flask API) works correctly. 
- Example: testing user interactions with the front end and ensuring that the data transfers to the backend with no issues and that the responses are displayed correctly to the user. 
- This was tested by:
   1. Trying the different user actions such as creating an account, editing account details, and deleting an account through the frontend UI.
   2. Monitoring API requests: When the front end makes a request, we used Postman and browser developer tools to monitor the API calls sent to the Flask backend.
   3. Validating the backend response: after the Flask API processed the request, we ensured that the responses (success, error messages) were correctly handled and displayed by the front end.

**4. Deployment testing (development environment):**
- Purpose: deployment testing is used to ensure that the application can be successfully deployed to an environment without problems or errors. 
- Each of the separate sections, the frontend, backend, and infrastructure were deployed and tested by correcting errors until deployment became smooth and successful. 
- Tools: GitHub Actions for automating deployments and ensuring the application is deployed successfully to the development environment when a commit is made or manually triggering it.

**5. User Acceptance Testing (UAT):**
- Purpose: The UAT is used to simulate real-world deployment to production scenarios so that we can validate that the system meets the business requirements, receive feedback from stakeholders, and add another layer of reassurance that no problems will be faced when trying to deploy to production. 
- Each of the separate sections, the frontend, backend, and infrastructure were deployed to the UAT environment and tested by correcting errors until deployment became smooth and successful. 
- Tools: GitHub Actions: To automate the deployment of the frontend and backend to the UAT environment when a pull request is made or by manually triggering the deployment. 

**Links to each of the tests and Results:**
- Unit Testing: https://github.com/AlexaKhreiche/ie-bank-be-2024/blob/main/tests/unit/test_model.py 
- Functional Testing: https://github.com/AlexaKhreiche/ie-bank-be-2024/blob/main/tests/functional/test_routes.py 
- Deployment Testing:
   - Infrastructure: https://github.com/AlexaKhreiche/ie-bank-infra-2024/actions
   - Backend: https://github.com/AlexaKhreiche/ie-bank-be-2024/actions 
   - Frontend: https://github.com/AlexaKhreiche/ie-bank-fe-2024/actions 
- UAT Environment:  
- Backend:  https://akhreiche-be-uat.azurewebsites.net/ 
- Frontend: http://akhreiche-fe-uat.azurewebsites.net/

Results of Unit and Functional Testing: 
<img width="458" alt="Screenshot 2024-10-14 at 17 42 48" src="https://github.com/user-attachments/assets/e042f217-59b0-4e47-afa7-3b2880a5adfc">

