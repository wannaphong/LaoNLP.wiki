# Transliterate

LaoNLP support
* `lao2thai_script` : Lao to Thai script
* `thai2lao_script` : Thai to Lao script

Thank you data source from https://github.com/google/language-resources/blob/master/lo/lo_th_phonemes.txt

**example**
```python
from laonlp.transliterate import *
print(lao2thai_script("ແມວ")) # แมว
print(thai2lao_script("แมว")) # ແມວ
```