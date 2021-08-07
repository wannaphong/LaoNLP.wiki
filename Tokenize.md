LaoNLP support
- Word segment
- sentence tokenize

## Word segment

`word_tokenize(text)`

**Example**
```python
from laonlp.tokenize import word_tokenize
txt= "ພາສາລາວໃນປັດຈຸບັນ."
print(word_tokenize(txt)) # ['ພາສາລາວ', 'ໃນ', 'ປັດຈຸບັນ', '.']
```

## sentence tokenize

`sent_tokenize(text)`