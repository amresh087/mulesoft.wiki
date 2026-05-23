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
