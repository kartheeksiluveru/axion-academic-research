# Academic Paper Evaluation Standard

This is an assistant-authored working standard for the library. It extends the source PDF's discovery map with a repeatable method for recording papers. It is not presented as content from the PDF.

## Paper record template

Create one Markdown file per paper, preferably under `PAPERS/<primary-category>/<year>-<short-title>.md`.

```markdown
# Paper title

## Bibliographic record
- Authors:
- Year:
- Original source / publisher:
- Publication type: peer-reviewed / working paper / preprint / institutional report / other
- Version:
- DOI:
- Canonical landing page:
- Open-access full-text URL:
- Licence / reuse terms:
- Date accessed:

## Axion classification
- Primary category:
- Primary subfield:
- Secondary categories/subfields:
- Why this classification fits:

## Research question
- Problem being investigated:
- Hypothesis or research objective:

## Methodology
- Mathematical/statistical methods:
- Model specification:
- Variables and definitions:
- Data source and sample:
- Time period / frequency:
- Assumptions:

## Findings
- Main results:
- Reported effect sizes / metrics:
- Conditions under which results hold:

## Limitations and risks
- Authors' stated limitations:
- Data limitations:
- Identification / causal limitations:
- Potential biases:
- Generalisability:

## Validation
- Replication or external validation:
- Out-of-sample testing:
- Robustness checks:
- Reproducibility resources / code:

## Axion assessment
- What mathematical concept can be learned:
- Potential relevance to market observation:
- What must not be inferred:
- Follow-up papers or competing methods:

## Review status
- Extraction status:
- Human verification status:
- Reviewer notes:
```

## Evaluation principles

1. **Source fidelity:** Separate what the authors report from the library curator's interpretation.
2. **Publication status:** Do not label a preprint as peer-reviewed unless independently verified.
3. **Method before conclusion:** Record the model, assumptions, data and validation before adopting a reported result.
4. **Association is not causation:** A predictive relationship does not by itself establish a causal mechanism.
5. **Out-of-sample discipline:** Distinguish in-sample fit from genuine forecasting performance.
6. **Bias checks:** Look for look-ahead bias, survivorship bias, data snooping, multiple testing and selection effects where relevant.
7. **Reproducibility:** Record code, data availability and implementation details; do not assume results are reproducible merely because a paper is public.
8. **Uncertainty:** Preserve confidence intervals, error measures and uncertainty statements rather than reducing findings to a single claim.
9. **Conflicting evidence:** Keep competing findings and alternative methods. Do not erase disagreement to create artificial consensus.
10. **Copyright and licensing:** Prefer links and original-source references. Store full texts only when the licence or permission allows redistribution.

## Review states

- `discovered` — candidate found, not yet checked.
- `metadata_verified` — bibliographic details checked at the original source.
- `abstract_reviewed` — abstract and scope checked.
- `full_text_reviewed` — full paper examined.
- `analysed` — structured method, findings and limitations recorded.
- `replication_checked` — independent reproduction or validation attempted.

Do not mark a paper as analysed based only on search snippets or an abstract.
