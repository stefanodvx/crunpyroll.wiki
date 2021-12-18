---

Browse Crunchyroll catalog

---

### Parameters

**sort_by** (`str`, optional) - Sort by `newly_added` or `popularity`. Default to `newly_added`

**n** (`int`, optional) - Number of results to return. Default to 6

---

### Returns
`List` - On success, list of `Panel` is returned

---

### Example

```python3
from crunchyroll_beta.sync import Crunchyroll

cr = Crunchyroll("email", "password", "it-IT")
cr.start()
most_famous_series = cr.browse(sort_by="popularity")[0]

```