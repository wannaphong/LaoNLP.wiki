LaoNLP support
- Word segment
- sentence tokenize

## Word segment

`word_tokenize(text)`

**Example**
```python
from laonlp.tokenize import word_tokenize`
txt= ""
print(word_tokenize("ພາສາລາວໃນປັດຈຸບັນ.")) # ['ພາສາລາວ', 'ໃນ', 'ປັດຈຸບັນ', '.']
```

## sentence tokenize

`sent_tokenize(text)`