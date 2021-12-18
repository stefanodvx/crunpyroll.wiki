---

Get episodes of a series (from season)

---

### Parameters

**season_id** (`str`) - ID of the season

---

### Returns
`List` - On success, list of `Episode` is returned

---

### Example

```python3
from crunchyroll_beta.sync import Crunchyroll

cr = Crunchyroll("email", "password", "it-IT")
cr.start()
series_id = cr.search("Attack on Titan")[0].items[0].id
first_season_id = cr.get_seasons(series_id)[0].id
episodes = cr.get_episodes(first_season_id)

```