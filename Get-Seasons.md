---

Get seasons of a series

---

### Parameters

**series_id** (`str`) - ID of the series

---

### Returns
`List` - On success, list of `Season` is returned

---

### Example

```python3
from crunchyroll_beta import Crunchyroll

cr = Crunchyroll("email", "password", "it-IT")
series_id = cr.search("Attack on Titan")[0].items[0].id
seasons = cr.get_seasons(series_id)

```