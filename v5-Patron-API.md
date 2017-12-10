# The Patron API (v5)

Assuming you have `sierraAPI` defined, these functions are available at `sierraAPI.patrons`. For example: `sierraAPI.patrons.getPatrons`.

Consult the Sierra API interactive documentation for the details of each operation.
The [[API design]] documents how you map the interactive documentation parameters to ECMAScript function parameters.
You can also look at the v5/patrons.js file in sierra-api-as-promised.

## Operations

Method | Path                                       | Description                                          | Function (\*1)
-------|--------------                              |------------------------                              |----------
GET    | /v5/patrons/                               | Get a list of patrons                                | getPatrons
POST   | /v5/patrons/                               | Create a patron record                               |
GET    | /v5/patrons/checkouts/{checkoutId}         | Get a checkout by checkout ID                        | getCheckout
POST   | /v5/patrons/checkouts/{checkoutId}/renewal | Request to renew a checkout                          | renewCheckout
GET    | /v5/patrons/find                           | Get a patron by barcode                              | find, findByBarcode (\*2)
GET    | /v5/patrons/fines/{fineId}                 | Get a fine record by fine ID                         |
GET    | /v5/patrons/holds/{holdId}                 | Get a hold record by hold ID                         |
PUT    | /v5/patrons/holds/{holdId}                 | Modify a hold                                        |
DELETE | /v5/patrons/holds/{holdId}                 | Delete a hold by hold ID                             |
GET    | /v5/patrons/metadata                       | Get metadata list                                    | getMetadata
POST   | /v5/patrons/query                          | Filter the records by a query in JSON format         | query
POST   | /v5/patrons/validate                       | Validate patron by barcode and PIN                   |
GET    | /v5/patrons/{id}                           | Get a patron by record ID                            | getPatronByRecordId
PUT    | /v5/patrons/{id}                           | Update the Patron record                             |
DELETE | /v5/patrons/{id}                           | Delete a patron record                               |
GET    | /v5/patrons/{id}/checkouts                 | Get checkout data for a single patron record         | getPatronCheckouts
GET    | /v5/patrons/{id}/checkouts/history         | Get checkout/read history for a single patron record |
GET    | /v5/patrons/{id}/fines                     | Get the fines data for a single patron record        | getPatronFines
GET    | /v5/patrons/{id}/holds                     | Get the holds data for a single patron record        | getPatronHolds
DELETE | /v5/patrons/{id}/holds                     | Cancel all holds for the specified patron            |
POST   | /v5/patrons/{id}/holds/requests            | Place a new hold request                             |

(\*1) If there is no function listed for an operation, a function hasn't been created in sierra-api-as-promised for it yet. (Or it has and this page is out of date.)

(\*2) ```findByBarcode``` is maintained for backwards-compatibility with v4. 


## Changes from The Patron API (v4)

* Added the new field ```returnDate``` to ```/v5/patrons/<id>/fines``` and ```/v5/patrons/fines/{id}```.

* With ```/v5/patrons/{id}/checkouts```, the ```dueDate``` field becomes a date/time. In v4 it was just a date, even for hourly loans.

* (Undocumented) ```/v5/patrons/find``` takes varFieldTag and varFieldContent parameters, instead of barcode parameter.