# Web Mining and Applied NLP Project Report

Web Mining and Applied NLP | Project 06 | Example Report

## Overview

This project introduces a complete
natural language processing pipeline
for analyzing text extracted from web documents.

The objective is to acquire HTML,
validate document structure,
extract and clean text,
engineer NLP features,
analyze vocabulary patterns,
and persist the results.

The project extends the earlier EVTL architecture
by introducing an explicit Analyze stage.

The resulting architecture is
Extract, Validate, Transform, Analyze, Load (EVTAL).

## Tools and Methods

The project uses:

- Python for pipeline orchestration and processing.
- Requests for retrieving HTML documents.
- BeautifulSoup for parsing and extracting HTML content.
- spaCy for tokenization and linguistic text processing.
- Pandas for structured data transformation.
- Token counts and type-token ratios for describing vocabulary.
- Matplotlib for token frequency visualizations.
- WordCloud for visual exploration of vocabulary.
- CSV for persistent output.
- Logging for execution records.
- Ruff, ty, and pytest for code verification.
- Zensical and GitHub Pages for published documentation.

The example retrieves an academic paper's
abstract page from arXiv.

The pipeline implements five stages:

- **Extract** - retrieve HTML and preserve the raw document.
- **Validate** - verify the expected HTML structure.
- **Transform** - extract metadata, clean text, and engineer NLP features.
- **Analyze** - compute token frequencies and create visualizations.
- **Load** - save the processed dataset to a CSV file.

The Transform stage uses spaCy
with the `en_core_web_sm` English language model.

The example calculates token counts,
unique token counts, type-token ratios,
and other derived text features.

The Analyze stage produces a token frequency chart
and a word cloud.

## Technical Modification

Phase 4.4 of the analyze pipeline was adjusted to include token
percentages. Looking at the frequency of the top 20 in isolation
can look inflated by itself and in visuals. Adding percentages
in comparison to the entire document provides context to the
percentage of cleaned tokens in totality. The assumption was that
an academic paper would have fairly low redundancy in tokens
and the final output confirmed that assumption with the highest
frequency being 2.31%.

![Percentage of Tokens](image.png)

## Custom Project Method

Using an the academic paper here, https://arxiv.org/abs/2611.31465, the
technical modification on the example project was utilized in the EVTAL
pipeline to idenitfy percentages of cleaned tokens. The percentage
frequency for the top token, images, was 3.33%, compared to the
technical modification on the example project of 2.31%. A slight increase;
however, the original summation that an acadmic paper would have minimal
redundancies in vocabulary is still supported with lower percentages
overall.

```shell
uv run python -m nlp.pipeline_web_html_goucher
```

## Custom Project Results and Recommendations

![Custom Word Cloud](data/processed/goucher_wordcloud.png)

![Custom Top Tokens](data/processed/goucher_top_tokens.png)

The cleaned token returns in both visuals appear to have
value analytically speaking and do not appear to have additional
stop word adjustments needed. The percentage of cleaned tokens
does not present very much analytical value given the academic
nature of the text and minimal redundancy in vocabulary that is
typical of these types of text. Almost a quarter of the text, 23.1%,
was removed in the preprocessing phase, which is a considerable volume.
This initial pipeline appears useful as an initial phase of analysis,
next steps would likely include some additional domain insight to
help fine tune aspects of the analysis that may be more directly
insightful. Language specific to this field would be very beneficial.

## Verification

A successful execution displays:

    Pipeline executed successfully!

The pipeline records execution details in a project log.

The following artifacts are created:

- `data/raw/goucher_raw.html` - original HTML document.
- `data/processed/goucher_processed.csv` - processed NLP dataset.
- `data/processed/goucher_top_tokens.png` - token frequency chart.
- `data/processed/goucher_wordcloud.png` - word cloud visualization.

These results demonstrate that the pipeline can
acquire, validate, transform, analyze,
and persist web text data.

Automated tests provide additional verification
of the pipeline's expected behavior.

## Interpretation

Natural language processing requires
more than extracting text from documents.

Text must be represented in ways
that support meaningful analysis.

Token frequencies describe recurring vocabulary,
while unique token counts and type-token ratios
provide measures of vocabulary diversity.

Visualizations help reveal dominant terms
and suggest questions for further investigation.

Preprocessing decisions affect these results.
Removing punctuation, normalizing text,
and filtering stopwords may reduce noise,
but can also remove meaningful linguistic information.

These techniques remain relevant
for inspectable NLP workflows,
even as modern language models provide
additional approaches to language understanding.

## Documentation Index

- **Home** - this landing page
- [**Project Instructions**](project-instructions.md)
- [**Glossary**](glossary.md)
- [**NLP Evolution**](nlp-evolution.md)

## Project Links

- [GitHub Repository](https://github.com/BJean-0905/nlp-06-nlp-pipeline)
- [Example Pipeline](https://github.com/BJean-0905/nlp-06-nlp-pipeline/blob/main/src/nlp/pipeline_web_html.py)
- [Example Configuration](https://github.com/BJean-0905/nlp-06-nlp-pipeline/blob/main/src/nlp/config.py)
- [Transform Stage](https://github.com/BJean-0905/nlp-06-nlp-pipeline/blob/main/src/nlp/stage03_transform.py)
- [Analyze Stage](https://github.com/BJean-0905/nlp-06-nlp-pipeline/blob/main/src/nlp/stage04_analyze.py)

## Project Resources

- [Project Instructions](project-instructions.md)
- [NLP Evolution](nlp-evolution.md)
- [Professional Python Guide](https://denisecase.github.io/pro-analytics-02/)
- [Professional Python Project Explainer](https://pup-pack.github.io/professional-python-project-explainer/)
