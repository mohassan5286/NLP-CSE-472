# NLP-CSE-472

This Repo Contains The Assignments Taken in the CSE-472 NLP Course.

---

## Assignment 1: Ngram Emotion Classifier

This assignment explores statistical language modeling and foundational text classification algorithms using from-scratch implementations.

* **Language Modeling:** We constructed a baseline unigram model and extended it to an N-gram model with Laplace smoothing to handle unseen sequences. The model was trained on the Gutenberg Corpus to calculate generative probabilities and was evaluated using perplexity metrics.


* **Emotion Classification:** We built Naïve Bayes and Logistic Regression classifiers from scratch to predict six distinct emotion classes. Sentences were converted into sparse binary vectors based on bi-gram features, and models were optimized via stochastic gradient descent and cross-entropy loss before being compared against standard scikit-learn baselines.



---

## Assignment 2: Named Entity Recognition

This project focuses on representation learning and sequence tagging for extracting structured entities from text.

* **Word2Vec Embeddings:** We implemented the Skip-Gram with Negative Sampling (SGNS) architecture from scratch to train continuous word representations on the CoNLL-2003 corpus. This involved defining custom loss and gradient functions and optimizing the implementation to support saving and loading for multi-session training.


* **Sequence Tagging:** We developed two sequence tagging approaches to predict nine distinct NER classes. We built a Feed Forward Neural Network utilizing our custom word embeddings as inputs, and we implemented a Hidden Markov Model computing transition and emission probabilities paired with the Viterbi decoding algorithm to extract optimal sequence paths.



---

## Assignment 3: French-to-English NMT

This assignment tackles neural machine translation by comparing standard recurrent networks against the modern Transformer architecture using parallel text datasets and BPE tokenization.

* **Transformer Architecture:** We built a custom encoder-decoder Transformer model equipped with learned positional embeddings and a scaled dot-product multi-head attention mechanism. Causal masking was implemented in the decoder to prevent future-token leakage, and the network successfully computed next-token output probabilities sequentially.


* **Recurrent Networks & Attention:** We constructed a sequence-to-sequence pipeline featuring a Bidirectional LSTM encoder and a Unidirectional LSTM decoder. This setup incorporated an Additive Attention mechanism that employed a feed-forward network to dynamically compute alignment scores and extract context vectors across the input sequence.



---

## Assignment 4: Code Generation and Guarding

This project evaluates the trade-offs of aligning Large Language Models by comparing three distinct post-training pipelines to balance functional coding capability with behavioral safety constraints.

* **Full Fine-Tuning (FFT):** We established a baseline by implementing a traditional Full Fine-Tuning approach using an adapted RoBERTa model with an attached Language Modeling head.


* **Skill Acquisition (SFT):** We enabled a Qwen 1.5B model to generate functional Python code by applying Parameter-Efficient Fine-Tuning (PEFT). Utilizing a 4-bit Q-LoRA configuration, we performed supervised fine-tuning where the training loss was strictly computed on the generated model completions.


* **Behavioral Guarding (DPO):** To correct the dangerous compliance learned during SFT, we implemented Direct Preference Optimization (DPO). By experimenting with preference loss parameters ($\beta$), we trained the model to enforce behavioral alignment and refuse unsafe requests.
