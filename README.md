# nlp-app-streamlit

A Streamlit practice app that puts several Hugging Face pipelines behind one interface:
question answering (`deepset/roberta-base-squad2`), sentiment analysis (`siebert/sentiment-roberta-large-english`),
summarization (`facebook/bart-large-cnn`), and spaCy NER / tokenization.

Built while following public Streamlit NLP tutorials; kept for reference.

```bash
pip install streamlit transformers spacy spacy-streamlit nltk st-annotated-text
python -m spacy download en_core_web_sm
streamlit run app.py
```
