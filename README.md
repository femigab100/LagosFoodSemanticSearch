# Lagos Bowl Kitchen — Semantic Search Engine

A simple semantic search engine built for a fictional Nigerian food vendor, **Lagos Bowl Kitchen**, using Word2Vec, ChromaDB and Python.

The project explores how businesses can understand customer questions expressed in different ways by comparing semantic search with traditional keyword-based search.

## Project Overview

Traditional keyword search relies on matching words in a customer's question with words contained in stored documents. However, customers do not always use the exact words found in a business's FAQs.

For example:

- FAQ: *if your delivery is delayed or your rider has not arrived please call our support line*
- Customer question: *the courier is running behind schedule*

A basic keyword search may struggle to connect these two statements because they use different expressions.

Semantic search addresses this limitation by representing text as numerical vectors (embeddings) and retrieving documents based on their similarity in meaning.

This project implements a small semantic search engine that retrieves relevant answers from a food vendor's FAQ collection and compares its performance with a simple keyword search system.

## Business Scenario

**Business:** Lagos Bowl Kitchen

**Industry:** Food and Restaurant Services

**Location:** Lagos, Nigeria

Lagos Bowl Kitchen is a fictional food business created for this project. The search engine is designed to help customers find answers to common questions about its meals, ordering process, delivery, payments, pickups and customer complaints.

The dataset consists of ten FAQs and eight additional background sentences containing alternative everyday expressions.

## Project Objectives

The main objectives are to:

1. Create a dataset containing ten frequently asked questions.
2. Develop eight background sentences to introduce alternative everyday expressions.
3. Train a Word2Vec model using both the FAQs and background sentences.
4. Convert FAQ text into numerical sentence embeddings.
5. Store the FAQ embeddings in a ChromaDB collection using cosine distance.
6. Implement semantic search to retrieve relevant FAQs.
7. Build a basic keyword search system for comparison.
8. Evaluate both approaches using four customer questions.
9. Implement a similarity-distance threshold to handle uncertain queries.

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Gensim | Training the Word2Vec model |
| ChromaDB | Storing and retrieving vector embeddings |
| NumPy | Numerical operations and vector calculations |
| Pandas | Organising and displaying search results |
| Jupyter Notebook | Development and experimentation |

## Project Workflow

The project follows this pipeline:

**FAQ Dataset + Background Sentences → Word2Vec Training → Sentence Embeddings → ChromaDB → Semantic Search → Result Comparison**

### 1. Dataset Creation

Two datasets were created.

**FAQ dataset**

Contains ten records, each with:

- `id`: Unique FAQ identifier.
- `category`: FAQ category.
- `text`: The actual FAQ information.

The categories cover:

- Menu
- Prices
- Ordering
- Delivery
- Late delivery
- Payment
- Pickup
- Cancellation
- Customization
- Complaints

**Background sentences**

Eight additional sentences introduce alternative expressions that customers might use when asking questions.

Examples include:

- Courier and dispatch rider.
- Running behind schedule.
- Swing by and grab.
- Banking application and mobile app.

These sentences help the Word2Vec model learn relationships between different expressions.

All dataset text is written in lowercase without punctuation, following the project requirements.

### 2. Word2Vec Model Training

The Gensim Word2Vec algorithm is trained on the combined FAQ and background sentence datasets.

The model configuration includes:

| Parameter | Value |
|---|---:|
| Vector size | 25 |
| Window | 5 |
| Minimum word count | 1 |
| Workers | 1 |
| Architecture | skip-gram |
| Epochs | 400 |
| Random seed | 42 |

The model learns vector representations of words based on their surrounding words.

### 3. Sentence Embeddings

Word2Vec produces vectors for individual words rather than complete sentences.

To obtain a sentence embedding, the project calculates the average of all known word vectors in a sentence.

Conceptually:

`Sentence Vector = Average of Word Vectors`

This creates a 25-dimensional vector for each FAQ.

The same function is used to convert customer questions into vectors before searching.

### 4. ChromaDB Vector Storage

ChromaDB is used to store the FAQ embeddings and retrieve similar documents.

The collection is named:

`lagos_bowl_faqs`

It uses cosine distance to measure the similarity between customer questions and stored FAQ embeddings.

Only the ten FAQs are stored in ChromaDB. The background sentences are used exclusively for training the Word2Vec model.

The collection is created using an in-memory ChromaDB client, making it suitable for this introductory experiment.

### 5. Semantic Search

When a customer submits a question:

1. The question is tokenized.
2. The trained Word2Vec model converts its known words into vectors.
3. The word vectors are averaged to create a sentence embedding.
4. The embedding is submitted to ChromaDB.
5. ChromaDB retrieves the three nearest FAQ matches.
6. The results are ranked according to cosine distance.

A smaller cosine distance indicates a closer match.

### 6. Keyword Search

A basic keyword search function is implemented independently.

It:

1. Tokenizes the customer's question.
2. Removes common stop words.
3. Compares the remaining words against each FAQ.
4. Counts the number of shared meaningful words.
5. Returns the FAQs with the highest overlap.

If no meaningful words overlap, the system returns no match.

This provides a baseline against which semantic search can be evaluated.

## Testing and Evaluation

Four customer questions are used to compare the two search approaches.

| Customer question | Expected FAQ |
|---|---|
| the courier is running behind schedule | Late delivery |
| can you drop lunch at ikeja | Delivery |
| i would rather swing by and grab it | Pickup |
| is transfer from my banking app okay | Payment |

Two questions deliberately use alternative expressions that do not share important words with their expected FAQ:

- The courier is running behind schedule → Late delivery.
- I would rather swing by and grab it → Pickup.

These examples help demonstrate the usefulness of semantic search when customers express similar intentions using different vocabulary.

The notebook generates a comparison table containing:

- Customer question.
- Expected FAQ.
- Semantic top result.
- Semantic distance.
- Keyword top result.
- Which search approach performed better.

It also includes automated assertions to check the dataset counts, embedding dimensions, ChromaDB record count and expected top-one semantic retrieval results.

The four sample semantic retrieval tests are expected to return their correct FAQ records. This is a small demonstration dataset, not a comprehensive performance benchmark.

## Handling Uncertain Queries

The project includes a simple distance threshold:

`MAX_COSINE_DISTANCE = 0.45`

If the nearest FAQ has a cosine distance greater than 0.45, the engine returns:

> I'm not sure, please contact support

The threshold is a provisional value selected for this small demonstration. It should be validated and adjusted using a larger collection of labelled customer questions before practical deployment.

The system also handles questions containing no recognised vocabulary by avoiding an all-zero vector search.

## Installation and Setup

### Requirements

You need:

- Python installed.
- Jupyter Notebook or Google Colab.
- An internet connection for the initial package installation.

### 1. Clone the repository

```bash
git clone <https://github.com/femigab100/LagosFoodSemanticSearch.git>
```

Navigate into the project directory:

```bash
cd <Semantic_search>
```

### 2. Install dependencies

Run the following command in a Jupyter Notebook cell:

```python
%pip install -q gensim chromadb numpy pandas
```

Alternatively, use a terminal:

```bash
pip install gensim chromadb numpy pandas
```

### 3. Open the notebook

Open:

`lagos_food_vendor_semantic_search.ipynb`

You can use Google Colab or a local Jupyter environment.

### 4. Execute the notebook

Run all cells sequentially, starting from the installation and import section.

The notebook will:

- Create the FAQ dataset.
- Train the Word2Vec model.
- Generate sentence embeddings.
- Create the ChromaDB collection.
- Store the FAQ records.
- Execute semantic and keyword searches.
- Display the comparison results.
- Run automated checks.

## Project Structure

```text
Semantic_search/
│
├── Lagos_food_kitchen_semantic.ipynb
│
└── README.md
```

## Key Concepts Demonstrated

This project provides practical exposure to the following foundational AI concepts:

- Natural Language Processing (NLP).
- Word embeddings.
- Word2Vec.
- Sentence embeddings.
- Vector databases.
- Cosine distance and similarity.
- Semantic search.
- Keyword-based information retrieval.
- Similarity-based ranking.
- Basic retrieval evaluation.
- Uncertainty handling in search systems.

## Limitations

Although the project demonstrates the fundamental principles of semantic search, it has some limitations:

1. **Small training dataset:** The Word2Vec model is trained on only 18 sentences, limiting its vocabulary and ability to understand broader language patterns.
2. **Simple sentence representation:** Averaging word vectors does not preserve word order or fully capture contextual meaning.
3. **Limited evaluation:** Four test questions are insufficient to establish general search accuracy.
4. **In-memory vector storage:** The ChromaDB collection is not configured for persistent storage between notebook sessions.
5. **Fixed similarity threshold:** The 0.45 threshold requires further validation using a larger labelled dataset.

These limitations make the project an educational demonstration rather than a production-ready customer support system.

## Possible Improvements

Future improvements could include:

- Expanding the FAQ dataset with more realistic customer questions.
- Training on a larger and more diverse text corpus.
- Using pretrained sentence-transformer models for better contextual embeddings.
- Introducing persistent ChromaDB storage.
- Testing with a larger collection of labelled customer queries.
- Evaluating retrieval performance using metrics such as Precision@K and Recall@K.
- Connecting the search engine to a FastAPI backend.
- Developing a simple customer-facing interface.
- Integrating the retrieval system with a Large Language Model to generate grounded customer support responses.

## Conclusion

This project demonstrates how semantic search can improve information retrieval by understanding relationships between words rather than relying exclusively on exact keyword matches.

By combining Word2Vec, sentence embeddings and ChromaDB, the system can retrieve relevant FAQ information even when customers use different expressions from those contained in the original documents.

The comparison with keyword search highlights the strengths and limitations of both approaches and provides a practical foundation for understanding vector databases and Retrieval-Augmented Generation (RAG).

---

**Project Category:** Foundational AI / Natural Language Processing

**Tools:** Python, Gensim, ChromaDB, NumPy and Pandas

**Project Type:** Educational Implementation

**Business Dataset:** Fictional Lagos Food Vendor