# Sources: Biomedical Retrieval

Collection date: 2026-10-28

Covers plan topics: biomedical literature and trial records as source material, document parsing,
chunking and metadata, lexical and embedding retrieval, hybrid retrieval, reranking, citations and
evidence excerpts, and abstention when evidence is insufficient.

---

## Sources

### 1. PubMed — Help

- **URL:** https://pubmed.ncbi.nlm.nih.gov/help/
- **Type:** official docs
- **Summary:** PubMed is the U.S. National Library of Medicine's free search interface for
  biomedical literature, indexing citations and abstracts from published articles and books.
  Provides Advanced Search, Clinical Queries, the MeSH database, and the Single Citation Matcher.
  Full text links to PubMed Central when available. Programmatic access is available through the
  Citation Matcher API (JSON, max 20 PMIDs, 3 requests/sec limit), E-utilities, and bulk XML
  downloads via FTP. Does not host full text itself.
- **Use in lesson:** Defines PubMed as a primary source corpus; covers programmatic access (FTP,
  E-utilities) relevant to loading documents and metadata in the hands-on activity.

---

### 2. PubMed Central — About

- **URL:** https://pmc.ncbi.nlm.nih.gov/about/intro/
- **Type:** official docs
- **Summary:** PubMed Central (PMC) is NLM's free full-text archive of biomedical and life sciences
  journal literature, with more than 10 million full-text records including peer-reviewed articles,
  author manuscripts, and preprints. All content is freely readable; bulk text-mining retrieval is
  permitted within specific open-access subsets described under PMC Article Datasets. Some articles
  have embargo periods; copyright protection still applies even to open-access articles.
- **Use in lesson:** Covers biomedical literature as source material and open-access bulk download
  for building a document collection; relevant to the hands-on step "loads documents and metadata."

---

### 3. NCBI API Guide

- **URL:** https://www.ncbi.nlm.nih.gov/home/develop/api/
- **Type:** official docs
- **Summary:** Catalogs four NCBI API groups. E-utilities provide HTTP access to all Entrez
  databases (PubMed, PMC, Gene, Protein, Nuccore) for search, linking, and record retrieval.
  Entrez Direct is a command-line wrapper. The BLAST URL API handles similarity search over HTTPS.
  PubChem PUG provides REST/SOAP interfaces for chemical data, structure search, and standardization.
  PMC APIs include an Open Access web service and an ID converter that maps PMCIDs, PMIDs,
  manuscript IDs, and DOIs.
- **Use in lesson:** Supports "document parsing" by showing how to programmatically download
  biomedical records; the PMC ID converter is useful for building citation metadata.

---

### 4. Sentence Transformers — Pretrained Models

- **URL:** https://www.sbert.net/docs/sentence_transformer/pretrained_models.html
- **Type:** official docs
- **Summary:** Catalogs pretrained Sentence Transformer models for semantic search and similarity.
  Multi-QA models (trained on 215 M question-answer pairs) and MSMARCO passage models (trained on
  Bing queries) are highlighted for search tasks. The library returns dense vector embeddings via
  `encode_query` / `encode_document`; `model.similarity` produces cosine scores. Quality-to-speed
  trade-offs are reported: multi-qa-MiniLM-L6 handles ~18,000 queries/sec on GPU; MPNet handles
  ~4,000.
- **Use in lesson:** Covers "embedding retrieval"; provides the practical library and pretrained
  models learners use to build the dense retrieval index in the hands-on activity.

---

### 5. Sentence Transformers — Overview

- **URL:** https://www.sbert.net/
- **Type:** official docs
- **Summary:** Describes Sentence Transformers (SBERT) as the "go-to Python module" for embedding
  and reranking models. Core use cases are semantic search, semantic textual similarity, and
  paraphrase mining. The library supports cross-encoder reranking models alongside bi-encoder
  embedding models. An example shows a Mars query ranking a sentence about Mars' reddish soil
  highest without any keyword overlap, demonstrating semantic rather than lexical matching.
- **Use in lesson:** Introduces the concept of semantic vs. lexical retrieval; covers reranking
  with cross-encoders, directly relevant to the "reranking" sub-topic.

---

### 6. BiomedBERT (PubMedBERT) — Model Card

- **URL:** https://huggingface.co/microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract-fulltext
- **Type:** official docs (model card)
- **Summary:** BiomedBERT was pretrained from scratch on PubMed abstracts and PubMed Central
  full-text articles (not general-domain text). Previously called PubMedBERT (abstracts + full
  text). Reaches state-of-the-art results on the Biomedical Language Understanding and Reasoning
  Benchmark (BLURB). Released under the MIT license.
- **Use in lesson:** Supports "embedding retrieval" with a biomedical-domain model; relevant when
  choosing a domain-specific embedding model for the retrieval index. The MIT license means it can
  be used in the course's open-access document collection.

---

### 7. Azure AI Search — Hybrid Search Overview

- **URL:** https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview
- **Type:** guide (vendor documentation)
- **Summary:** Explains hybrid search as a single query request combining BM25-based full-text
  search and HNSW/eKNN vector search, with Reciprocal Rank Fusion (RRF) merging the two result
  lists. BM25 is recommended for exact matches (product codes, specialized jargon, dates, names);
  vector search for conceptually similar queries. The article notes that "benchmark testing on
  real-world and benchmark datasets indicates that hybrid retrieval with semantic ranker offers
  significant benefits in search relevance." Includes a structured JSON query example.
- **Use in lesson:** Directly covers "hybrid retrieval"; explains BM25 + dense embedding
  combination and RRF merging—the two conceptual building blocks of the hands-on retrieval index.

---

### 8. Dense Passage Retrieval (DPR)

- **URL:** https://arxiv.org/abs/2004.04906
- **Type:** paper
- **Summary:** Introduces Dense Passage Retrieval, a dual-encoder neural retrieval method trained
  on question-answer pairs. DPR beats strong Lucene-BM25 baselines by 9–19 percentage points
  (absolute) in top-20 retrieval accuracy on several open-domain QA datasets. The dual-encoder
  encodes questions and passages separately, so passage embeddings can be precomputed for
  efficient retrieval. Plugged into an end-to-end QA system, DPR sets state-of-the-art results
  across multiple benchmarks.
- **Use in lesson:** Covers "embedding retrieval" with a canonical academic source; provides the
  conceptual comparison between lexical (BM25) and dense retrieval methods.

---

### 9. BEIR Benchmark

- **URL:** https://arxiv.org/abs/2104.08663
- **Type:** paper
- **Summary:** BEIR is a heterogeneous zero-shot IR benchmark covering 18 public datasets across
  varied retrieval tasks and domains. Ten systems are evaluated: lexical, sparse, dense, late-
  interaction, and re-ranking models. BM25 is confirmed as a strong baseline. Re-ranking and
  late-interaction models perform best on average but at high computational cost. Dense models
  are faster but less generalizable, highlighting a retrieval quality vs. compute trade-off.
- **Use in lesson:** Supports the comparison of lexical, dense, and hybrid/reranking retrieval
  methods; provides empirical grounding for "reranking" and the BM25 + dense hybrid design.

---

### 10. RAG Cookbook — Zephyr + LangChain

- **URL:** https://huggingface.co/learn/cookbook/en/rag_zephyr_langchain
- **Type:** guide
- **Summary:** End-to-end RAG notebook over GitHub issues. Documents are split into 512-character
  chunks with 30-character overlap; each chunk is embedded with BAAI/bge-base-en-v1.5 and stored
  in a FAISS vector database. A query retrieves the four most similar chunks by cosine similarity.
  A quantized Zephyr-7b-beta model then answers the question with those chunks as context. The
  page demonstrates concretely that context-augmented answers outperform no-context answers.
- **Use in lesson:** Provides a concrete, runnable example of the chunking → embedding → retrieval
  pipeline; directly supports the hands-on steps "loads documents and metadata" and "builds a
  retrieval index."

---

### 11. NCBI BioNLP Research Group

- **URL:** https://www.ncbi.nlm.nih.gov/research/bionlp/
- **Type:** official docs
- **Summary:** Describes the NLM BioNLP group's tools, which include PubTator (automated concept
  annotation of PubMed articles), TaggerOne (biomedical entity recognition), DNorm (entity
  normalization), LitSense (sentence-level literature search), MedCPT (biomedical text embedding
  models), and TrialGPT (patient-to-trial matching). ChestX-ray14 is the main public dataset.
  Tools are open-access via API or download.
- **Use in lesson:** Covers document parsing (PubTator), entity-level chunking strategies, and
  domain-specific embeddings (MedCPT) relevant to building biomedical retrieval pipelines.

---

## Topic map

| Plan topic | Source(s) |
|---|---|
| Biomedical literature as source material | Sources 1, 2 (PubMed, PMC) |
| Trial records | Source 1 (ClinicalTrials.gov note — see Gaps) |
| Document parsing | Sources 3, 11 (NCBI APIs, BioNLP tools) |
| Chunking and metadata | Source 10 (RAG Cookbook — 512-char chunks, overlap) |
| Lexical retrieval (BM25) | Sources 7, 8, 9 (Azure hybrid search, DPR, BEIR) |
| Embedding retrieval | Sources 4, 5, 6, 8 (SBERT, BiomedBERT, DPR) |
| Hybrid retrieval | Sources 7, 9 (Azure hybrid search, BEIR) |
| Reranking | Sources 5, 9 (SBERT cross-encoders, BEIR) |
| Citations and evidence excerpts | Sources 1, 3 (PubMed PMIDs, NCBI ID converter) |
| Abstention when evidence insufficient | See Gaps |
| Hands-on: load documents and metadata | Sources 1, 2, 3 (PubMed, PMC, NCBI APIs) |
| Hands-on: build retrieval index | Sources 4, 5, 7, 10 (SBERT, Azure hybrid, RAG Cookbook) |
| Hands-on: retrieve evidence | Sources 5, 7 (SBERT, Azure hybrid search) |

## Gaps

- **ClinicalTrials.gov API:** Multiple URLs attempted for the ClinicalTrials.gov data API
  (clinicaltrials.gov/data-api/api, /api/oas/v3, /api/query/full_studies) all returned 404 or
  empty navigation pages during collection. The legacy API endpoint is documented at
  https://classic.clinicaltrials.gov/api/gui but was not successfully fetched. Instructors should
  verify the current API endpoint at https://clinicaltrials.gov/data-api/about-api and add a
  verified source before this cluster is used.
- **Abstention when evidence is insufficient:** No peer-reviewed paper with a reliable arxiv ID
  and accessible abstract specifically covering retrieval-grounded abstention in biomedical
  contexts was found. The RGB Benchmark (source in Cluster 3) partially covers negative rejection
  (refusing unanswerable queries) but reports it as a weakness, not a solution. An abstention-
  specific source should be added; a candidate is the Iyer et al. (2023) "Towards Reliable
  Misinformation Mitigation" line of work or a similar paper.
- **BM25 algorithm documentation:** No standalone verified source explaining the BM25 probabilistic
  ranking function was found. The Azure hybrid search article (Source 7) and BEIR (Source 9)
  both reference BM25 as a baseline but do not explain the formula. Consider adding the
  Elasticsearch BM25 documentation (https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-similarity.html)
  once verified, or a textbook reference.
- **Document parsing for PDF/XML biomedical texts:** No source was found covering practical PDF
  parsing (e.g., with PyMuPDF, pdfplumber) or JATS XML parsing for PMC articles. Consider adding
  the PyMuPDF or pypdf documentation.
