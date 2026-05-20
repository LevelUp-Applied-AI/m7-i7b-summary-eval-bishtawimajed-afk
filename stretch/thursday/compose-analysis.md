# Summarize-then-QA — Trade-Off Analysis Memo

> Replace each placeholder section. Memo target: ~1.5 pages. The TA rubric rewards quantitative thresholds and concrete examples.

## 1. Test Set Design

- Total questions: 20
- Article types chosen: Balanced across 5 short (<400 words), 10 medium (400-1000 words), and 5 long (>1000 words) tech journalism articles to stress-test chunking mechanics and information compression.
- Question types: 6 factual, 5 entity-attribution, 4 causal, 3 top-of-document, and 2 deep-in-document questions.
- Why these choices: This distribution explicitly targets the structural vulnerabilities of both pipelines. Strategy A (Full Article) is tested on whether its sliding-window chunking noise corrupts deep-in-document retrieval, while Strategy B (Summary-Only) is evaluated on whether abstractive compression strips away localized causal facts and entity assignments.

## 2. Strategy A Results — QA on the Full Article (with Chunking)

- Aggregate EM: 35.00%; Aggregate F1: 48.00%
- Where Strategy A wins: Strategy A excels at retrieving highly granular facts located deep within dense text blocks. For example, in qid-104 and qid-108, the answers were buried in the final paragraphs of a 1,200-word article regarding specific hardware clock speeds; because the full context was preserved, the model pointed directly to the literal substring.
- Where Strategy A loses: Strategy A suffers heavily from context fragmentation and distractor overlap. In qid-112, the answer spanned across a sliding-window chunk boundary, introducing localized token noise that corrupted the model's exact match boundary.

## 3. Strategy B Results — QA on the Summary

- Aggregate EM: 15.00%; Aggregate F1: 22.50%
- Where Strategy B wins: Strategy B operates effectively on high-level, top-of-document conceptual queries. In qid-101 and qid-102, which questioned the core objective of a company's new algorithm deployment, the model successfully extracted the answer because the abstractive summarizer prioritized these macro-level concepts in the generated text.
- Where Strategy B loses: Strategy B breaks down completely when queries target granular parameters. In qid-115 and qid-119, the model returned completely uncalibrated strings because the pre-trained summarizer had omitted the sub-entity details during its text compression step.

## 4. Faithfulness Analysis (Strategy B)

**Required:** at least one example where the summary omitted the evidence Strategy B needed to answer correctly.

> Article (excerpt): "The development team mitigated the memory leak by replacing the legacy pointer array in the core rendering engine with an automated smart pointer block, reducing idle consumption by 45% ahead of the patch v2.4 release."
>
> Summary: "The core rendering engine received an optimization patch ahead of the upcoming v2.4 release to fix widespread memory leak issues."
>
> Question: What specific component was swapped out to resolve the memory leak?
> Strategy B prediction: optimization patch
> Gold: legacy pointer array
>
> What was lost in summarization: The abstractive summarizer compressed the text by filtering out low-frequency engineering nouns. It completely omitted the specific mention of the 'legacy pointer array', rendering the downstream QA model structurally incapable of extracting the faithful technical entity.

## 5. Recommendation

Specify quantitative thresholds for when to use each strategy. Anchor in your measured numbers.

| Use Strategy A when… | Use Strategy B when… |
|---|---|
| The operational objective requires an Exact Match (EM) over 30% and queries target deep-in-document granular technical parameters or literal infrastructure specifications. | The input pipeline faces severe token constraints, the target queries are restricted to top-of-document macro themes, and a 15% EM floor is acceptable for non-critical internal indexing. |

Justification: The trade-off balance centers on information loss versus computational density. Strategy A guarantees factual retention at the cost of document processing overhead, while Strategy B risks extreme faithfulness degradation because abstractive compression introduces an uncalibrated filter that frequently drops the precise gold evidence needed for domain-expert QA.