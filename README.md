

# Custom Byte Pair Encoding (BPE) Tokenizer

## Overview

This project presents a custom implementation of the **Byte Pair Encoding (BPE)** algorithm developed entirely from scratch using **Python**. The implementation demonstrates how BPE constructs a subword vocabulary by repeatedly identifying and merging the most frequent adjacent symbol pairs within a training corpus. This technique is widely adopted in modern Natural Language Processing (NLP) systems and serves as the foundation for tokenizers used in transformer-based language models.

The project is intended as an educational resource for understanding the internal mechanics of subword tokenization without relying on external NLP libraries.

---

## Project Goals

* Build a Byte Pair Encoding tokenizer from scratch.
* Learn subword units from a training corpus.
* Generate merge rules through frequency-based learning.
* Construct an optimized vocabulary.
* Encode unseen words into meaningful subword tokens.
* Decode generated tokens back into their original form.
* Demonstrate the complete BPE training and tokenization pipeline.

---

## Key Features

* Custom implementation without third-party tokenization libraries
* Corpus loading and preprocessing
* Character-level vocabulary initialization
* End-of-word (`</w>`) token handling
* Word frequency computation
* Adjacent symbol pair extraction
* Frequency-based pair selection
* Iterative merge operations
* Dynamic vocabulary updates
* Merge rule generation
* Subword vocabulary construction
* Token encoding
* Token decoding
* Sample inference on unseen words

---

## Project Structure

```text
Custom-BPE-Tokenizer/
│
├── corpus.txt
├── bpe_tokenizer.py
├── README.md
└── requirements.txt
```

---

## BPE Processing Pipeline

```text
Input Corpus
      │
      ▼
Text Preprocessing
      │
      ▼
Character Tokenization
      │
      ▼
Append </w> Marker
      │
      ▼
Build Initial Vocabulary
      │
      ▼
Calculate Word Frequencies
      │
      ▼
Identify Adjacent Symbol Pairs
      │
      ▼
Compute Pair Frequencies
      │
      ▼
Select Highest Frequency Pair
      │
      ▼
Merge Selected Pair
      │
      ▼
Update Vocabulary
      │
      ▼
Repeat Merge Operations
      │
      ▼
Generate Merge Rules
      │
      ▼
Construct Final Vocabulary
      │
      ▼
Encode Input Words
      │
      ▼
Decode Tokens
```

---

## Technologies Used

* Python 3
* NumPy
* Collections (`defaultdict`)
* Jupyter Notebook

---

## Implementation Workflow

1. Load the training corpus.
2. Normalize and preprocess text.
3. Split each word into character tokens.
4. Append the end-of-word marker.
5. Build the initial vocabulary with frequencies.
6. Extract adjacent token pairs.
7. Calculate pair frequencies.
8. Select the most frequent pair.
9. Merge the selected pair.
10. Update the vocabulary.
11. Repeat until the required number of merges is reached.
12. Store learned merge rules.
13. Create the final subword vocabulary.
14. Encode new input words.
15. Decode generated token sequences.
16. Display the tokenizer results.

---

## Example Training Corpus

```text
low
lowest
new
newer
newest
wide
wider
widest
```

---

## Sample Output

### Initial Vocabulary

```text
l o w </w>
l o w e s t </w>
n e w </w>
n e w e r </w>
w i d e </w>
w i d e r </w>
w i d e s t </w>
```

### Learned Merge Rules

```text
('l', 'o')
('lo', 'w')
('n', 'e')
('ne', 'w')
('e', 's')
('es', 't')
```

### Tokenization Example

**Input**

```text
newest
```

**Encoded**

```text
['new', 'est</w>']
```

**Decoded**

```text
newest
```

---

## Project Outcomes

* Successfully implemented the Byte Pair Encoding algorithm from scratch.
* Learned subword vocabulary using frequency-based merge operations.
* Generated reusable merge rules for tokenization.
* Encoded unseen words into meaningful subword units.
* Reconstructed original words through decoding.
* Demonstrated the complete BPE training and inference workflow.

---

## Applications

* Natural Language Processing (NLP)
* Large Language Models (LLMs)
* Transformer-based Architectures
* Machine Translation
* Text Generation
* Information Retrieval
* Speech Recognition
* Text Compression
* Language Modeling

---

## Future Enhancements

* Train on larger text corpora.
* Save and reload merge rules.
* Support sentence-level tokenization.
* Export learned vocabularies.
* Compare BPE with WordPiece and SentencePiece.
* Add visualization for merge operations.

---

## License

This project is intended for educational, research, and academic purposes. It may be freely modified and extended with appropriate attribution.

