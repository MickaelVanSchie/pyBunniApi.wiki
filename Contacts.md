### Contact object ###
The Contact exists ouf of the following properties:

Parameters 
+ id: str
+ company_name: str | None
+ to_the_attention_of: str | None
+ street: str
+ street_number: str
+ postal_code: str
+ city: str
+ vat_identification_number: str | None
+ chamber_of_commerce_number: str | None
+ color: str | None
+ fields: list[dict[str,str]]
+ email_addresses: list[str]

A fully initialized instance of a Contact would look something like this:
```python
Contact(
    id: "co_12345",
    company_name="Some Company",
    to_the_attention_of="Some Person",
    street="StreetName",
    street_number="12B",
    postal_code="1234AB",
    city="Utrecht",
    phone_number="XXXXXXXXXX",
    vat_identification_number=None,
    chamber_of_commerce_number=None,
    fields={
        "label": "Some label",
        "value": "Some value",
    },
    email_addresses=[
        "some_email@address.com",
    ],
)
```

***

### Bunni API functions ###
- contacts/list

Right now Bunni has one function for Contacts, which is receiving a list of all available bank accounts.
We can use that API function with the following call.

```python
client.contacts.list()
```
This call will return a list of all available `Contact` objects.