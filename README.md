# 🧠 Next Word Predictor  
A deep learning model that predicts the next word in a sentence using an LSTM-based architecture.

---

## 🚀 Overview  
The **Next Word Predictor** uses an LSTM (Long Short-Term Memory) neural network to learn word patterns from text and predict the most likely next word in a sequence.  
Such models are used in:

- Chatbots  
- Auto-complete systems  
- Writing assistants  
- Text-generation applications  

---

## 🛠️ Technologies Used

- **Python**
- **TensorFlow / Keras**
- **NumPy**
- **Pandas**
- **Tokenizer** (Keras preprocessing)
- **Jupyter Notebook**

---

## 📂 Dataset  
This project uses a small text sample (FAQs or paragraph input) tokenized using Keras.  
You can replace this with any custom dataset (stories, blogs, news articles, etc.)

---

## 📘 How It Works

1. **Data Preprocessing**
   - Clean text  
   - Tokenize sentences  
   - Convert words into sequences of integers  

2. **Model Architecture (LSTM)**
   - Input layer  
   - Embedding layer  
   - LSTM layer  
   - Dense output layer  

3. **Training**
   - Model learns word relationships  
   - Uses categorical cross-entropy loss  

4. **Prediction**
   - Provide a starting phrase  
   - Model predicts next words iteratively  

---

## 📊 Features

- Predicts the next word in real-time  
- Works on custom datasets  
- Easily extendable  
- Clean and lightweight notebook  
- Great for beginners exploring NLP & LSTM models  

---

## 📝 Example Usage

```python
input_text = "India is known for"
predicted_word = model.predict(input_text)
print("Next word:", predicted_word)
