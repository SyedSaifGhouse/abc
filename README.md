# WEB DATA MINING LABORATORY

## EXPERIMENT INDEX

| EXP NO | EXPERIMENT NAME | GITHUB |
|:---:|---|:---:|
| 01 | [Creation of Employee, Weather Dataset in WEKA and Preprocessing](#ex1-creation-of-employee-weather-dataset-in-weka-data-mining-and-analysis-tool-and-perform-preprocessing) | [<img src="https://img.shields.io/badge/GitHub-EX1-black?logo=github" />](https://github.com/SyedSaifGhouse/WDM_EXP1) |
| 02 | [Generating Association Rules using Apriori Algorithm](#ex2-generating-association-rules-for-employee-dataset-using-apriori-algorithm) | [<img src="https://img.shields.io/badge/GitHub-EX2-black?logo=github" />](https://github.com/SyedSaifGhouse/WDM_EXP2) |
| 03 | [Implementation of GSP Algorithm in Python](#ex3-implementation-of-gsp-algorithm-in-python) | [<img src="https://img.shields.io/badge/GitHub-EX3-black?logo=github" />](https://github.com/SyedSaifGhouse/WDM_EXP3) |
| 04 | [Cluster and Visitor Segmentation](#ex4-implementation-of-cluster-and-visitor-segmentation-for-navigation-patterns) | [<img src="https://img.shields.io/badge/GitHub-EX4-black?logo=github" />](https://github.com/SyedSaifGhouse/WDM_EXP4) |
| 05 | [Information Retrieval Using Boolean Model](#ex5-information-retrieval-using-boolean-model-in-python) | [<img src="https://img.shields.io/badge/GitHub-EX5-black?logo=github" />](https://github.com/SyedSaifGhouse/WDM_EXP5) |
| 06 | [Information Retrieval Using Vector Space Model](#ex6-information-retrieval-using-vector-space-model-in-python) | [<img src="https://img.shields.io/badge/GitHub-EX6-black?logo=github" />](https://github.com/SyedSaifGhouse/WDM_EXP6) |
| 07 | [Link Analysis Using HITS Algorithm](#expno-7--ex7-implementation-of-link-analysis-using-hits-algorithm) | [<img src="https://img.shields.io/badge/GitHub-EX7-black?logo=github" />](https://github.com/SyedSaifGhouse/WDM_EXP7) |
| 08 | [Web Scraping on E-commerce Platform](#ex8-web-scraping-on-e-commerce-platform-using-beautifulsoup) | [<img src="https://img.shields.io/badge/GitHub-EX8-black?logo=github" />](https://github.com/SyedSaifGhouse/WDM_EXP8) |
| 09 | [Preprocessing Twitter Data Using RapidMiner](#ex9-preprocessing-on-twitter-data-using-rapidminer) | [<img src="https://img.shields.io/badge/GitHub-EX9-black?logo=github" />](https://github.com/SyedSaifGhouse/WDM_EXP9) |
| 10 | [Sentiment Analysis Using RapidMiner](#ex10-project-sentimental-analysis-on-any-dataset-using-rapidminer) | [<img src="https://img.shields.io/badge/GitHub-EX10-black?logo=github" />](https://github.com/SyedSaifGhouse/WDM_EXP10) |

---

# EX1 Creation of Employee, Weather dataset in WEKA Data Mining and Analysis Tool and perform Preprocessing
https://github.com/SyedSaifGhouse/WDM_EXP1
```
--------------
Employee Data
---------------
@relation employee
@attribute name {SYEDSAIF,y,z,a,b}
@attribute id numeric
@attribute salary {low,medium,high}
@attribute exp numeric
@attribute gender {male,female}
@attribute phone numeric
@data
SYEDSAIF,101,low,2,male,250311
y,102,high,3,female,251665
z,103,medium,1,male,240238
a,104,low,5,female,200200
b,105,high,2,male,240240

--------------
Weather Data
---------------
@relation weather
@attribute outlook {sunny,rainy,overcast}
@attribute temparature numeric
@attribute humidity numeric
@attribute windy {true,false}
@attribute play {yes,no}
@data
sunny,85.0,85.0,false,no
overcast,80.0,90.0,true,no
sunny,83.0,86.0,false,yes
rainy,70.0,86.0,false,yes
rainy,68.0,80.0,false,yes
rainy,65.0,70.0,true,no
overcast,64.0,65.0,false,yes
sunny,72.0,95.0,true,no
sunny,69.0,70.0,false,yes
rainy,75.0,80.0,false,yes
```


# EX2 Generating Association Rules for Employee dataset using Apriori Algorithm
https://github.com/SyedSaifGhouse/WDM_EXP2
```
@relation buying
@attribute age {L20,20-40,G40}
@attribute income {high,medium,low}
@attribute stud {yes,no}
@attribute creditrate {fair,excellent}
@attribute buyscomp {yes,no}
@data
L20,high,no,fair,yes
20-40,low,yes,fair,yes
G40,medium,yes,fair,yes
L20,low,no,fair,no
G40,high,no,excellent,yes
L20,low,yes,fair,yes
20-40,high,yes,excellent,no
G40,low,no,fair,yes
L20,high,yes,excellent,yes
G40,high,no,fair,yes
L20,low,yes,excellent,no
G40,high,yes,excellent,no
20-40,medium,yes,excellent,yes
L20,medium,yes,fair,yes
G40,high,yes,excellent,yes
```

# EX3 Implementation of GSP Algorithm In Python
https://github.com/SyedSaifGhouse/WDM_EXP3
```
from collections import defaultdict
from itertools import combinations

# Function to generate candidate k-item sequences
def generate_candidates(dataset, k):
    candidates = defaultdict(int)

    for sequence in dataset:
        # Generate all combinations of length k from the sequence
        for candidate in combinations(sequence, k):
            candidates[candidate] += 1

    return candidates


# Function to perform GSP algorithm
def gsp(dataset, min_support):
    frequent_patterns = {}
    k = 1

    while True:
        candidates = generate_candidates(dataset, k)

        # Keep only candidates satisfying minimum support
        frequent = {}
        for pattern, support in candidates.items():
            if support >= min_support:
                frequent[pattern] = support

        if not frequent:
            break

        frequent_patterns.update(frequent)
        k += 1

    return frequent_patterns
```


# EX4 Implementation of Cluster and Visitor Segmentation for Navigation patterns
https://github.com/SyedSaifGhouse/WDM_EXP4
```
### 1. Cluster
- Perform segmentation based on characteristics (e.g., age groups).
from sklearn.cluster import KMeans
kmeans=KMeans(n_clusters=3,random_state=42,n_init=10)
visitor_df['Cluster']=kmeans.fit_predict(visitor_df[['Age']])
print(visitor_df)


2. Visualization
- Create a list to store counts of visitors in each age group.
visitor_counts=[len(visitor_df[visitor_df['Cluster']==i]) for i in range(3)]

- Count visitors in each age group.
for i in range(3):
    print(f"Cluster {i}",visitor_df[visitor_df['Cluster']==i])


3. Scatter Plot Visualization

import matplotlib.pyplot as plt

for i in range(3):
    data=visitor_df[visitor_df['Cluster']==i]
    plt.scatter(data['Age'],data['Cluster'],label=f'Cluster {i}')

plt.scatter(kmeans.cluster_centers_[:,0],range(3),color='red',marker='X',s=200,label='Centroids')
plt.xlabel('Age')
plt.ylabel('Cluster')
plt.title('Visitor Segmentation using K-Means')
plt.legend()
plt.grid()
plt.show()
```
  
# EX5 Information Retrieval Using Boolean Model in Python
https://github.com/SyedSaifGhouse/WDM_EXP5
```
    def boolean_search(self, query):
        query = query.lower().split()
        result = set(self.documents.keys())

        i = 0
        while i < len(query):
            term = query[i]

            if term == "and":
                i += 1
                next_term = query[i]
                result = result.intersection(self.index.get(next_term, set()))

            elif term == "or":
                i += 1
                next_term = query[i]
                result = result.union(self.index.get(next_term, set()))
            elif term == "not":
                i += 1
                next_term = query[i]
                result = result.difference(self.index.get(next_term, set()))
            else:
                result = self.index.get(term, set())
            i += 1
        return result
```

# EX6 Information Retrieval Using Vector Space Model in Python
https://github.com/SyedSaifGhouse/WDM_EXP6
```
def search(query, tfidf_matrix, tfidf_vectorizer):
    preprocessed_query = preprocess_text(query)
    query_vector = tfidf_vectorizer.transform([preprocessed_query])

    # Calculate cosine similarity between query and documents
    similarity_scores = cosine_similarity(query_vector, tfidf_matrix)

    # Sort documents based on similarity scores
    sorted_indexes = similarity_scores.argsort()[0][::-1]

    # Return sorted documents along with their similarity scores
    doc_keys = list(documents.keys())
    results = [(doc_keys[i], similarity_scores[0, i]) for i in sorted_indexes]
    return results
```


# ExpNo 7 : EX7 Implementation of Link Analysis using HITS Algorithm
https://github.com/SyedSaifGhouse/WDM_EXP7
```
import numpy as np
import matplotlib.pyplot as plt


def hits_algorithm(adjacency_matrix, max_iterations=100, tol=1.0e-6):

    num_nodes = len(adjacency_matrix)

    # Initialize authority and hub scores
    authority_scores = np.ones(num_nodes)
    hub_scores = np.ones(num_nodes)

    for i in range(max_iterations):

        # Authority update
        new_authority_scores = np.dot(
            adjacency_matrix.T,
            hub_scores
        )

        # Normalize authority scores
        new_authority_scores = (
            new_authority_scores /
            np.linalg.norm(new_authority_scores)
        )

        # Hub update
        new_hub_scores = np.dot(
            adjacency_matrix,
            new_authority_scores
        )

        # Normalize hub scores
        new_hub_scores = (
            new_hub_scores /
            np.linalg.norm(new_hub_scores)
        )

        # Check convergence
        authority_diff = np.linalg.norm(
            new_authority_scores - authority_scores
        )

        hub_diff = np.linalg.norm(
            new_hub_scores - hub_scores
        )

        # Update scores
        authority_scores = new_authority_scores
        hub_scores = new_hub_scores

        if authority_diff < tol and hub_diff < tol:
            break

    return authority_scores, hub_scores
```
SHORTEN FUNCTION PART
```
def hits_algorithm(adjacency_matrix,max_iterations=100,tol=1.0e-6):
    n=len(adjacency_matrix)
    authority_scores=hub_scores=np.ones(n)

    for i in range(max_iterations):
        new_authority_scores=adjacency_matrix.T @ hub_scores
        new_authority_scores/=np.linalg.norm(new_authority_scores)

        new_hub_scores=adjacency_matrix @ new_authority_scores
        new_hub_scores/=np.linalg.norm(new_hub_scores)

        if (np.linalg.norm(new_authority_scores-authority_scores)<tol and
            np.linalg.norm(new_hub_scores-hub_scores)<tol):
            authority_scores,hub_scores=new_authority_scores,new_hub_scores
            break

        authority_scores,hub_scores=new_authority_scores,new_hub_scores

    return authority_scores,hub_scores
```

# EX8 Web Scraping On E-commerce platform using BeautifulSoup
https://github.com/SyedSaifGhouse/WDM_EXP8
```
def get_amazon_products(search_query):
(some code)
    if response.status_code == 200:
        soup = BeautifulSoup(response.content, 'html.parser')

        products = soup.find_all('div', {'data-component-type': 's-search-result'})

        for product in products:
            name_tag = product.find('h2')
            price_tag = product.find('span', class_='a-price-whole')

            if name_tag and price_tag:
                product_name = name_tag.get_text(strip=True)
                product_price = price_tag.get_text(strip=True)

                products_data.append({
                    'Product': product_name,
                    'Price': product_price
                })

    return sorted(products_data, key=lambda x: convert_price_to_float(x['Price']))

```

# EX9 Preprocessing on Twitter Data using Rapidminer
https://github.com/SyedSaifGhouse/WDM_EXP9
```
ONLY PROCEDURE

Procedure:
Import Twitter data: Import the Twitter data into RapidMiner. You can do this by selecting the appropriate data source operator, such as "Read Excel" or "Read CSV," and specifying the location of your Twitter data file.
Preprocess data: Preprocess the imported data to clean and prepare it for text processing. Use the following operators for preprocessing:
a. Tokenize: Split the text into individual words or tokens.

b. Transform Cases: Convert the text to lowercase or uppercase to ensure consistency.

c. Remove Stopwords: Remove common words that do not provide much meaningful information.

d. Remove Special Characters: Eliminate special characters, such as punctuation marks or symbols.

e. Remove Numbers: Exclude numeric values from the text.

Stemming: Apply stemming to reduce words to their root forms. You can use operators like "Stem (Porter)" for this purpose.
```


# EX10 [PROJECT] Sentimental Analysis on Any Dataset Using Rapidminer
https://github.com/SyedSaifGhouse/WDM_EXP10
```
ONLY PROCEDURE

Procedure:
Import Excel data
a. Drag the "Read Excel" operator from the IO folder onto the process canvas.

b. Double-click on the operator to open its configuration panel.

c. Specify the path to the Excel file you want to analyze.

d. Configure options such as sheet selection, header inclusion, etc.

e. Click on the "Run" button to execute the operator and import the Excel data.

Perform sentiment analysis with Generate Attributes operator
a. Drag the "Generate Attributes" operator from the Operators panel onto the canvas.

b. Connect the output of the "Extract Sentiment" operator to the input of the "Generate Attributes" operator.

c. Double-click on the "Generate Attributes" operator to configure it.

d. Specify a name for the new sentiment attribute you want to generate (e.g., "Sentiment").

e. Choose the sentiment analysis algorithm, "VADER."

f. Click on the "Run" button to perform sentiment analysis on the Excel data and generate the sentiment attribute.

Interpret and export the results
a. Analyze the sentiment analysis results from the generated visualizations.

b. If desired, drag the "Write Excel" operator onto the canvas to export the sentiment analysis results to a new Excel file.

c. Connect the output of the visualization operator(s) to the input of the "Write Excel" operator.

d. Configure the file path and other settings for the Excel export.

e. Click on the "Run" button to export the sentiment analysis results to a new Excel file.
```
