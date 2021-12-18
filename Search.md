---

Search series

---

### Parameters

**query** (`str`) - Query to search

**n** (`int`, optional) - Number of results to return. Default to 6

---

### Returns
`List` - On success, list of [`Collection`](https://github.com/stefanodvx/crunchyroll/wiki/Collection) is returned

---

### Example

```python3
---

Initialize Crunchyroll Client and login

---

### Parameters

**email** (`str`) - Email or username of the account.

**password** (`str`) - Password of the account.

**locale** (`str`, optional) - Language of Crunchyroll, for  
example: `en-US`, `de-DE`, `fr-FR`... Default to `en-US`

---

### Example

```python3
from crunchyroll_beta.sync import Crunchyroll

cr = Crunchyroll("email", "password", "it-IT")
cr.start()
results = cr.search("Attack on Titan")[0].items[0].title
```