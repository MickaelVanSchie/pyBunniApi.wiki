### Getting started with pyBunniApi ###
The first thing we need to do is import the client class. We can do that with the follwoing code:
```python
from pyBunniApi.client import Client
```

Once this is done we have to initialize an instance of this class.
```python
client = Client()
client.set_api_key("YOUR API KEY HERE")
client.set_business_id("YOUR BUSINESS ID HERE")
```
Both these property are required. The cannot communicate with Bunni if any of those properties aren't set.
Optionally, we can choose wether we want to use typing with all API responses from Bunni.
Typing is enabled by default. If you want to disable typing and just receive dicts instead change the parameter for this option with the following code:
```python
client.use_typing(False)
```

In this documentation I'm mainly focussing on the typed variant. If you choose the untyped variant, variable names won't change. In that manner most of the documentation will be valid for both typed and untyped. But in order to use the entire client untyped you might need to create some custom code in order to read out various dict or JSON fields properly.