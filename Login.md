### Parameters
```
username (str)
  Email or username of the account
password (str)
  Password of the account
```
### Returns
On success, `True` is returned
### Example
```python3
from crunchyroll_beta import Crunchyroll

cr = Crunchyroll("it-IT")
cr.login("peanutbutter@gmail.com", "oWo")
```