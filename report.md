📝 Report on Findings: CORD-19 Metadata Exploration
1. Introduction

The COVID-19 pandemic has triggered an unprecedented surge in scientific research. The CORD-19 dataset provides metadata on scholarly papers related to COVID-19 and related coronaviruses. This project focuses on the metadata.csv file, which contains publication details such as titles, abstracts, journals, authors, and publication dates.

The goal of this project was to explore, clean, and analyze the dataset, generate key insights, and present findings through visualizations and a simple Streamlit application.

2. Data Loading and Exploration

The dataset was loaded into a pandas DataFrame. Initial inspection showed:

Dimensions:  1056660 rows  and 19 columns 
Key columns: title, abstract, journal, publish_time, authors, source_x.

Data quality issues: Many missing values, particularly in abstract and journal. Critical fields such as title and publish_time were sometimes missing.

3. Data Cleaning

The following steps were applied:

Dropped rows missing title or publish_time.

Converted publish_time into a proper datetime format.

Created a new column year to enable time-based analysis.

Added abstract_word_count to measure abstract lengths (using simple word counts).

After cleaning, the dataset size was reduced but more reliable for analysis.

4. Analysis and Findings
a) Publications by Year

Analysis showed that the majority of publications appeared in 2020, reflecting the global research response to the pandemic. Publication activity remained high in 2021 but slightly declined in later years.
- see bar graph on paper count against Number of publications per year.

b) Top Journals

A few journals were dominant publishers of COVID-19 research. The top 10 included journals such as BMJ, Nature, and Journal of Virology, each contributing hundreds of papers.
- see Bar graph on paper count against Top 10 journals publishing COVID-19 research.

c) Frequent Words in Titles

A simple word frequency analysis of titles showed that the most common terms were COVID, SARS-CoV-2, pandemic, health, and disease. This highlights the strong focus on pandemic response, virus characterization, and public health.
- Shown on the wordcloud.

d) Paper Sources

The dataset aggregated papers from multiple repositories. The largest contributors were PubMed Central and WHO, with others such as arXiv and bioRxiv also represented.
- As shown on the graph Paper count against Top sources of papers.

5. Streamlit Application

A simple Streamlit app was developed to allow interactive exploration of the dataset. Features included:

A slider to filter papers by publication year range.

Visualizations of publication trends and top journals.

A word cloud of paper titles.

A data preview table showing filtered results.

This made the analysis accessible in an interactive format without running Jupyter notebooks.

6. Challenges

Data size: The metadata file is large, making processing slower on limited hardware.

Missing values: Many fields were incomplete, requiring careful handling to avoid misleading results.

Text analysis: Title and abstract text fields are noisy and would benefit from more advanced NLP preprocessing.

7. Conclusion

The analysis revealed clear trends:

Research output spiked dramatically in 2020, during the height of the pandemic.

A small set of journals dominated COVID-19 research dissemination.

Titles emphasized COVID, pandemic, and SARS-CoV-2, reflecting urgent global health concerns.

The project provided valuable hands-on experience in data cleaning, exploration, visualization, and app development. 