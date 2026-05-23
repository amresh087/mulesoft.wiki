## Correct RAML DataType


         #%RAML 1.0 DataType
         type: object

         properties:
           accountNumber:
             type: number

           address:
             type: array
             items:
               type: object
               properties:
                 type:
                   type: string

                 city?:
                   type: string

                 country:
                   type: string



### Example Valid JSON Payload

         {
           "accountNumber": 12345,
           "address": [
             {
               "type": "Home",
               "city": "Kanpur",
               "country": "India"
             },
             {
               "type": "Office",
               "country": "USA"
             }
           ]
         }

### Example Invalid Payload

         {
           "accountNumber": "ABC",
           "address": [
             {
               "type": 123,
               "country": true
             }
           ]
         }

Reason:

* accountNumber must be number
* type must be string
* country must be string

### Optional Field

    city?:

? means:

* Optional field
* Not mandatory

## Better Version With Validation Rules

         #%RAML 1.0 DataType
         type: object

         properties:
           accountNumber:
             type: number
             required: true
             minimum: 1

           address:
             type: array
             required: true
             minItems: 1

             items:
               type: object

               properties:
                 type:
                   type: string
                   enum: [Home, Office]

                 city?:
                   type: string
                   minLength: 2

                 country:
                   type: string
                   minLength: 2

## Let us used in Design API section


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
              type: !include createAccountRequest.raml
              example: !include createRequestExample.raml
          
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
    

    

    
      
                             

      

      

