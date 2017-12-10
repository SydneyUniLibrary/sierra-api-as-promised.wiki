# The Patron API (v4)

Assuming you have `sierraAPI` defined, these functions are available at `sierraAPI.patrons`. For example: `sierraAPI.patrons.getPatrons`.

Consult the Sierra API interactive documentation for the details of each operation.
The [[API design]] documents how you map the interactive documentation parameters to ECMAScript function parameters.
You can also look at the v4/patrons.js file in sierra-api-as-promised..

## Operations

Method | Path                                       | Description                                          | Function
-------|--------------------------------------------|------------------------------------------------------|----------------------------
GET    | /v4/patrons/                               | Get a list of patrons                                | listPatrons
POST   | /v4/patrons/                               | Create a patron record                               | createPatron
GET    | /v4/patrons/checkouts/{checkoutId}         | Get a checkout by checkout ID                        | getCheckout
POST   | /v4/patrons/checkouts/{checkoutId}/renewal | Request to renew a checkout                          | renewCheckout
GET    | /v4/patrons/find                           | Get a patron by barcode                              | findPatronWithBarcode
GET    | /v4/patrons/fines/{fineId}                 | Get a fine record by fine ID                         | getFine
GET    | /v4/patrons/holds/{holdId}                 | Get a hold record by hold ID                         | getHold
PUT    | /v4/patrons/holds/{holdId}                 | Modify a hold                                        | updateHold
DELETE | /v4/patrons/holds/{holdId}                 | Delete a hold by hold ID                             | deleteHold
GET    | /v4/patrons/metadata                       | Get metadata list                                    | getMetadata
POST   | /v4/patrons/query                          | Filter the records by a query in JSON format         | query
POST   | /v4/patrons/validate                       | Validate patron by barcode and PIN                   | validatePIN
GET    | /v4/patrons/{id}                           | Get a patron by record ID                            | getPatron
PUT    | /v4/patrons/{id}                           | Update the Patron record                             | updatePatron
DELETE | /v4/patrons/{id}                           | Delete a patron record                               | deletePatron
GET    | /v4/patrons/{id}/checkouts                 | Get checkout data for a single patron record         | listCheckoutsForPatron
GET    | /v4/patrons/{id}/checkouts/history         | Get checkout/read history for a single patron record | listCheckoutHistroyForPatron
GET    | /v4/patrons/{id}/fines                     | Get the fines data for a single patron record        | listFinesForPatron
GET    | /v4/patrons/{id}/holds                     | Get the holds data for a single patron record        | listHoldsForPatron
DELETE | /v4/patrons/{id}/holds                     | Cancel all holds for the specified patron            | deleteAllHoldsForPatron
POST   | /v4/patrons/{id}/holds/requests            | Place a new hold request                             | createHold
