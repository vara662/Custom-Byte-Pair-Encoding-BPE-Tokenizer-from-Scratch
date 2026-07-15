Overview

This repository presents a custom implementation of the Byte Pair Encoding (BPE) tokenizer developed entirely from scratch in Python. The project demonstrates the complete workflow of the BPE algorithm, from corpus preprocessing and vocabulary construction to iterative pair merging, subword vocabulary generation, and token encoding/decoding. It is designed as an educational resource to help understand one of the most widely used tokenization techniques in modern Natural Language Processing (NLP) and Large Language Models (LLMs).

Unlike production-ready tokenization libraries, this implementation focuses on the core algorithmic concepts, providing a transparent and easy-to-follow implementation suitable for learning, experimentation, and academic projects.

Features
Custom Byte Pair Encoding (BPE) implementation without external NLP libraries.
Reads and preprocesses text from a corpus.txt file.
Converts words into character-level representations with end-of-word markers.
Calculates adjacent symbol pair frequencies.
Performs iterative merge operations based on pair frequencies.
Automatically builds the final subword vocabulary.
Implements both BPE Encoder and Decoder.
Demonstrates tokenization using sample input words.
Clean, modular, and well-documented Python code.
Project Structure
Custom-Byte-Pair-Encoding/
│── bpe_tokenizer.py
│── corpus.txt
└── README.md
Technologies Used
Python 3.x
NumPy
Collections (defaultdict)
Installation

Clone the repository:

git clone https://github.com/your-username/Custom-Byte-Pair-Encoding.git

Navigate to the project directory:

cd Custom-Byte-Pair-Encoding

Install the required dependency:

pip install numpy
Dataset

The tokenizer learns merge rules from a simple text corpus stored in corpus.txt.

Example:

low
lowest
new
newer
newest
wide
wider
widest
Usage

Run the tokenizer using:

python bpe_tokenizer.py

The program performs the following operations:

Reads and preprocesses the corpus.
Builds the initial vocabulary.
Computes adjacent symbol pair frequencies.
Performs iterative BPE merge operations.
Generates the final vocabulary.
Stores learned merge rules.
Encodes a sample word.
Decodes the generated tokens back into the original word.
Sample Output
========== Initial Vocabulary ==========

l o w </w> : 1
l o w e s t </w> : 1
n e w </w> : 1
...

Merge 1
Best Pair : ('l', 'o')
Frequency : 2

Merge 2
Best Pair : ('lo', 'w')
Frequency : 2

...

========== Final Vocabulary ==========

Vocabulary Size : 15

Test Word : newest
Encoded : ['new', 'est</w>']
Decoded : newest

========== Program Completed ==========
Learning Outcomes

This project provides practical understanding of:

Byte Pair Encoding (BPE) algorithm
Subword tokenization techniques
Vocabulary construction
Frequency-based token merging
Text preprocessing
Token encoding and decoding
Tokenization methods used in Transformer-based language models
Future Enhancements
Support sentence and paragraph tokenization.
Train on larger datasets.
Export and reuse learned merge rules.
Visualize merge operations.
Add configurable merge iterations.
Compare BPE with WordPiece and SentencePiece tokenizers.
Applications

This implementation can serve as a foundation for:

Natural Language Processing (NLP)
Large Language Models (LLMs)
Text preprocessing pipelines
Educational demonstrations
Tokenizer research and experimentation
License

This project is developed for educational and academic purposes. It may be freely used, modified, and extended with appropriate attribution.
