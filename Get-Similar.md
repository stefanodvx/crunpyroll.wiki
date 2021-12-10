---

Get similar series

---

### Parameters

**series_id** (`str`) - ID of the series

**n** (`int`, optional) - Number of results to return. Default to 6

---

### Returns
`List` - On success, list of `Panel` is returned

---

### Example

```python3
from crunchyroll_beta import Crunchyroll

cr = Crunchyroll("email", "password", "it-IT")
series_id = cr.search("Attack on Titan")[0].items[0].id
first_similar = cr.get_similar(series_id)[0]

```