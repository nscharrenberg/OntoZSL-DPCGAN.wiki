# Source
<div class="csl-entry">Chen, J., Hu, P., Jimenez-Ruiz, E., Holter, O. M., Antonyrajah, D., &#38; Horrocks, I. (2021). OWL2Vec*: embedding of OWL ontologies. <i>Machine Learning</i>, <i>110</i>(7), 1813–1845. https://doi.org/10.1007/S10994-021-05997-6/FIGURES/5</div>

# Data and Source code
https://github.com/KRR-Oxford/OWL2Vec-Star

**Note: Used by MOWL**

# Key Concepts
- Ontologies
- OWL Format
- IRI
- Description Logic
- Semantics
- Word Embeddings
- Knowledge GRaphs
- URI
- Random Forests
- Support Vector Classifier
- Logistic Regression

# Abstract
Semantic embedding of knowledge graphs has been widely studied and used for prediction and statistical analysis tasks across various domains such as Natural Language Processing and the Semantic Web. However, less attention has been paid to developing robust methods for embedding OWL (Web Ontology Language) ontologies, which contain richer semantic information than plain knowledge graphs and have been widely adopted in domains such as bioinformatics.  In this paper,  we propose a  random walk and word embedding-based ontology embedding method named OWL2Vec*, which encodes the semantics of an OWL ontology by taking into account its graph structure, lexical information, and logical constructors. Our empirical evaluation with three real-world datasets suggests that OWL2Vec* benefits from these three different aspects of ontology in class membership prediction and class subsumption prediction tasks. Furthermore, OWL2Vec* often significantly outperforms the state-of-the-art methods in our experiments.

# Short Summary
OWL2Vec* extracts documents from ontologies that capture its graph structure, axioms of logical constructors and its lexical information.
Learning a word embedding model for both entity embeddings and word embeddings. The framework has been tested on class membership prediction and class subsumption prediction with HeLis, FoodOn and GO.

In recent years, the semantic embeddings of knowledge graphs have been widely investigated. Experiments suggest that lexical information plays a very important role in both class membership prediction and class subsumption prediction. 
A new word embedding architecture has to be developed in order to improve further ontology embeddings.

# Bulletpoints
- Knowledge Graphs have been widely investigated in recent years.
- The OWL2Vec* technique belongs to the word embedding paradigm, but this paper emphasizes its study on OWL ontologies instead of knowledge graphs, to attempt and preserve semantics of the graph structure and its lexical information including logical constructors.
- Membership prediction evaluated on HeLis, Subsumption prediction evaluated on FoodOn and Go.
- Lexical information plays a crucial role in both class membership and subsumption prediction.
- Future work includes the development of a new word embedding architecture and training method to improve ontology embeddings.