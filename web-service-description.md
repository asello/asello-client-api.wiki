# asello client api web service description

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

## invoice object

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
        "salution": "Mister",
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
    "discount": 20.0
}
```

VAT Codes:
* A: 20%
* B: 13%
* C: 12%
* D: 10%
* E: 0%
* F: 19%
* G: 7%