# asello client api service description

## url

Create a invoice (JSON) and call the url (HTTP-GET)

https://kassa.asello.at/#/create?data=[invoice_as_JSON_base64]&access_token=123&action=print&printer=download-pdf-a4

url parameter:
* data: invoice as JSON base64
* access_token: access token
* action
  * options: go to invoice options
  * preview: go to print preview
  * overview: go to overview
  * print: print invoice
* printer
  * download-pdf-a4: PDF A4 Rechnung
  * download-pdf-bon: PDF 80mm BON Rechnung
* autologoff: log off after invoice creation

## object definition

Example:
```json
{
    "items": [{
        "name": "Produkt 1",
        "description": "Meine Beschreibung",
        "netprice": 20,
        "vatcode": "A",
        "quantity": 2,
        "articlenumber": "ART00001"
    }],
    "customer": {
        "salutation": "Mister",
        "name": "Müller",
        "firstname": "Max",
        "street": "Straße 12",
        "zip": "8150",
        "email": "max.mustermann@example.com",
        "phone": "01234 / 567890",
        "country": "Österreich",
        "city": "Graz",
        "customerid": "KN000001"
    },
    "annotation": "Meine Anmerkung auf dieser Rechnung",
    "internal_note": "Meine interne Notiz zu dieser Rechnung",
    "discount": 20.0,
    "type": "Invoice",
    "payment_type": "Cash",
    "reference": "REFERENZ000001"
}
```

### Invoice

property | type | example
--- | --- | ---
items | Array<InvoiceItem> | 
customer | Customer (optional) | 
annotation | string (optional) | "Meine Anmerkung zu dieser Rechnung"
internal_note | string (optional) | "Interne Notiz zu dieser Rechnung"
discount | number (0..100) (optional) | 20
type| string["Invoice", "OnAccount", "Offer", "DeliveryNote"] (optional) | "Invoice"
payment_type| string["Cash", "CreditCard", "CashCard"] (optional) | "Cash"
reference | string (optional) | "REFERENZ000001"

### InvoiceItem

property | type | example
--- | --- | ---
name | string | Position 1
description | string | Beschreibung
netprice | string | 20.0
vatcode | string('A', 'B', 'C', 'D', 'E') | A
quantity | number | 2
articlenumber | string | A001

Note: If an articlennumber is specified, the name and description are appended to the existing name and description of the product.

### VAT Codes

code | rate 
--- | ---
A | 20%
B | 13%
C | 12%
D | 10%
E | 0%
F | 19%
G | 7%

### Customer

property | type | example
--- | --- | ---
salutation | string('Mister', 'Miss', 'Company') | Mister
name | string | Mustermann
firstname | string | Max
attention | string | z.H. Frau Müller
uid | string | ATU1234567
street | string | Straße 12
zip | string | 1234
city | string | Musterstadt
customerid | string | K001
phone | string | 012345566
email | string | max@example.com

Note: If an customerid is specified, the other properties will be ignored.
Note: attention and uid are only available if salutation = 'Comany'