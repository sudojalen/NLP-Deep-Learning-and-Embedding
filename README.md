# NLP Project: Fake News Classification via Word Embeddings

## Project Overview

This project focuses on the foundational phase of **Natural Language Processing (NLP)** and **Deep Learning**: converting human language into a format computers can understand. The goal was to build a binary classifier capable of distinguishing between "True" and "Fake" news stories. Following the principle that "data is the new oil," this lab emphasized that the quality of a model's "brain" begins with how effectively it maps the semantic relationships between words.

## The NLP Pipeline

The project explored the transition from manual text processing to automated deep learning frameworks. The focus was on building a 3D data structure (tensors) and training a neural network to learn word meanings through an Embedding layer.



### 1. Data Preprocessing & Tokenization

I moved through several essential steps to prepare the raw news text for the neural network:
* **Tokenization**: Used the Keras `Tokenizer` to break down 1,000 news stories into individual tokens (words) and assigned each a unique integer ID.
* **Stopword Removal**: Interfaced with the NLTK library to filter out high-frequency "noise" words like "the" and "is" that do not contribute to sentiment or factual analysis.
* **Sequence Padding**: Standardized all news stories to a fixed length of 16 words, adding "0" padding to shorter stories to ensure a uniform input shape for the model.

### 2. Neural Network Architecture

Beyond simple frequency counts, I utilized a deep learning architecture to discover hidden patterns in the data:
* **Embedding Layer**: The heart of the model, which learned a 32-dimensional "fingerprint" for every word in the 20,832-word vocabulary.
* **Dense Layers**: Utilized a hidden layer of 16 neurons to find non-linear relationships, ending with a single-neuron output using the **Sigmoid** activation function to deliver a probability score (0 to 1).
* **Optimization**: Compiled the model using the **Adam** optimizer and **Binary Crossentropy** loss, the gold standard for two-category classification problems.



## Key Concepts Learned

* **Semantic Geometry**: Understanding how **Cosine Similarity** measures the angle between word vectors to determine if words like "debt" and "crime" are contextually related in the dataset.
* **Dimensionality**: Learning that as a model trains, it moves words with similar meanings (like "cat" and "dog") physically closer together in its multi-dimensional internal "brain".
* **One-Hot vs. Embeddings**: Identifying that dense embeddings are far more efficient and "intelligent" than one-hot encoding, as they capture relationships rather than just identities.

## Lab Evidence (Screenshots)

| Activity | Technical Goal | Screenshot Placeholder |
| :--- | :--- | :--- |
| **Tokenization** | Converting raw text to unique integer ID sequences. | [Insert Screenshot of image_960684.png] |
| **Model Training** | Watching Loss decrease over 3 Epochs of training. | [Insert Screenshot of image_8c0eb1.png] |
| **Word Similarity** | Calculating Cosine Similarity between 'debt' and 'crime'. | [Insert Screenshot of image_8ba49f.png] |
| **Vector Inspection** | Viewing the 32-dimensional vector for a specific word. | [Insert Screenshot of image_8c0ad6.png] |

## Technical Environment

* **Platform**: Anaconda Navigator / Jupyter Notebook
* **Libraries**: TensorFlow, Keras, NLTK, NumPy, Pandas
* **Dataset**: 1,000 Sampled News Stories (True vs. Fake)

---
*Summary generated as part of the Deep Learning Embedding Assignment, January 2026.*
