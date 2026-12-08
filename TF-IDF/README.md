# TF-IDF (Term Frequency – Inverse Document Frequency)

## Project Description
This project demonstrates the implementation of TF-IDF (Term Frequency–Inverse Document Frequency) using Python and the Scikit-learn library.

TF-IDF is a text processing technique used in Natural Language Processing (NLP) to identify the importance of words in a collection of documents. It converts text documents into numerical vectors based on the importance of each word.

## Objective
- To understand the concept of TF-IDF.
- To convert text documents into numerical vectors.
- To identify important words in a collection of documents.
- To understand vocabulary generation and TF-IDF matrix representation.

## Technologies Used
- Python
- Google Colab / Jupyter Notebook
- NumPy
- Scikit-learn

## Libraries Used
```python
pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu
```

## Implementation Steps
1. Install the required Python libraries.
2. Import TfidfVectorizer from Scikit-learn.
3. Create a collection of sample text documents.
4. Initialize the TF-IDF Vectorizer.
5. Convert the documents into TF-IDF numerical vectors.
6. Display the vocabulary generated from the documents.
7. Display the TF-IDF matrix.
8. Print individual document vectors.

## Sample Documents
- Machine learning is a branch of artificial intelligence.
- Deep learning uses neural networks.
- Artificial intelligence includes machine learning.
- Python is used for machine learning.
- Neural networks are useful in deep learning.

## Output
The program displays:
- Vocabulary of all documents.
- TF-IDF Matrix.
- Individual document vectors.

## Applications
- Search Engines
- Information Retrieval
- Text Classification
- Document Similarity
- Natural Language Processing (NLP)

## Conclusion
This project successfully demonstrates TF-IDF implementation using Python and Scikit-learn. It converts text documents into numerical vectors and identifies the importance of words in different documents. TF-IDF is useful in text analysis and information retrieval applications.
