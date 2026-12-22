# AI-Powered Resume Analyzer & Job Matcher

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

An early Python and Streamlit project that extracts text from PDF resumes, identifies candidate skills, compares them with job requirements and visualizes resume content. It explores how NLP-style text processing and approximate matching can support career discovery.

## How it works

```mermaid
flowchart LR
    A[Resume PDF] --> B[PyMuPDF text extraction]
    B --> C[Skill extraction]
    C --> D[Fuzzy job matching]
    D --> E[Ranked matches]
    B --> F[Word cloud visualization]
```

## Features and implementation

| Module | Library / approach |
| --- | --- |
| PDF text extraction | PyMuPDF |
| Skill identification | Text matching against a skill list |
| Job matching | FuzzyWuzzy and Pandas |
| Visualization | Matplotlib and WordCloud |
| User interface | Streamlit |

## Run locally

```bash
pip install streamlit pymupdf pandas fuzzywuzzy matplotlib wordcloud
streamlit run streamlit2.py
```

Use a synthetic or anonymized PDF to test the workflow. Matches are approximate suggestions based on available skills and job data, not hiring decisions.

## Project files

- [streamlit2.py](streamlit2.py): resume-processing and job-matching interface.
- [Text-to-image notebook](Text__to_image_creating.ipynb): separate AI experimentation notebook included in this repository.

## Related project

[AI Resume Analyzer — newer full-stack version](https://github.com/shivam-sharma-BKBIET/AI-Resume-Analyzer) · [Live frontend](https://ai-resume-analyzer-zeta-lemon.vercel.app/)

**Shivam Sharma** · [GitHub](https://github.com/shivam-sharma-BKBIET) · [LinkedIn](https://www.linkedin.com/in/shivam-sharma-91123127b/)
