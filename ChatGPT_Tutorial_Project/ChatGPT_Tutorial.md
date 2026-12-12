---
title: "A Beginner's Tutorial: Using ChatGPT for Biomedical Research"
author: "Amna Aleem"
date: "`r Sys.Date()`"
output:
  html_document:
    toc: true
    toc_depth: 3
    number_sections: false
    theme: readable
---
## **ChatGPT Tutorial**

# 1. Access ChatGPT

1. Open the [ChatGPT website](https://chatgpt.com/).
2. Sign in or create an account, following the instructions on the website.
3. Start a new conversation.
4. Type a question or prompt in the message box and submit it.
5. Review the response critically. Do not assume that a confident-sounding answer is correct.

OpenAI's [Help Center](https://help.openai.com/en/) provides official product guidance. Features and account options can change, so consult the current Help Center for the latest instructions.

**Screenshot 1 — Initial research prompt**

For this demonstration, the example task is to develop a preliminary biomedical research question about using publicly available gene-expression data to distinguish active tuberculosis (TB) from latent TB infection (LTBI). The screenshots below document parts of an actual ChatGPT conversation about this topic, including prompt development, research-question suggestions, PubMed search strategies, possible datasets, and research limitations.

A useful prompt should identify:

- **Role or context:** what kind of help is needed.
- **Task:** the specific work ChatGPT should perform.
- **Scope:** what to include and what to avoid.
- **Output format:** how the answer should be organized.
- **Verification:** ask for search terms or sources that can be checked independently.



![ChatGPT Tutorial Project](screenshots/chatgpt_TB_research_prompt.png)



**Screenshot 2 — ChatGPT's suggested research questions**

This screenshot shows the response with candidate research questions. Treat these as preliminary ideas that require literature review and feasibility checks.

![ChatGPT Tutorial Project](screenshots/research_questions.png)


**Screenshot 3 — PubMed search strategy**

This screenshot documents suggested PubMed keywords and Boolean search strategies. The separate search screenshot below records example searches. Confirm the search results directly in PubMed before citing any article.


1. Open [PubMed](https://pubmed.ncbi.nlm.nih.gov/).
2. Copy one or more search terms suggested by ChatGPT.
3. Try combining terms with Boolean operators such as `AND` and `OR`.
4. Review the article title, authors, journal, publication date, and abstract.
5. Open the publisher's full text when available and check whether it supports the claim.
6. Record the article's PMID or DOI so another reader can find it.
7. If no relevant article is found, revise the search or report that the claim could not be verified.

Example PubMed search:

[ tuberculosis AND latent tuberculosis AND gene expression ](https://pubmed.ncbi.nlm.nih.gov/?term=tuberculosis+AND+latent+tuberculosis+AND+gene+expression)

A search result does not automatically prove a statement. Read the abstract and, when possible, the full article. Check the study population, methods, sample size, and limitations. The screenshots in this tutorial document the search workflow; they are not a substitute for citing and reading the original PubMed-indexed papers.

![ChatGPT Tutorial Project](screenshots/pubmed_search_strategy.png)


The following screenshot shows the search strings used to look for TB gene-expression studies.

![ChatGPT Tutorial Project](screenshots/pubmed_searches.png)

## Example: Reviewing candidate public datasets

This screenshot records a ChatGPT-assisted step for identifying possible public gene-expression datasets. Dataset details must still be checked at the linked repository or original publication before use.

![ChatGPT Tutorial Project](screenshots/candidate_datasets.png)

## Example: Considering research limitations

This screenshot shows a discussion of possible limitations. These are considerations to investigate, not results from an analysis.

![ChatGPT Tutorial Project](screenshots/research_limitations.png)


## Additional research resources

![ChatGPT Tutorial Project](screenshots/biomarker_resources.png)

# 5. Improve the prompt when the answer is too broad

If the first answer is too general, ask a focused follow-up. For example:

> Narrow the research questions to projects that can be investigated using an existing, publicly available gene-expression dataset. For each question, identify the outcome, potential predictors, and a suitable basic analysis. Do not claim that a dataset contains particular variables unless you provide a source that I can verify.

You can also ask ChatGPT to explain unfamiliar terminology:

> Explain the difference between active tuberculosis and latent tuberculosis infection, and identify which parts of your explanation I should verify in peer-reviewed sources. Give me PubMed search terms rather than unverified citations.

The goal is to improve clarity and usefulness—not to keep prompting until ChatGPT gives a preferred answer.

# 6. Evaluate the response critically

Use this checklist before relying on a ChatGPT response:

- [ ] Does the answer address the research question?
- [ ] Are scientific claims supported by reliable sources?
- [ ] Do the cited articles actually exist?
- [ ] Do the articles support the specific claims being made?
- [ ] Are limitations and uncertainty acknowledged?
- [ ] Have I avoided sharing personal, patient, or confidential information?
- [ ] Can another person reproduce the search and follow the steps?

If a reference cannot be found in PubMed, Crossref, the journal website, or another reliable scholarly source, do not cite it as a verified article.

# 7. Strengths and limitations

**Potential strengths**

- Helps brainstorm and refine research questions.
- Can explain unfamiliar terminology in simpler language.
- Can suggest keywords and Boolean search strategies.
- Can help organize notes, outlines, and code explanations.

**Important limitations**

- May provide incorrect or outdated information.
- May generate references that are inaccurate or do not exist.
- May overlook relevant studies or misinterpret an article.
- May reflect biases in its training data or responses.
- Does not replace a domain expert, statistical review, or reading the original research.

# 8. Responsible use and privacy

- Do not enter identifiable patient information, protected health information, passwords, or confidential/unpublished research data unless you have explicit institutional approval and an appropriate approved environment.
- Check your institution's policies before using AI for coursework or research.
- Verify scientific claims and references against original sources.
- Disclose AI assistance according to course and journal requirements.
- Keep a record of important prompts and the steps used to verify the output.
- Do not present AI-generated text, code, analysis, or references as independently verified work.

For current information about how OpenAI handles data, consult its [Data Controls FAQ](https://help.openai.com/en/articles/7730893-data-controls-faq) and [Data Usage FAQ](https://help.openai.com/en/articles/7039943-data-usage-for-consumer-services-faq). Review the current terms and settings rather than relying on an old screenshot or description.

# 9. Official documentation and learning resources

1. **OpenAI Help Center.** Official help and product guidance for ChatGPT.  
   <https://help.openai.com/en/>

2. **OpenAI — Data Controls FAQ.** Information about data controls.  
   <https://help.openai.com/en/articles/7730893-data-controls-faq>

3. **National Library of Medicine — PubMed User Guide.** Official guidance for searching PubMed.  
   <https://pubmed.ncbi.nlm.nih.gov/help/>




