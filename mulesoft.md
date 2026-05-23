## What is MuleSoft?

MuleSoft is an Integration and API Management Platform used to connect multiple systems and applications together.

It helps systems exchange data easily and securely.

Examples:

* Salesforce ↔ Database
* Salesforce ↔ SAP
* Salesforce ↔ AWS
* Salesforce ↔ External APIs

MuleSoft is an Integration Platform and API Management Platform.

It helps organizations:

* Connect applications
* Exchange data
* Manage APIs
* Secure APIs
* Deploy integrations


## Connect Different Systems

Large enterprises like Levi’s have many systems:

* SAP ERP
* Salesforce CRM
* Warehouse systems
* E-commerce platforms
* POS (Point of Sale)
* Payment gateways
* Logistics systems
* Mobile apps

## Since You Are Java Developer

Java World | MuleSoft World
--         |    --
Eclipse | Anypoint Studio
Spring Boot | Mule Application
Maven | Maven
REST Controller | HTTP Listener
DTO Mapping | DataWeave


## What is API-Led Connectivity?

API-led Connectivity is an architectural approach introduced by MuleSoft.

It organizes APIs into structured layers:

     1. System APIs
     2. Process APIs
     3. Experience APIs

## System APIs

System APIs directly connect to backend systems.

Examples of backend systems:

* Salesforce
* SAP
* Oracle Database
* MySQL
* AWS
* External APIs
* Jira
* NetSuite

### Characteristics
* Access raw data
* Contain sensitive information
* Usually private
* Not exposed publicly

Example

If an API directly connects to Salesforce:

      Customer API → Salesforce
      Then it is called a System API

## Process APIs


Process APIs:

* Combine multiple System APIs
* Perform transformations
* Execute business logic
* Responsibilities
* Data aggregation
* Transformation
* Routing
* Filtering
* Orchestration

## Experience APIs

Book Flight API
     Customer → Book Flight API

Internally calls:

       Process Payment API
       Notification API
       Itinerary Status API

Provides:

    Flight status
    Notifications



Component | Purpose
--        |  --
Design Center | Design APIs
Anypoint Studio | Develop APIs
Code Builder | Browser-based development
Exchange | Store & publish APIs
Runtime Manager | Deploy APIs
API Manager | Manage APIs
Access Management | Security & permissions



<img width="900" height="500" alt="Screenshot 2026-05-23 at 10 32 46 AM" src="https://github.com/user-attachments/assets/1b4b1782-4a14-418e-8848-bbb362059cf7" />


<img width="900" height="344" alt="Screenshot 2026-05-23 at 12 27 29 PM" src="https://github.com/user-attachments/assets/173ce140-cc52-4d6d-b84c-21e80cf3f08e" />


# Design Center

<img width="1246" height="500" alt="Screenshot 2026-05-23 at 3 33 56 PM" src="https://github.com/user-attachments/assets/4865c6fc-b909-4af3-9581-2be253eb3457" />


        #%RAML 1.0
        title: bank-sys-api


        resourceTypes:
          healthcheck:
            get:
              description: Get <<resourcePathName | !uppercase >>

              responses:
                200:
                  body:
                    application/json:
                      example:
                        {
                          "time": "8:32am",
                          "health": "OK"
                        }

  

        /getAccountSummary:
          description: "get account deatils"
          get:
            queryParameters:
              accountNumber:
                type: number
            responses:
              200:
                body:
                  application/json:
                    example:
                      {
                        "BankAccountNumber": "12334",
                        "Name": "Amresh",
                        "country": "India"
                      }
        /createAccount:
          description: "it is for create account" 
          post:
            queryParameters:
              branchCode:
                type: number
            body:
              application/json:
                example:
                  {
                    "name": "Amresh",
                    "DOB" : "05/02/1987"
                  }
            responses:
                    201:
                            body:
                              application/json:
                                example:
                                  {
                                    "message" : "Account is create successfull"
                                  }

        /health:
          type:
            healthcheck

        /oneMoreHealth:
          type:
            healthcheck


## Design center with resourceTypes and traits

        #%RAML 1.0
        title: bank-system-api

         # defind resource so that we can resuase. It is used in resource level
        resourceTypes:
          healthcheck:
            get:
              description: Get <<resourcePathName | !uppercase >>
              responses:
                200:
                  body:
                    application/json:
                      example:
                        {
                          "time": "8:32am",
                          "health": "OK"
                        }

        /getAccountSummary:
          description: "get account deatils"
          get:
            queryParameters:
              accountNumber:
                type: number
            is:
                  - {typeOfVerification: {typeOfOtp : "mobileOtp"} }  
            responses:
              200:
                body:
                  application/json:
                    example:
                      {
                        "BankAccountNumber": "12334",
                        "Name": "Amresh",
                        "country": "India"
                      }
        /createAccount:
          description: "it is for create account" 
          post:
            queryParameters:
              branchCode:
                type: number
            is:
                  - {typeOfVerification: {typeOfOtp : "emailOtp"} }  
        
            body:
              application/json:
                example:
                  {
                    "name": "Amresh",
                    "DOB" : "05/02/1987"
                  }
            responses:
                    201:
                            body:
                              application/json:
                                example:
                                  {
                                    "message" : "Account is create successfull"
                                  }

        /health:
          type:
            healthcheck

        /oneMoreHealth:
          type:
            healthcheck

        # defind traits which is used in method level for common use like opt is use in some api
        # then we will use
        traits:
          typeOfVerification:
            queryParameters:
              usernmae: string
              password: string
              <<typeOfOtp>> : string
    

    

    
      
                             

      

      

    

    
      
                             

      

      

