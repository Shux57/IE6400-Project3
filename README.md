# IE6400 - Project 3  
## Project Overview
This project explores relationships between keywords in scientific publications using network analysis. By examining the frequency with which keywords 
co-occur within the same document, the project identifies significant research themes and pairs of keywords with strong associations.  
The analysis was conducted using tools such as Python, Pandas, NLTK, NetworkX, and Matplotlib.  
## Dataset
The dataset contains 66 rows and 13 columns, including one article title column and 12 keyword columns.  
During pre-processing:  
- Missing and empty keyword values were removed
- Keywords were changed to lowercase
- Leading and trailing spaces were removed
- Duplicate keywords within the same article were removed
Keyword pairs were generated within each article, and repeated occurrences across different articles were counted.  
## Methodology
This project contains 7 tasks:  
**Data Import**: Load the CSV dataset using Pandas.  
**Co-occurrence Matrix**: Generate keyword pairs and calculate their frequencies to construct a symmetric weighted adjacency matrix.  
**Network Construction**: Convert the adjacency matrix into a weighted, undirected NetworkX graph.  
**Network Metrics**: Calculate node degree and node strength.  
**Keyword Ranking**: Identify the top 10 keywords based on node degree and node strength.  
**Keyword Pair Ranking**: Identify the top 10 keyword pairs based on edge weight.  
**Visualization**: Create a scatter plot comparing node degree and node strength.  
## Main Results
The resulting network contains:  
- 248 unique keyword nodes
- 2141 weighted edges
- 2439 total keyword-pair occurrences
The keyword *organizational* *behavior* has the highest degree (166) and strength (265).
## Repository Structure
```text
IE6400-Project3/
├── Project 3.ipynb
├── data/
│   └── keywords_data.csv
├── README.md
└── report.md
```
## Requirements
- Python 3
- Jupyter Notebook
- Pandas
- NetworkX
- Matplotlib
## How to Run
1. Clone or download this GitHub repository
2. Open the project folder in Jupyter Notebook
3. Open 'Project 3.ipynb'
4. Select "Kernel" -> "Restart & Run All"
5. Examine the generated adjacency matrix, network metrics, rankings, and scatter plots
The dataset is loaded via the relative path 'data/keywords_data.csv'. 
## Conclusion
This project demonstrates how keyword co-occurrence analysis can be used to identify core research themes in scientific publications 
and the relationships between them. Network degree, strength, and edge weight reflect the importance of keywords and the frequency of 
their associations from different perspectives.
