# Image Caption Generator 📸💬

A Deep Learning project that combines **Computer Vision** and **Natural Language Processing (NLP)** to automatically generate descriptive captions for images.

## 📌 Project Overview
This application takes an image as input and produces a fluent English sentence describing the scene. It utilizes an **Encoder-Decoder architecture** where a Convolutional Neural Network (CNN) extracts features from images, and a Recurrent Neural Network (LSTM) generates the corresponding textual description.

## 🏗️ Architecture
The model is built using **Keras/TensorFlow** and consists of three main modules:
1. **Image Feature Extractor (Encoder):** - Uses **ResNet50** pre-trained on ImageNet.
   - We remove the last classification layer and extract a 2048-dimensional feature vector for each image.
2. **Sequence Processor (Encoder):**
   - Uses an **Embedding Layer** initialized with pre-trained **GloVe Vectors (50d)** to represent words.
   - Followed by an **LSTM** layer to handle sequence data.
3. **Decoder:**
   - Merges the image features and text embeddings using an `Add` layer.
   - Passes the result through Dense layers to predict the next word in the sequence (Softmax output).

## 📂 Dataset
The model handles the **Flickr8k Dataset**, which contains 8,000 images each annotated with 5 different captions.
*Note: Due to size constraints, the dataset is not included in this repo.*
1. Download the Flickr8k Dataset from [Kaggle](https://www.kaggle.com/adityajn105/flickr8k).
2. Place the images in a folder named `Images/`.
3. Place `Flickr8k.token.txt` and split files in an `archive/` folder.

## 🛠️ Tech Stack
* **Language:** Python 3
* **Deep Learning:** Keras, TensorFlow
* **Computer Vision:** OpenCV, ResNet50
* **NLP:** NLTK, GloVe Embeddings
* **Data Processing:** Pandas, NumPy

## 🚀 Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/image-caption-generator.git](https://github.com/your-username/image-caption-generator.git)
   cd image-caption-generator
