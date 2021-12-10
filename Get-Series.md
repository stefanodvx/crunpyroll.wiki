---

Get info about a series

---

### Parameters

**series_id** (`str`) - ID of the series

---

### Returns
`Series` - On success, [`Series`](https://github.com/stefanodvx/crunchyroll/wiki/Series) object is returned

---

### Example

```python3
from crunchyroll_beta import Crunchyroll

cr = Crunchyroll("email", "password", "it-IT")
series_id = cr.search("Attack on Titan")[0].items[0].id
info = cr.get_series(series_id)

```