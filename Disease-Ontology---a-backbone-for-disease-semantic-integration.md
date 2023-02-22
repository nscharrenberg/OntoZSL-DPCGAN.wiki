# Source
<div class="csl-entry">Schriml, L. M., Arze, C., Nadendla, S., Chang, Y.-W. W., Mazaitis, M., Felix, V., Feng, G., &#38; Kibbe, W. A. (2012). Disease Ontology: a backbone for disease semantic integration. <i>Nucleic Acids Research</i>, <i>40</i>(D1), D940–D946. https://doi.org/10.1093/nar/gkr972</div>

# Data and Source Code
github: [https://github.com/IGS/disease-ontology](https://github.com/IGS/disease-ontology)

data: [https://disease-ontology.org/](https://disease-ontology.org/)

# Key Concepts
- Foundational Model of Anatomy
- Human Phenotype Ontology
- Semantic Integration
- Human Diseases
- Ontologies
- Directed Acyclic Graphs
- Disease Ontologies

# Abstract
The Disease Ontology (DO) database (http:// disease-ontology.org) represents a comprehensive knowledge base of 8043 inherited, developmental and acquired human diseases (DO version 3, revision 2510). The DO web browser has been designed for speed, efficiency and robustness through the use of a graph database. Full-text contextual searching functionality using Lucene allows the querying of name, synonym, definition, DOID and cross-reference (xrefs) with complex Boolean search strings. The DO semantically integrates disease and medical vocabularies through extensive cross mapping and integration of MeSH, ICD, NCI’s thesaurus, SNOMED CT and OMIM disease-specific terms and identifiers. The DO is utilized for disease annotation by major biomedical databases (e.g. Array Express, NIF, IEDB), as a standard representation of human disease in biomedical ontologies (e.g. IDO, Cell line ontology, NIFSTD ontology, Experimental Factor Ontology, Influenza Ontology), and as an ontological cross mappings resource between DO, MeSH and OMIM (e.g. GeneWiki). The DO project (http://diseaseontology.sf.net) has been incorporated into open source tools (e.g. Gene Answers, FunDO) to connect gene and disease biomedical data through the lens of human disease. The next iteration of the DO web browser will integrate DO’s extended relations and logical definition representation along with these biomedical resource cross-mappings.

# Short Summary
The DO was developed to create a single structure for the classification of a disease. The DO addresses the complexity of disease nomenclature through the inclusion of MeSH, OMIM, ICD and SNOMEDCT concept names and IDs. The Disease Ontology Web Browser provides a framework for data mining, reasoning and inference. The DO project has provided the ontological framework for uniform data management and consistent annotation of human disease terms.

# Highlights
- Scientists have documentation variations in human health in ordre to discover the mystery of diseases for centuries.
- The DO web browser provides a framework for data mining, reasoning and inference enabling the exploration of biomedical disease and gene data for ongoing research and novel discovery based on the shared representation of diseases.
- They present the new DO database (incl. web browser), a description of the DOs semantic integration activities, data updates and the DOs development directions.
- The DO project provides the ontological framework for uniform data management and consistent annotation of human disease terms in biomedical databases and ontologies.
- The DO has bagun to expand their set of cross-product relations linking DO terms to orthogonal ontologies with the annotation of disease attributes with 932 logical definitions in the DOs logical definition file (HumanDO_xp.obo) to the foundational model of anatomy, human phenotype ontology, NCBI organismal classification vocabulary, tarnsmission process ontology, symptom ontology, PATO, GO and cell type ontology.
- The DOs extensive cross-mapping and inclusion of concepts from the standard clinical and medical terminologies such as MeSH, ICD, OMIM and NCI thesaurus, into an ontological classification of disease provides a rich resource for semantically connecting phenotype, gene and genetic information related to human diseases.


# Detailed Summary
## Introduction
From ancient textx to experimental results reported in literature today, scientists have documented variation in human health in order to unravel the mystery of diseases.

Diagnostic evaluation, treatment and data comparison over time and between studies can be greatly facilitated by semantically consistent annotations such as those available through the Disease Ontology (DO).

The DO is developed to create a single structure for the classification of diseases which unifies the representation of diseases among the many and varied terminologies and vocabularies into a relational ontology that permits inference and reasoning of the relationships between disease terms and concepts and is optimized towards annotating diseases.

The DO addresses the complexity of disease nomenclature through the inclusion of MeSH, OMIM, ICD and SNOMEDCT concept names and IDs.

The DO web browser provides a framework for data mining, reasoning and inference enabling the exploration of biomedical disease and gene data for ongoing research and novel discovery on the shared representation of diseases.

## The Scope
The DO is an open source ontological description of human diseases, organized from a clinical perspective of disease etiology and location.

This exploration leverages the semantic richness embedded in the DO.

The DO is organized into eight main nodes to represent cellular proliferation, mental health, anatomical entity, infectious agent, metabolism and genetic diseases along with medical disorders and syndromes anchored by traceable, stable identifiers (DOIDs).

The DO project continues to improve and expand the representation of all human disease with the addition of new DO terms as needed for curation, term requests and collaborative development.

It encompasses clinical descriptors of diseases, the DO has a clarified DO ontological scope with the adoption of the OGMS ontological definition of diseases. 

## Semantic Integration
The breadth of immune systems, bone, mental, genetic and infectious disease subtrees in the DO have been broadened through collaborative efforts with the DO team improving the DO to meet the needs of the community.

The DO project provided the ontological framework for uniform data management and consistent annotation ofh uman disease terms in biomedical databases and ontologies.

The Immune Etitope Database (IEDB) containing etitope records  are annotated with 168 DO terms.

Experimental expression records at the EBIs Array Express have been annotated with DO terms representing an extensive resource for understanding the relationships between diseases and gene functions.

The DO continues to be utilized by a growing set of biomedical ontologies as a standard representation of diseases.

## Content and Structure
The DO is logically structured into major types of diseases to enable guided expansion of the ontologies.

The DOs stable HumanDO.obo file provides the basis to advance the DOs representation of the complex relationships between diseases, disorder and phenotype.

Expansion of DOs set of relations in the humanDO_xp.obo file will expand the DOs ability to define these complex relationships.

For example, the DO defines adenocarcinoma as a type of (is_a_relationship) carcinoma that is derived from epithelial cells which originate in glandular tissue.

Curatorial efforts are ongoing to represent secondary parentage with the creation of cross-reference definitions in the HumanDO_xp.obo logical definition file.

They are investigating a technical solution to enable the connection of external references through a synthetic term derived from the logical definitions.
