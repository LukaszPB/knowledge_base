
# A Comprehensive Taxonomy for Explainable Artificial Intelligence: A Systematic Survey of Surveys on Methods and Concepts 

**Data:** 01.09.2024

**Autorzy:** Gesina Schwalbe, Bettina Finzel

## Definitions

> <span style="color: #F19837;">“Understanding is described as the human ability to recognize correlations,  as well as the context of a problem and is a necessary precondition for explanations (Bruckert et al, 2020). The concept of understanding can be divided into mechanistic understanding (”How does something work?”) and functional understanding (”What is its purpose?”) (P ́aez, 2019).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=7&annotation=BATKWMIF)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 7)</span>



> <span style="color: #F19837;">“Explicability refers to making properties of an AI model inspectable (Bruckert et al, 2020).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=7&annotation=KAQSX2SD)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 7)</span>



> <span style="color: #F19837;">“Explainability goes one step further than explicability and aims for making  (a) the context of an AI system’s reasoning, (b) the model, or (c) the evidence for a decision output accessible, such that they can be understood by a human (Bruckert et al, 2020).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=7&annotation=NL82L9C8)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 7)</span>



> <span style="color: #F19837;">“Transparency is fulfilled by an AI model, if its algorithmic behaviour with  respect to decision outputs or processes can be understood by a human mechanistically (P ́aez, 2019). Transparency will be discussed more closely in Subsubsection 5.1.2.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=7&annotation=FJH5Y4YW)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 7)</span>



> <span style="color: #F19837;">“Explaining means utilizing explicability or explainability to allow a human  to understand a model and its purpose (Bruckert et al, 2020; P ́aez, 2019).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=AX3JVB4V)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>



> <span style="color: #F19837;">“Global explanations explain the model and its logic as a whole (“How was  the conclusion derived?”).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=UVSQZAYQ)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>



> <span style="color: #F19837;">“Local explanations explain individual decisions or predictions of a model  (“Why was this example classified as a car?”).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=ZHH256LE)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>



> <span style="color: #F19837;">“Interpretability means that an AI model’s decision can be explained globally or locally (with respect to mechanistic understanding), and that the model’s purpose can be understood by a human actor (P ́aez, 2019)(i.e. functional understanding).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=5PWC6CHX)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>^interpretability



> <span style="color: #F19837;">“Correctability means that an AI system can be adapted by a human actor in  a targeted manner in order to ensure correct decisions (Kulesza et al, 2015; Teso and Kersting, 2019; Schmid and Finzel, 2020). Adaptation refers either to re-labelling of data (Teso and Kersting, 2019) or to changing of a model by constraining the learning process (Schmid and Finzel, 2020).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=AFK9WA8G)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>



> <span style="color: #F19837;">“Interactivity applies if one of the following is possible: (a) interactive explanations, meaning a human actor can incrementally explore the internal working of a model and the reasons behind its decision outcome; or (b) the human actor may adapt the AI system (correctability).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=T6QAK6DQ)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>



> <span style="color: #F19837;">“Comprehensibility relies, similar to interpretability, on local and global explanations and functional understanding. Additionally, comprehensible artificial intelligence fulfills interactivity (Bruckert et al, 2020; Schmid and Finzel, 2020). Both, interpretable presentation and intervention are considered as important aspects for in depth understanding and therefore preconditions to comprehensibility (see also (Gleicher, 2016)).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=X4B59FLS)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>



> <span style="color: #F19837;">“Human-AI system is a system that contains both algorithmic components  and a human actor, which have to cooperate to achieve a goal (Schmid and Finzel, 2020). We here consider in specific explanation systems, i.e., such human-AI systems in which the cooperation involves explanations about an algorithmic part of the system (the explanandum) by an explanator component, to the human interaction partner (the explainee) resulting in an action of the human (Bruckert et al, 2020).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=QDSP5HVP)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>



> <span style="color: #F19837;">“Explanandum (what is to be explained, cf. Subsection 5.1) refers to what is to  be explained in an explanation system. This usually encompasses a model (e.g., a deep neural network), We here also refer to an explanandum as the object of explanation.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=T5HCNFRG)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>



> <span style="color: #F19837;">“Explanator (the one that explains, cf. Subsection 5.2) is the explanation  system component providing explanations.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=T8V8BJK5)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>



> <span style="color: #F19837;">“Explainee (the one to whom the explanandum is explained) is the receiver of  the explanations in the explanation system. Note that this often but not necessarily is a human. Explanations may also be used e.g., in multi-agent systems for communication between the agents and without a human in the loop in most of the information exchange scenarios.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=8&annotation=NPM3ITTW)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 8)</span>



> <span style="color: #F19837;">“Interpretable models are defined as machine learning techniques that learn  more structured representations, or that allow for tracing causal relationships. They are inherently interpretable (cf. definition in Subsection 5.2), i.e., no additional methods need to be applied to explain them, unless the structured representations or relationship are too complex to be processed by a human actor at hand.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=9&annotation=M9Z8ICTR)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 9)</span>



> <span style="color: #F19837;">“Interpretable machine learning (iML) is the area of research concerned  with the creation of interpretable AI systems (interpretable models).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=9&annotation=KIS9CHQW)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 9)</span>



> <span style="color: #F19837;">“Model induction (also called model distillation, student-teacher approach,  or reprojection (Gleicher, 2016)) is a strategy that summarizes techniques which are used to infer an approximate explainable model—the (explainable) proxy or surrogate model —by observing the input-output behaviour of a model that is explained.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=9&annotation=4QZU74T3)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 9)</span>



> <span style="color: #F19837;">“Deep explanation refers to combining deep learning with other methods  in order to create hybrid systems that produce richer representations of what a deep neural network has learned, and that enable extraction of underlying semantic concepts (Gunning and Aha, 2019).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=9&annotation=QZ8JICPV)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 9)</span>



> <span style="color: #F19837;">“Comprehensible artificial intelligence (cAI) is the result of a process  that unites local interpretability based on XAI methods and global interpretability with the help of iML (Bruckert et al, 2020). The ultimate goal of such systems would be to reach ultra-strong machine learning, where machine learning helps humans to improve in their tasks. For example, (Muggleton et al, 2018) examined the comprehensibility of programs learned with Inductive Logic Programming, and (Schmid et al, 2016; Schmid and Finzel, 2020) showed that the comprehensibility of such programs could help laymen to understand how and why a certain prediction was derived.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=9&annotation=W9KBZ57Q)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 9)</span>



> <span style="color: #F19837;">“Explainable artificial intelligence (XAI) is the area of research concerned with explaining an AI system’s decision.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=9&annotation=ZEZN5XWE)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 9)</span>

Above list of definitions is complete and precise, having many reference to sources. But a little hard to understand

## Important

> <span style="color: #FFD400;">“The second, more user-centric, goal defined by DARPA requires a highly inter-disciplinary perspective. This is based on fields such as computer science, social sciences as well as psychology in order to produce more explainable models, suitable explanation interfaces, and to communicate explanations effectively under consideration of psychological aspects.  Miller (2019), e.g., made an important contribution to the implementation of the user-centric perspective with his paper on artificial intelligence from the viewpoint of the social sciences. He considers philosophical, psychological, and interaction-relevant aspects of explanation, examining different frameworks and requirements. An important turn toward a user-centric focus of XAI was also supported by Rudin (2019) in her paper from 2019, where she argues for using inherently interpretable models instead of opaque models, motivated by the right to explanation and the societal impact of intransparent models.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=6&annotation=G7FZ529A)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 6)</span>


## Interesting points
## Doubts
## Ideas

> <span style="color: #A28AE5;">“Decision tables and rules as experimentally evaluated by Huysmans et al  (2011); Allahyari and Lavesson (2011); Freitas (2014); This encompasses boolean rules as can be extracted from decision trees or fuzzy or firstorder logic rules. For further insights into inductive logic programming approaches to find the latter kind of rules, see, e.g., the recent survey by Cropper et al (2020).” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=28&annotation=JQH8LIFR)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 28)</span>

Rules can be extracted from decision trees. What about extracting rules from Boosting trees and then using optimisers to find optimal subset of rules. One of the problems would be including voting mechanism present in tree collections.

## Articles

> <span style="color: #2EA8E5;">“Gilpin et al (2018); Adadi and Berrada (2018); Arrieta et al (2020)” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=4&annotation=EA5TCBP5)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 4)</span>

Most relevant works, I already read Arrieta et al (2020)


> <span style="color: #2EA8E5;">“Important work that is concerned with definitions for XAI can be found in, e.g., Lipton (2018), Adadi and Berrada (2018), and the work of Doshi-Velez and Kim (2017) who are often cited as base work for formalizing XAI terms (cf. e.g. (Linardatos et al, 2021)). Some definitions are taken from Bruckert et al (2020), who present explanation as a process involving recognition, understanding and explicability respectively explainability, as well as interpretability.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=7&annotation=8NEZ5RI7)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 7)</span>

XAI definitions sources


> <span style="color: #2EA8E5;">“A full focus on metrics for evaluating XAI methods is set in the recent work by Zhou et al (2021). This medium-length, detailed meta-study reviews diverse XAI metrics, aligned with shallow taxonomies both for methods and metrics.” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=14&annotation=ZA8HMVSJ)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 14)</span>

Good entry point for XAI metrics

## I don't understand

> <span style="color: #E56EEE;">“fuzzy logic” ([PDF](zotero://open-pdf/library/items/SSHQL97X?page=30&annotation=ZAGJS4XK)) (Gesina Schwalbe, Bettina Finzel, 1725141600000, p. 30)</span>

need to learn more about fuzzy logic/rules
