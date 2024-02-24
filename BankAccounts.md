### BankAccount object ###
Bunni's BankAccount has 4 properties.
Those 4 variables are:
+ id, a id look's like `ba_XXXX`. Usually this ID is set by Bunni.
+ name, a name for the bank account. 
+ account_number, This can be either a IBAN number, or null depending on the account type.
+ type, this is a dict with one property called name.

A fully initialized instance of a BankAccount would look something like this:
```python
BankAccount(
    id="ba_1234",
    name="Knab",
    account_number="NL56KNAB01234567890",
    type={
        name="Knab",
    }
)
```

***

### Bunni API functions ###
- bank-accounts/list

Right now Bunni has one function for Bank Accounts, which is receiving a list of all available bank accounts.
We can use that API function with the following call.

```python
client.bank_accounts.list()
```
This call will return a list of all available `BankAccount` objects.