# Get started

First you need to import and initialize your EpiWrap "client" like that:

```python
from epiwrap import intra

# With autolog
client = intra.EpiWrap(autolog="autolog link here")

# With user token
client = intra.EpiWrap(token="you token here")
```

Now you can go to the next page ->