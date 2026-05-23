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