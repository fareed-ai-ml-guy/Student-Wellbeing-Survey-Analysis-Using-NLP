# Student Wellbeing Survey Analysis Using NLP

An applied Natural Language Processing (NLP) project exploring mental-health-related text through topic modelling, sentiment analysis, and statistical analysis, with attention to English and Nigerian Pidgin language patterns.

## Project Overview

This project develops an integrated NLP pipeline to examine themes, sentiment patterns, and potential distress signals in mental-health-related textual data.

It combines traditional NLP methods with transformer-based models to compare different approaches to topic discovery and sentiment classification. It also incorporates Nigerian Pidgin normalisation and privacy-conscious text preprocessing.

**Project status:** Completed  
**Category:** Applied AI / Machine Learning  
**Domain:** Natural Language Processing · Text Analytics · Mental Health Research

## Key Objectives

- Explore recurring themes in mental-health-related textual discussions.
- Compare traditional and embedding-based topic modelling approaches.
- Analyse sentiment using lexicon-based and transformer-based methods.
- Examine sentiment patterns across discovered topics.
- Explore potential distress-related signals using text-derived indicators.
- Incorporate preprocessing considerations for English and Nigerian Pidgin.

## Technical Approach

### 1. Data Cleaning and Privacy-Conscious Preprocessing

The pipeline includes:

- Removal of duplicate and spam-like entries.
- Filtering of very short or unsuitable text.
- Anonymisation of URLs, email addresses, phone numbers, and usernames.
- Text normalisation and preprocessing.
- Nigerian Pidgin normalisation and contraction handling.
- Stopword removal while preserving negation terms.
- Word lemmatisation.

### 2. Topic Modelling

Two approaches were explored:

**Latent Dirichlet Allocation (LDA)**
- Traditional probabilistic topic modelling.
- Coherence-based topic selection.
- Topic interpretation and comparison.

**BERTopic**
- Sentence Transformer-based text representations.
- UMAP dimensionality reduction.
- HDBSCAN clustering, with a KMeans fallback.
- Topic discovery and interpretation.

The approaches were examined comparatively to understand their different strengths in identifying themes.

### 3. Sentiment Analysis

Two sentiment-analysis approaches were incorporated:

- **VADER:** Lexicon-based sentiment analysis.
- **Twitter-RoBERTa:** Transformer-based sentiment analysis using a CardiffNLP model.

The analysis includes sentiment distributions, score comparisons, and agreement examination between the approaches.

### 4. Integrated Analysis

The project also explores:

- Sentiment distributions across discovered topics.
- Potential distress-related patterns using predefined sentiment thresholds.
- Topic diversity and coherence comparisons.
- Bootstrap-based 95% confidence intervals for estimated distress proportions.
- Anonymised representative text for qualitative interpretation.

## Technology Stack

- Python
- Pandas and NumPy
- NLTK
- Gensim
- BERTopic
- Sentence Transformers
- Hugging Face Transformers
- VADER
- UMAP
- HDBSCAN
- Scikit-learn
- Matplotlib and Seaborn

## Repository Structure

```text
Student-Wellbeing-Survey-Analysis-Using-NLP/
│
├── nlp-swb.ipynb
└── README.md
```

## Notebook

The complete implementation, preprocessing workflow, modelling experiments, comparisons, and analysis are available in the notebook:

[Open the project notebook](./nlp-swb.ipynb)

## Important Dataset and Research Limitations

Although this project is framed around student wellbeing, the notebook uses the publicly available **Sentiment Analysis for Mental Health** dataset, containing Reddit/Twitter-style text, as a proxy dataset.

It is not a dataset collected from a consented Nigerian student survey. Consequently:

- Findings should be interpreted as patterns within the analysed dataset, not as evidence about the Nigerian student population.
- Nigerian Pidgin preprocessing does not establish that the dataset represents Nigerian Pidgin speakers.
- Sentiment scores and distress flags are exploratory text-derived indicators, not clinical assessments.
- The models are not validated diagnostic or mental-health screening systems.

These limitations are important when interpreting the results and considering future research.

## Key Learning Outcomes

- Building an end-to-end NLP workflow.
- Comparing traditional and transformer-based NLP techniques.
- Applying topic modelling to unstructured text.
- Examining sentiment-model agreement.
- Handling language variation and text normalisation.
- Incorporating privacy-conscious preprocessing.
- Interpreting uncertainty and limitations in text-based analysis.

## Future Improvements

Potential extensions include:

- Collecting an ethically approved, consented student wellbeing dataset.
- Evaluating performance on a representative Nigerian English and Pidgin corpus.
- Improving language-specific preprocessing.
- Conducting more extensive model validation.
- Exploring multilingual and culturally aware NLP approaches.

## Author

**Hassan Farid**  
Data Science | Machine Learning | Artificial Intelligence

- GitHub: [@farid-ai-ml-guy](https://github.com/fareed-ai-ml-guy)
- Kaggle: [fareedhassan](https://www.kaggle.com/fareedhassan)
- Portfolio: [View Portfolio](https://v0-farid-portfolio-updated.vercel.app/)

---

*This project is an educational and exploratory NLP study. Its outputs should not be used for clinical diagnosis or individual mental-health decisions.*
