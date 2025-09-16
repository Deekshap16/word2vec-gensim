
Word2Vec Implementation with Gensim

This repository contains an implementation of **Word2Vec** using the **Gensim** library in Python.  
It demonstrates how to train word embeddings on sample text data and explore semantic relationships between words.  

Project Overview
- Implements Word2Vec using Gensim.
- Trains a model on sample text data.
- Demonstrates vector operations (e.g., similarity, most similar words).
- Useful for learning about NLP and word embeddings.

📂 Files
- `42_word2vec_gensim_exercise_solution.ipynb` → Jupyter Notebook with code and explanations.
- `README.md` → Project documentation (this file).

⚙️ Requirements

```bash
pip install gensim numpy matplotlib
````

Or, install everything at once:

```bash
pip install -r requirements.txt
```

*(You can create a `requirements.txt` later with the needed libraries.)*

▶️ How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/word2vec-gensim.git
   cd word2vec-gensim
   ```
2. Open the Jupyter Notebook:

   ```bash
   jupyter notebook 42_word2vec_gensim_exercise_solution.ipynb
   ```
3. Run all cells to train the model and explore results.

📊 Example Output

* Most similar words to a given word.
* Word vector arithmetic (e.g., *king - man + woman ≈ queen*).
* Visualization of word embeddings (optional).

🚀 Future Improvements

* Train on larger text datasets.
* Use different Word2Vec architectures (CBOW & Skip-gram).
* Compare results with other embedding models like **FastText** or **BERT**.

📝 License

This project is open-source and available under the [MIT License](LICENSE).

