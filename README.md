# 📑 IMDb Movie Review Sentiment Classifier
### Developed by: Tonia M. Ethuakhor | 📅 Date: March 2026

---

## 📝 Executive Summary
This project implements a robust machine learning pipeline to classify movie reviews as positive or negative. By leveraging Natural Language Processing (NLP) and Deep Learning, the system identifies human sentiment within large-scale text data with high precision.

## 🎯 Project Overview & Objective
The primary goal is to build a binary classifier for the IMDb dataset, which consists of 50,000 highly polar movie reviews. The objective is to automate sentiment detection, allowing for the rapid analysis of audience reception at scale.

## 📂 Data Source & Model Attribution
The primary data source for this project is the IMDb Movie Reviews Dataset, a global benchmark for sentiment analysis tasks.
*   **Dataset Link:** [IMDb Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)

## 💡 Rationale & Model Selection
A **Dense Neural Network (Multilayer Perceptron)** was selected for its ability to map non-linear relationships in high-dimensional text data. Combined with **TF-IDF vectorisation**, this architecture provides a sophisticated balance between computational efficiency and predictive accuracy, making it an ideal baseline sentiment classifier.

## 🛠️ Tools & Frameworks
*   **Data Handling**: `Pandas` for structured data manipulation.
*   **NLP & Preprocessing**: `NLTK` and `Scikit-learn` for text cleaning and vectorisation.
*   **Deep Learning**: `TensorFlow/Keras` for neural network architecture.
*   **Visualisation**: `Matplotlib` and `Seaborn` for performance monitoring and data exploration.

## 📊 How Success is Measured
Success is measured by how accurately the model identifies positive and negative reviews. The goal is for the model to work reliably on new data it has not seen before. Its performance is checked using a Classification Report (which shows its overall "score") and a Confusion Matrix (a chart that shows exactly where the model was correct and where it made mistakes).

## 🏆 Key Technical Achievements
*   **Advanced Text Cleaning**: Implemented a regex-based pipeline to strip HTML artefacts, special characters, and stop words.
*   **Feature Extraction**: Utilised **TF-IDF** to extract the 5,000 most significant terms from the corpus.
*   **Automated Training Control**: Integrated **Early Stopping** to terminate training at the peak of generalisation, preventing computational waste and overfitting.
*   **Model Persistence**: Successfully implemented a dual-save system using `.keras` for the model and `pickle` for the vectoriser.

## 📊 **Performance Evaluation**
The model's success was quantified using Binary Accuracy and Validation Loss. The architecture achieved a final validation accuracy of 88.67%, demonstrating a high degree of reliability in distinguishing between positive and negative sentiments.


## 🧩 **Technical Challenges & Solutions**
*   **Overfitting Management**: Initial training showed the model memorising training data too perfectly. This was successfully mitigated by adding Dropout layers and Early Stopping, which terminated training at the peak of generalisation (Epoch 1).

*   **High Dimensionality**: Converting text to numbers created a matrix of 250 million data points. This was managed by limiting the TF-IDF feature space to the top 5,000 most meaningful words to balance accuracy and speed.

*   **Reproducibility Variance:** While global seeds were implemented, minor variations in final accuracy (e.g., 88.3% vs 88.5%) were observed. This is a known characteristic of deep learning frameworks where non-deterministic GPU operations prioritize processing speed over perfect mathematical reproducibility.


## 📖 **Glossary**
*   **Neural Network**: A type of AI model designed to find complex patterns in data, similar to how the human brain processes information.
  
*   **TF-IDF**: A numerical weight reflecting how important a word is to a specific document compared to the entire dataset.
  
*   **Overfitting**: When a model "memorises" the training data too perfectly, causing it to perform poorly on new, unseen reviews.
  
*   **Early Stopping**: A safety technique that halts training as soon as the model stops improving, ensuring it stays at its peak performance.

*   **Dropout**: A method used during training to prevent the model from becoming too reliant on specific words, forcing it to learn more general patterns.
  
*   **Binary Accuracy**: A metric that shows the percentage of correct guesses the model made (e.g., an accuracy of 88% means it was right 88 times out of 100).

*   **Validation Loss**: A "penalty score" that tells us how far off the model's predictions were on new data; the lower this score, the better the model is performing.

*   **Sigmoid**: The final mathematical function in our model that outputs a score between 0 and 1 to decide if a review is positive or negative.

*   **Word Embeddings (e.g., Word2Vec, GloVe)**: An advanced technique that allows a model to understand the relationship between words based on their meaning, rather than just their spelling.

*   **Sequential Models (e.g., LSTMs, Transformers)**: Sophisticated architectures that process text in its original order, allowing the system to grasp how the meaning of a sentence changes based on word placement.

## 🚀 **Summary & Next Steps**
The current model achieved a validation accuracy of **88.67%**, providing a strong foundation for sentiment classification and demonstrating a high degree of reliability in identifying human emotion within text. Future development will focus on the following advancements:

1.  **Semantic Relationship Mapping (Word Embeddings)**: Transitioning from weighted word counts to sophisticated tools such as Word2Vec or GloVe. This upgrade allows the model to understand that different words (such as "excellent" and "brilliant") share similar meanings, leading to a much deeper and more human-like understanding of reviews.

2.  **Contextual Sequence Processing (Sequential Models)**: Implementing advanced architectures like LSTMs or Transformers. Unlike the current system, which processes words as a collection, these sequence-aware models read reviews in their original order. This allows the system to grasp how the meaning of a sentence changes based on word placement, significantly improving accuracy.

3.  **Ensuring Strict Reproducibility**: Adding specific "lock" commands to the code to ensure the model produces the exact same percentage every time it is run. While modern computers often take tiny "short-cuts" to work faster, which can cause small changes in results (like 88.3% vs 88.67%), locking the system ensures total consistency, which is vital for high-stakes industries like healthcare or finance.