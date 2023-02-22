# Source
<div class="csl-entry">Maldonado, R. M., &#38; Harabagiu, S. M. (2019). Bootstrapping Adversarial Learning of Biomedical Ontology Alignments. <i>AMIA ... Annual Symposium Proceedings. AMIA Symposium</i>, <i>2019</i>, 627–636.</div>

# Data and Source Code
Data: SNOMEDCT, NCI Thesaurus and the foundation model of anatomy

# Key Concepts
- Ontologies
- Ontology Alignment
- Foundation Model of Anatomy
- Generative Adversarial Network
- Representation Learning
- Knowledge Graphs
- Semantic Web
- Biomedical Ontologies
- National Cancer Institute

# Abstract
Learning how to automatically align biomedical ontologies has been a long-standing goal, given their ever-growing content and the many applications that rely on them. Because the knowledge graphs underlying biomedical ontologies enable neural learning techniques to acquire knowledge embeddings as representations of these ontologies, neural learning can also consider ontology alignments. In this paper, we present the Knowledge-graph Alignment & Embedding Generative Adversarial Network (KAEGAN) which learns (a) to represent the relational knowledge from two distinct biomedical ontologies in the form of knowledge embeddings and (b) to use them for ontology alignment, by also relying on the ontology semantics. KAEGAN is a Generative Adversarial Network trained using bootstrapping to iteratively improve the learned alignments. Experimental results show promise, demonstrating that jointly learning ontology alignment and knowledge representation improves upon learning either in isolation.

# Short Summary
Biomedical ontologies encode knowledge by capturing ontological and biomedical expertise. The task of distilling structured knowledge from a knowledge graph into concept and relation embeddings is called a Knowledge Graph (KG). The KG Alignment & Embeding generative Adversarial Network (KEAGAN) learns to jointly embed distinct biomedical ontologies into the same semantic space. KEAGAN leverages relation knowledge encoded in the knowledge graph of an ontology as well as attributes of the medical concepts to learn alignment-oriented embeddings. This paper present this KEAGAN.

# Highlights
- Over the past two decades, the biomedical research community has increased its efforts to produce ontologies encoding biomedical knowledge, justified by the steady increase in biological and biomedical research and the growth of data that is being collected in all areas of biology and medicine.
- This paper focusses on the knowledge embedding representation and alignment of three available ontologies from Bioportal: SNOMEDCT, NCI Thesaurus and the foundation model of anatomy.
- The alignment-oriented knowledge embeddings learned by KEAGAN were evaluated in terms of their ability to produce an alignment between two biomedical knowledge graphs and model the semantics of the two encoded knowledge graphs.
- KEAGAN learns to jointly embed distinct biomedical ontologies into the same semantic embedding space such that the resulting embeddings can be used for knowledge graph alignment.
- KEAGAN leverages relational knowledge encoding in the KG of an ontology as well as attributes of the medical concepts to learn alignment-oriented embeddings.

# Detailed Summary
## Introduction
Over the past two decades, the biomedical research community has increased its efforts to produce ontologies encoding biomedical knowledge, justified by the steady increase in biological and biomedical research and the growth of data that is being collected in all areas of biology and medicine.

The bioPortal of the NCBO is the most comprehensive repository of biomedical ontologies in the world (over 760 ontologies with 9 million+ classes and 40 million+ indexed records).

Previous studies approaches the problem from the perspective of representation learning, aligning concepts using the word embeddings of their descriptions and automatically generated description paraphrases.

Furthermore, KG embedding methods have also been recently applied to general-domain and cross-lingual knowledge graph alignment with promising results.

The paper shows that by jointly learning KG alignment and knowledge embeddings for any pair of biomedical ontologies, that they can improve the results of learning either knowledge embeddings or knowledge alignments in isolation.

## Data
This paper focusses on the knowledge embedding representation and alignment of three available ontologies from Bioportal: SNOMEDCT, NCI Thesaurus and the foundation model of anatomy.

SNOMED CT is the largest of the three ontologies, encoding medical terms used in clinical documentation and reporting consisting of nearly 350,000 medical concepts as of January 2019.

Each of the used ontologies is distinct and designed independently.

Consequently, a subset of the concepts in each ontology also have representations in the other two ontologies.

As such, they have adapted the alignments provided by the OAEI to the supervised KG alignment problem.

## Methods

To learn Knowledge embeddings informing ontology alignments they have designed the KEAGAN, which learns hwo to embed two distinct biomedical ontologies into the same semantic space such that pairs of concepts from different ontologies can be aligned based on their similarity, while also encoding the semantics of both ontologies in the same, shared embedding space.

For example, the concept "Arterial structure" from SNOMED CT represents the same concept as "Artery" in the NCI Thesaurus, so there would be a pair (Arterial Structure, Artery) in A. It should be noted that $c_1 \equiv c_2$ can not hold if $c_1$ and $c_2$ are from the same ontology, so a concept $c_x$ from $X$ can be aligned with at most one concept $c_y$ from $Y$, and vice-versa.

This paper extends the GAN framework for learning KG embeddings to learn alignment-oriented knowledge embeddings.

Observing that the majority of randomly constructed invalid relation triples can be trivially recognized as invalid, the four generators of KEAGAN learn to produce more plausible, yet still invalid, relation triples in an attempt to fool the discriminator, for example $< Artery, IS_A, Blood_capillary>$ .
In this case, the discriminator needs to determine which of $T_{xy}$ and $\dot{T}_{xy}$ and which of $T_{yx}$ and $\dot{T}_{yx}$ is more plausible, using a loss function $\mathcal{L}_A$. 

For alignment-oriented embeddings, the scoring functions $f_D$ (of the discriminator) and $f_G$ (of the generators) should have the replacement property that if $c^{x}_{1} \in X$ has an aligned concept  $c^{y}_{1} \in Y$, $f(c^{x}_{1}, r^{x}, c^{x}_{2}) \approx f(c^{y}_{1}, r^{x}, c^{x}_{2})$ when $f$ is either $f_D$ or $f_G$.
That is to say, if a concept from a plausible triple of ontology $X$ is replaced with an aligned concept from ontology $Y$, the new triple should remain plausible under both scoring functions.

## Results
The alignment-oriented knowledge embeddings learned by KEAGAN were evaluated in terms of their ability to produce an alignment between two biomedical KGs and model the semantics of the two encoded KGs.

The following KEAGAN variation methods were evaluated:
- **KA-Classifier**: 
	- Neural Classifier
	- Learns a similarity function $q( \cdot )$
	- Minimizes the objective in equation 6
	- Does not use relational information of the two KGs that are being aligned.
	- Meant to evaluate the effect of relational information on embedding-based alignment.
	- Does not use loss from equations 8 or 10, and can therefore not be trained in an adversarial fashion.
- **KEAGAN-No-Class**:
	- Variant of KEAGAN
	- Does not use the classification loss $\mathcal{L}_C$.
	- learns to embed and align concepts using *only* the relational information from the 2 KGs.
	- Serves to evaluate the effect of $\mathcal{L}_C$ on both alignment and embedding.
- **KA-Discriminator**:
	- A model comprised of only the discriminator of KEAGAN.
	- meant to evaluate the effect of the GAN training regime.
	- trained using standard negative sampling instead of the generators.
- **KEAGAN-No-Context**: 
	- Variant of KEAGAN
	- Uses simple embedding lookup for $\overrightarrow{v} ( \cdot )$ in equation 3
	- eschewing context information from attributes and concept neighborhoods.
- **KEAGAN-No-Attr**:
	- Variant of KEAGAN
	- Does not use attribute information
	- Does not have $W_a A_c (c)$ in equation 3.
- **KEAGAN-No-Neigh**:
	- Variant of KEAGAN
	- Does not use neighborhood information
	- Does not have $W_a N-c (c)$ in equation 3.

Following the ontology alignment evaluation initiative, the ontology alignment is evaluated using Precision (P), Recall (R) and F1 as well as Hits@10 and Mean Reciprocal Rank.

Interestingly, the worst performing configurations were the KEAGAN-No-context and KEAGAN-No-Attr models, illustrating the importance of attribute information for ontology alignment.

PPa measures how often a model can select the valid triple from a pair of triples $(T, \dot{T}$) where $\hat{T}$ is a corrupted version of $T$.

To compute H@10 and MRR, they first create a set of rankings, one for each triple in the test set.

## Discussion
In general, the results show that KEAGAN is able to embed distinct KGs into the same semantic space such that the learned embeddings can be used for both ontology alignment and representation learning.

One possible reason for this is that concepts with differing names and descriptions from different ontologies may share similar relations with more well-defined concepts, causing the model to discover their alignment.

Precision is akin to Hits@1, but when they relax the evaluation to the top 10 they only see a 2% increase on average.

This finding indicates that when the model finds an alignment it is generally correct, but when the model is not able to determine alignment correctly, the probability it learns for the correct alignment is especially low.

The results presented in table 3 indicate that biomedical knowledge embeddings learned from distinct graphs are improved by jointly modeling the alignment between the graphs.

The alignment classification loss $\mathcal{L}_C$ plays a similar role in KEAGAN constraining aligned embeddings to be similar to one another, imposing its own type of smoothing which is shown to improve results.

## Conclusion
This paper presents the KEAGAN framework. It leans to jointly embed distinct biomedical ontologies into the same semantic embedding space such that the resulting embeddings can be used for KG alignment.

KEAGAN levereages relational knowledge encoded in the KG of an ontology as well as attributes of the medical concepts to learn alignment-oriented embeddings.

In addition to ontology alignment, the learned embeddings can be used to model the semantics of the encoded KGs.

Results indicate that learning to align and embed the knowledge graphs jointly improves upon learning the alignment and the embedding seperately.