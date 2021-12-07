### Parameters
```
query (str)
  Query to search
n (int, optional)
  Number of results to return
  Default to 6
```
### Returns
On success, `list` is returned
### Example
```python3
from crunchyroll_beta import Crunchyroll

cr = Crunchyroll("it-IT")
results = cr.search("Attack on Titan", n=1)
print(results)
```