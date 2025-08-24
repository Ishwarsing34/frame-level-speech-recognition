# 🎤 Frame-Level Speech Recognition  

This project focuses on **frame-level phoneme state classification** using deep neural networks. Instead of recognizing whole words, the system learns to classify **small slices of audio (frames)** into phoneme states. This helps build more robust and fine-grained speech recognition systems.  

---

## 🚀 Goal  
Train models that can predict the **phoneme state** of each 28-dimensional **Mel spectrogram frame** in an utterance.  

---

## 📊 Dataset  
- Speech audio taken from **Wall Street Journal (WSJ)** articles (read aloud and labeled).  
- Data format: Mel spectrograms of shape **(T, 28)**, where T = number of frames.  
- Each frame is tagged with its corresponding phoneme state.  
- Training set size: ~**28,500 samples**.  

---

## 🔤 Phonemes  
- Around **40 phoneme classes** in total.  
- Each phoneme is split into **3 sub-states** (to capture finer details).  
- Examples: `"AA"`, `"AE"`, `"B"`, `"CH"`, `"D"`, `"EH"`, etc.  

---

## 🧠 Models  

### 1. FF-DNN (Feed-Forward Deep Neural Network)  
- Input: Spectrogram frame (+ optional context from neighbors).  
- Output: Probability distribution over phoneme states.  
- Training techniques: **label smoothing, gradient clipping, LR scheduler**.  

### 2. LA-DNN (Linear Augmented DNN)  
- A deeper network that improves gradient flow during training.  
- Inspired by the [LA-DNN paper](https://ieeexplore.ieee.org/document/7472646).  
- Same training setup as FF-DNN, but better capacity for learning complex patterns.  

---

## 🧪 Experiments  

- **Experiment I – FF-DNN**  
  - Tested different context window sizes.  
  - Standard training practices, no augmentation or hyperparameter tuning.  

- **Experiment II – LA-DNN**  
  - Used deeper LA-DNN model.  
  - Same setup as Experiment I to compare results fairly.  

---

## 📈 Evaluation Metrics  
- **Accuracy** – overall correctness.  
- **Precision & Recall** – quality of phoneme classification.  
- **Confusion Matrix** – identifies which phonemes get confused with others.  

---

## 📚 References  
- [Sparse MLP Paper](https://ieeexplore.ieee.org/document/5734801)  
- [LA-DNN Paper](https://ieeexplore.ieee.org/document/7472646)  
- [Mel Spectrogram Basics](https://haythamfayek.com/2016/04/21/speech-processing-for-machine-learning.html)  



