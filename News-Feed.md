---

Get Crunchyroll news feed

---

### Parameters

**n** (`int`, optional) - Number of results to return. Default to 6

---

### Returns
`NewsFeed` - On success, `NewsFeed` object is returned

---

### Example

```python3
from crunchyroll_beta.sync import Crunchyroll

cr = Crunchyroll("email", "password", "it-IT")
cr.start()
last_100_news = cr.news_feed(n=100)

```