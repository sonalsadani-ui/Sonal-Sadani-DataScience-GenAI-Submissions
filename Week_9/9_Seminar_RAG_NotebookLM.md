# Week 9 Seminar: Building a RAG System with NotebookLM

## Aim
The aim of this seminar was to build a simple Retrieval Augmented Generation (RAG) system with Google NotebookLM and to test how it behaves in practice, using the module's own lecture and seminar slides as the knowledge base.

## What was done
A NotebookLM notebook named "IB2AD0 Module Tutor" was created, and 14 PDF sources were uploaded (the lecture and seminar slides for Sessions 1 to 9). NotebookLM splits these documents into chunks, embeds them and retrieves the most relevant chunks for each question, so it works as a ready-made RAG system. Five test questions were then asked, each designed to check a different behaviour discussed in the lecture, and two Studio features (Mind Map and Quiz) were tried.

## Test questions and observations

**1. Basic retrieval (random forest vs gradient boosting).** The answer was detailed and every claim carried numbered citations linking to the Session 5 slides. This shows the "Retrieve" step of RAG directly. However, the answer described gradient boosting as re-weighting misclassified points from an initial weight of 1/n, which is strictly the AdaBoost procedure; gradient boosting fits each new tree to the residuals. A check of the Session 5 slides showed that they describe boosting in this same mixed way, so the system was faithful to its source. This illustrates that a RAG system can only be as accurate as the documents it retrieves from (garbage in, garbage out).

**2. Retrieval across several documents (development of models from Session 4 to Session 8).** The answer drew on several PDFs at once, which shows that one augmented prompt can combine chunks from many sources.

**3. Out-of-scope question (quantum computing).** The system stated clearly that the topic is not covered in the sources and did not invent an answer. This is the behaviour requested by the augmented prompt template ("If you don't know the answer, just say that you don't know"). It then offered to search the web, which reflects the agent idea of turning to a different tool when the first one cannot solve the problem (Think, Act, Observe).

**4. Applying the lecture's decision tree (HR policy questions at a bank).** The system followed the decision tree correctly: the task needs no new skill but does need domain-specific knowledge, so RAG is the right approach. It also found that the lecture uses an HR-policy knowledge base as its own example. Part of the supporting explanation, such as the point that context windows cannot hold full policy manuals, came from the model's general knowledge, but it was still placed next to citations. A citation therefore does not guarantee that the source fully supports the sentence it is attached to, and important claims still need to be checked against the source.

**5. Structured prompt (a five-question quiz on Sessions 6 to 8).** A prompt using the elements from the lecture (role, task, focus, format and tone) produced a quiz in which each answer was linked to its session, for example RLHF to Session 8. This is a small data product built on top of the knowledge base.

**Studio features.** The Mind Map produced one branch per session, from data preparation through classical machine learning and deep learning to transformers, RAG and agents. Clicking a node automatically sends a templated question about that topic. Both the Mind Map and the Quiz are pre-written prompt templates run over the same retrieved sources, and each generation uses part of an AI usage allowance, which links to the lecture's point about balancing quality against cost.

## Reflection
NotebookLM shows the main strengths of RAG described in the lecture. Answers are grounded in the uploaded documents, sources can be checked through citations, and the system declines to answer when the information is not available. Building it took only a few minutes, which matches the lecture's point that a RAG prototype reaches useful quality quickly.

The exercise also showed its limits. The system repeated an imprecise description from the slides without questioning it, and some cited explanations included content that did not come from the sources. Reaching production quality would therefore need curated, accurate documents and human checking of important answers. This is consistent with the lecture's reality check: AI systems remain hard to test and depend heavily on data quality, and human judgement is still needed to interpret and verify their outputs.

## Use of AI
The NotebookLM exercise and the observations were carried out independently. Claude (Anthropic) was used to help structure this write-up.
