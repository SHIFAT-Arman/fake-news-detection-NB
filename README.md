# Documentation

---
Make a copy and edit

File > Save a copy in drive

---

## Dataset

[fake-and-real-news-dataset](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset/data)

### Reference materials

- [fake news nirmal](https://www.kaggle.com/code/nirmalgaud/fake-news-nirmal)
- [EDA with snippet](https://neptune.ai/blog/exploratory-data-analysis-natural-language-processing-tools)
- [EDA medium](https://medium.com/@berthelinmargot/eda-and-data-preparation-for-nlp-project-a-hands-on-example-step-by-step-3b95a37318db)
- [Regex tester](https://regex101.com/)
- [Spacy GPU Enable](https://spacy.io/usage#gpu)
- [Emoji Unicode Table](https://www.vertex42.com/ExcelTips/unicode-symbols.html#emoticons)

#### Todos

- Tokenization
  - word tokenizer
  - subword tokekizer

- Normalization
  - case folding
  - synonym substitution
  - punctuation removal
- Stemming
- Lemmatization
- Import Stopwords from NLTK then merge to SpaCy

#### Observations

- Capital Words [added _LARGE_CAPS_]
- Short length text [added _IS_SHORT_]
- Digit [nothing added]
- Spelling Correction

```python
from textblob import TextBlob

text=" ceertainli I dont kniw what is wrrong herre"
textblb=TextBlob(text)
textblb.correct().string
```

- url regex not working for sometexthttps://sdasd.com
