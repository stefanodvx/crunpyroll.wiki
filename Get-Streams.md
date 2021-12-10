---

Get streams of an episode

---

### Parameters

**episode** (`Episode`) - One of the item from `get_episodes()`

---

### Returns
`StreamsInfo` - On success, `StreamsInfo` object is returned

---

### Example

```python3
from crunchyroll_beta import Crunchyroll

cr = Crunchyroll("email", "password", "it-IT")
series_id = cr.search("Attack on Titan")[0].items[0].id
first_season_id = cr.get_seasons(series_id)[0].id
last_episode = cr.get_episodes(first_season_id)[-1]
streams = cr.get_streams(last_episode)

```