### Invoices object ###
The invoice seems to have some small inconsistencies within Bunni.
Therefore I will list all possible parameters. but depending on which API call you are using requirements may vary.

Parameters 
+ id: str
+ invoice_date: str
+ external_id: str (only used in create-or-update)
+ is_finalized: bool  (only used in invoices/list)
+ due_period_days: int (only used in invoices/list)
+ pdf_url: str (only used in invoices/list)
+ invoice_number: str
+ tax_mode: str
+ design: [InvoiceDesign](https://github.com/sme4gle/pyBunniApi/wiki/InvoiceDesigns)
+ contact: [Contact](https://github.com/sme4gle/pyBunniApi/wiki/Contacts)
+ rows: list[[Row](https://github.com/sme4gle/pyBunniApi/wiki/Rows)]

A fully initialized instance of a Invoice would look something like this:
```python
from pyBunniApi import Contact, InvoiceDesign, Row

Invoice(
    id="in_123456",
    external_id="123456",
    tax_mode="incl" # Can be either "incl" or "excl",
    design=InvoiceDesign(...),
    contact=Contact(...),
    invoice_date="2024-02-22",
    invoice_number="1234",
    rows: [
        Row(...),
        Row(...),
    ]
)
```

***

### Bunni API functions ###
#### invoices/list ####

invoice list returns a list of all the invoices you have stored in Bunni.

```python
client.invoices.list()
```
Optionally you can set the `is_finalized` flag to either `True` or `False`.
Setting this flag to `False` will only return all quotations, while setting it to `False` will only return true invoices.
```python
client.invoices.list(is_finalized=True)
```

The response of this function will be a list of `Invoice`'s


#### invoices/create_or_update ####

This function will create a invoice within your Bunni Bookkeeping account.
The function itself will not return anything.

```python
client.invoices.create_or_update(Invoice)
```

#### invoices/create-pdf ####

This function will only create a PDF.
```python
client.invoices.create_pdf(Invoice)
```

The response of this function is a URL where you can download said PDF.