# NewsBot Intelligence System

**Course:** ITAI 2373 - Natural Language Processing  
**Name:** Nigel Bontiff  
**Project:** Midterm - NewsBot Intelligence System

## Project overview

NewsBot is a Jupyter notebook that uses natural language processing to help organize and analyze news articles. I used the BBC News Classification dataset to examine how different NLP techniques can identify topics, compare article writing styles, estimate sentiment, and find important names and organizations.

The intended users are news editors and researchers. NewsBot could help them sort articles and find stories worth reviewing, but it does not verify facts or replace human judgment.

## Dataset

- **Source:** [BBC News Classification, Kaggle](https://www.kaggle.com/competitions/learn-ai-bbc/data)
- **File used:** `BBC News Train.csv`, renamed `train.csv` for Colab
- **Starting rows:** 1,490 labeled articles
- **After cleaning and duplicate removal:** 1,440 articles
- **Categories:** Business (335), Entertainment (263), Politics (266), Sports (342), Technology (234)
- **Train/test split:** 1,152 training articles / 288 held-out test articles
- **Average original article length:** 385.2 words

The actual dataset is not included in this GitHub folder. Download it from Kaggle under its applicable terms and upload the labeled training CSV to Colab before running the notebook. **Instructor approval of the dataset and permission for individual work still need to be confirmed.**

## NLP components

The project covers the eight parts requested in the midterm:

1. News-monitoring use case and dataset organization
2. Text cleaning, stop-word filtering, and lemmatization
3. TF-IDF feature extraction and category term comparisons
4. Part-of-speech tagging
5. Dependency parsing and basic subject-action-object patterns
6. VADER sentiment analysis and simple emotion-word indicators
7. News category classification using three machine learning models
8. Named entity recognition and co-mention analysis

The final section combines classification, sentiment, and entity extraction to analyze a new example article.

## Results from my Colab run

I compared Naive Bayes, Logistic Regression, and Random Forest. The model was selected using training-data cross-validation rather than the separate test set.

| Classifier | Training CV macro F1 | Test macro F1 | Test accuracy |
|---|---:|---:|---:|
| Logistic Regression | **0.969** | **0.954** | **95.5%** |
| Naive Bayes | 0.965 | 0.949 | 95.1% |
| Random Forest | 0.935 | 0.949 | 95.1% |

**Logistic Regression was selected.** Its TF-IDF settings were 1–2 word n-grams, 3,000 maximum features, and `min_df=2`.

The sentiment scores were highest on average for Entertainment (**0.590**) and lowest for Politics (**0.054**). A 200-article sample produced **2,817 named-entity mentions**, with **London mentioned 44 times**.

These scores describe this dataset and evaluation procedure, not guaranteed performance on new news sources. The named-entity and grammatical analyses used a balanced sample rather than every article. The final new-article predictions were not visible in the PDF record of the Colab run, so they should be checked in the downloaded `.ipynb` before final submission.

Additional tables are in [`results/`](results/). The executed Colab notebook contains the graphs when downloaded with saved outputs.

## Google Colab

1. Download this repository's `.ipynb` file and open it in [Google Colab](https://colab.research.google.com/).
2. Download the BBC News training data from Kaggle. Use the labeled training file, not the unlabeled testing file.
3. In Colab, open the **Files** sidebar and upload `train.csv` (or a compatible labeled CSV) to session storage.
4. Select **Runtime > Run all** and allow the notebook to install its Python and language-model dependencies.
5. Review the output tables, visualizations, confusion matrix, and final example-article predictions.
6. Download the executed notebook with **File > Download > Download .ipynb**.

The original notebook is built for Google Colab and uses the spaCy English model, NLTK, pandas, scikit-learn, matplotlib, and seaborn. The notebook's first section installs or downloads necessary packages and linguistic resources.


## My work and what I learned

I uploaded and checked the labeled dataset in Colab, ran the analysis, and reviewed the model scores and visualizations. A useful lesson was to keep the held-out test set separate from the model-selection process. I also learned that a good category classifier does not automatically make sentiment scores or extracted entity relationships reliable facts.

## Limitations and improvements

The articles are from an older BBC news collection, so I would test NewsBot on newer sources in the future. I would also examine its incorrect classifications, evaluate entity extraction with labeled examples, and add a simple interface that lets someone review uncertain predictions. Sentiment describes word choice, not what the public believes or how a person feels.

## References

- ITAI 2373, *Mid-Term Group Project: NewsBot Intelligence System* and instructor starter notebook
- [BBC News Classification dataset on Kaggle](https://www.kaggle.com/competitions/learn-ai-bbc/data)
- [scikit-learn documentation](https://scikit-learn.org/stable/)
- [spaCy documentation](https://spacy.io/)
- [NLTK documentation](https://www.nltk.org/)
