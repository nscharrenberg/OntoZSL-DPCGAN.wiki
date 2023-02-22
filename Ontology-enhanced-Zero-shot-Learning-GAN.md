# Source
<div class="csl-entry">Geng, Y., Chen, J., Chen, Z., Pan, J. Z., Ye, Z., Yuan, Z., Jia, Y., &#38; Chen, H. (2021). <i>OntoZSL: Ontology-enhanced Zero-shot Learning</i>.</div>

# Data and Source code
github: [GitHub - genggengcss/OntoZSL](https://github.com/genggengcss/OntoZSL)

# Key Concepts
- Semantic Relationships
- generative Adversarial Networks
- Image Classification
- Semantic Web
- Ontologies
- Knowledge Graph embeddings

# Abstract
Zero-shot Learning (ZSL), which aims to predict for those classes that have never appeared in the training data, has arisen hot research interests. The key of implementing ZSL is to leverage the prior knowledge of classes which builds the semantic relationship between classes and enables the transfer of the learned models (e.g., features) from training classes (i.e., seen classes) to unseen classes. However, the priors adopted by the existing methods are relatively limited with incomplete semantics. In this paper, we explore richer and more competitive prior knowledge to model the inter-class relationship for ZSL via ontology-based knowledge representation and semantic embedding. Meanwhile, to address the data imbalance between seen classes and unseen classes, we developed a generative ZSL framework with Generative Adversarial Networks (GANs). Our main findings include: (i) an ontology-enhanced ZSL framework that can be applied to different domains, such as image classification (IMGC) and knowledge graph completion (KGC); (ii) a comprehensive evaluation with multiple zero-shot datasets from different domains, where our method often achieves better performance than the state-of-the-art models. In particular, on four representative ZSL baselines of IMGC, the ontology-based class semantics outperform the previous priors e.g., the word embeddings of classes by an average of 12.4 accuracy points in the standard ZSL across two example datasets (see Figure 4).

# Short Summary
This paper aims to use zero-shot learning (ZSL) to develop models that are trained on data of seen classes and class semantic descriptions to make predictions on unseen classes. It does this through the use of ontological schema's to model prior knowledge for ZSL, effectively fusing existing priors such as class hierarchiy, attributes and textual descriptions for image classes.

Three datasets were used to analyse their approach.

# Highlights
- ZSL is inspired by the humans' abilities to recognize new concepts only for their semantic descriptions and previous recognition experience. It does this through the development of models that are trained on data of "seen" classes and their class semantic descriptions, such that predictions on unseen classes can be made.
- Short proposition: Use ontological schema to model the prior knowledge for ZSL.
- The paper achieves the best results on all three datasets using their method implementation of ZSL.
	- This is in comparison to a mapping-based baseline such as DeVise, CONSEand and a generative baseline such as GAZSL, LsrGAN.
	- The papers implementations outperforms these traditional class attribute annotations used for animals with attributes and class word embeddings for ImNet-A and ImNet-O.
- The developed framework: OntoZSL for image classification.
	- Uses well-suited semantic embedding techniques for ontology encoding.
	- Adopted a GAN for feature generation.
- Main focus was only the newly-added knowledge graph relations for the knowledge graph completion (KGC) task.

# Detailed Summary
## Introduction
Machine learning often operates on a closed world assumption. Zero-shot learning aims to develop models trained on data of seen classes to make predictions on unseen classes. The paper proposes a novel ZSL framework called OntoZSL which not only enhanced the class semantics with an ontology-based model but also employs an ontology-generative model.

## Preliminaries
Zero-shot learning  in image classification is to recognize the new viewpoints whose images are not seen during training. Zero-shot knowledge graph completion is proposed to improve knowledge graphs by completing the triple facts in KGs when one of $h, r$ is missing. They studied two settings:
- A standard ZSL whcih classifies the testing set with candidates from $\gamma_u$ 
- A generalized ZSL

## Related work
The paper uses prio knowledge previously used in the ZSL literature to model relationships between classes. they also introduce and evaluate the GAn framework for feature generation. It is concluded by introducing their textual descriptions or entity-dependent semantic substructure. At which it discussed the ZSL strategy.

## Methodology
A general ZSL framework is proposed (ontoZSL). It builds upon an ontology embedding technique and a GAN. It can be applied to two different ZSL tasks: image classification (IMGC) and knowledge graph completion (KGC).

## Experiments
The ontological schema for IMGC mainly focusses on the class hierarchy, class attributes and literal descriptions. We evaluate the zero-shot image classification task with a standard benchmark named "Animals with Attributes" and two benchmark on ImNet (ImNet-A and ImNet-O) which are more challenging as they have fewer seen classes.

## Conclusion
This paper proposes to use an ontological schema to model the prior knowledge for ZSL. It not only effectively fuses the existing priors such as class hierarchy, class attributes and textual descriptions for image classes. It also additionally introduces more comprehensive prior information such as relation value constraints for KG relations.