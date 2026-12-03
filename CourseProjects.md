# Applied AI – Course Projects

## Overview

This page showcases my selected projects and coursework completed throughout the Applied AI and Robotics program at Houston Community College (HCC). These projects demonstrate my technical knowledge, problem-solving skills, and practical experience in developing and evaluating AI systems.

[Return to Main Portfolio](./README.md)

---

## Table of Contents

- [1. Machine Learning](#1-machine-learning)
- [2. Natural Language Processing](#2-natural-language-processing)
- [3. Computer Vision](#3-computer-vision)
- [Overall Technical Skills](#overall-technical-skills)
- [Reflection](#reflection)

---

## 1. Machine Learning

- **Course Number:** ITAI 1371
- **Semester:** Spring 2026
- **Course Repository:** [View Repository](https://github.com/yu-cyber01/Final__Hotel_Booking_Demand_ITAI1371_WED14406_CherlukSumdin/tree/main)

### Course Overview

This course introduces fundamental machine learning concepts, including supervised learning, unsupervised learning, data preprocessing, feature selection, model training, and performance evaluation.

### Technologies and Tools

- Python
- Pandas and NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Google Colab
- Jupyter Notebook

### Featured Projects

#### Hotel Booking Cancellation Prediction

- **Objective:** Develop a machine learning system that predicts whether a hotel reservation will be canceled based on customer and booking information.
- **Approach:** Preprocess 119,390 hotel booking records using one-hot encoding and feature scaling. Divide the dataset into 70% training, 15% validation, and 15% testing. Train and compare six classification models: Logistic Regression, Decision Tree, Random Forest, XGBoost, K-Nearest Neighbors, and a calibrated Linear Support Vector Classifier. Combine XGBoost, Decision Tree, and KNN using soft voting and weighted probability ensemble methods.
- **Results:** XGBoost achieved the best overall performance, with a test accuracy of 87.22%, an F1-score of 82.07%, and a ROC-AUC of 94.76%. The Voting Ensemble achieved 86.82% accuracy, while the weighted ensemble achieved 87.19%. The results demonstrated that combining multiple models does not always improve performance compared to the strongest individual model.

**Skills Developed:**
- Data cleaning and preprocessing
- Feature engineering
- One-hot encoding and feature scaling
- Supervised machine learning
- Binary classification
- Model training and comparison
- Ensemble learning
- Probability calibration
- Performance evaluation
- Data visualization

**Project Resources:**
- [Project Documentation](https://github.com/yu-cyber01/Final__Hotel_Booking_Demand_ITAI1371_WED14406_CherlukSumdin/blob/main/README.md)
- [Jupyter Notebook](https://github.com/yu-cyber01/Final__Hotel_Booking_Demand_ITAI1371_WED14406_CherlukSumdin/blob/main/Final_CherlukSumdin.ipynb)

---

## 2. Natural Language Processing

- **Course Number:** ITAI 2373
- **Semester:** Fall 2026
- **Course Repository:** [View Repository](https://github.com/yu-cyber01/ITAI-2373-Natural-Language-Processing-Portfoilo)
### Course Overview

This course focuses on how artificial intelligence processes, understands, and generates human language. Topics include text preprocessing, sentiment analysis, text classification, topic modeling, summarization, and language models.

### Technologies and Tools

- **Programming Language:** Python
- **Data Processing:** Pandas, NumPy
- **Natural Language Processing:** NLTK, spaCy
- **Machine Learning:** Scikit-learn
- **Deep Learning and Language Models:** PyTorch, Hugging Face Transformers
- **Semantic Search and Embeddings:** Sentence Transformers
- **Multilingual Processing:** Langdetect, SentencePiece
- **Network Analysis:** NetworkX
- **Model Serialization:** Joblib
- **Data Visualization:** Matplotlib, Seaborn
- **Development Environment:** Google Colab, Jupyter Notebook
- **Version Control:** Git, GitHub

### Featured Projects

#### NewsBot – Midterm Project

- **Objective:** Develop an NLP-based system for processing and analyzing news articles.
- **Approach:** Apply natural language processing techniques to extract useful information and analyze textual content.
- **Results:** The tuned Logistic Regression model achieved 97.22% classification accuracy, correctly classifying 280 out of 288 test articles. The NewsBot system also integrated sentiment analysis and named entity recognition, although it showed limitations when classifying short news articles.

**Skills Developed:**
- Text preprocessing
- Tokenization
- Feature extraction
- Text classification
- Content analysis

**Project Resources:**
- [Project Documentation](https://github.com/yu-cyber01/ITAI-2373-Natural-Language-Processing-Portfoilo/blob/main/ITAI2373-NewsBot-Midterm/README.md)
- [Jupyter Notebook](https://github.com/yu-cyber01/ITAI-2373-Natural-Language-Processing-Portfoilo/blob/main/ITAI2373-NewsBot-Midterm/Midterm_NewsBot_Intelligence_System_CherlukSumdin.ipynb)

#### NewsBot – Final Project

- **Objective:** Expand the original NewsBot into a comprehensive news analysis platform using advanced NLP techniques.
- **Approach:** Develop a modular NLP system that integrates news classification, topic modeling using LDA and NMF, sentiment analysis, text summarization, semantic search, multilingual analysis, and a conversational interface.
- **Results:** The system passed 33 out of 34 functional tests (97.06%). NMF outperformed LDA across all five topic modeling evaluation metrics. Text summarization achieved an average word reduction of 67.66%, while caching reduced response time from 0.4174 seconds to 0.0006 seconds in the caching test. The functional test pass rate is not classification accuracy.

**Skills Developed:**
- Advanced content analysis
- Topic modeling (LDA and NMF)
- Text summarization
- Semantic search and recommendations
- Multilingual text processing
- Conversational AI
- Modular system development
- Performance optimization and caching
- System integration and testing

**Project Resources:**
- [Project Documentation](https://github.com/yu-cyber01/ITAI-2373-Natural-Language-Processing-Portfoilo/blob/main/ITAI2373-NewsBot-Final/README.md)
- [Source Code](https://github.com/yu-cyber01/ITAI-2373-Natural-Language-Processing-Portfoilo/tree/main/ITAI2373-NewsBot-Final/src)
- [Jupyter Notebook](https://github.com/yu-cyber01/ITAI-2373-Natural-Language-Processing-Portfoilo/blob/main/ITAI2373-NewsBot-Final/notebook/Final__NewsBot_Intelligence_System_CherlukSumdin.ipynb)
- [Technical Documentation](https://github.com/yu-cyber01/ITAI-2373-Natural-Language-Processing-Portfoilo/blob/main/ITAI2373-NewsBot-Final/reports/FP_TechnicalDoc_CherlukSumdin_ITAI2373.pdf)
- [Executive Summary](https://github.com/yu-cyber01/ITAI-2373-Natural-Language-Processing-Portfoilo/blob/main/ITAI2373-NewsBot-Final/reports/FP_ExecutiveSummary_CherlukSumdin_ITAI2373.pdf)
- [Results and Visualizations](https://github.com/yu-cyber01/ITAI-2373-Natural-Language-Processing-Portfoilo/tree/main/ITAI2373-NewsBot-Final/data/models/results)

---

## 3. Computer Vision

- **Course Number:** ITAI 1378
- **Semester:** Fall 2026
- **Course Repository:** [View Repository](https://github.com/yu-cyber01/Cherluk-Sumdin-Computer-Vision-Portfolio)

### Course Overview

This course explores how artificial intelligence processes and interprets visual information. Topics include image processing, machine learning, neural networks, convolutional neural networks, object detection, image segmentation, and visual language models.

### Technologies and Tools

- **Programming Language:** Python
- **Image Processing:** OpenCV, Pillow (PIL), NumPy
- **Deep Learning:** PyTorch, Torchvision, Torchsummary
- **Object Detection and Segmentation:** Ultralytics, YOLO11, YOLO11-seg, SAM 2
- **Data Visualization:** Matplotlib
- **Development Environment:** Google Colab, Jupyter Notebook

### Featured Labs and Coursework

#### Lab 02 – From Pixels to Perception: Image Processing Fundamentals

- **Objective:** Understand how computers represent digital images and implement fundamental image processing techniques using Python.
- **Approach:** Explore RGB color channels, grayscale conversion, brightness and contrast adjustments, convolution filters, histogram equalization, and geometric transformations. Conduct three additional experiments to evaluate different brightness levels, Gaussian blur kernel sizes, and rotation angles.
- **Results:** Grayscale conversion reduced image memory usage from 120,000 to 40,000 bytes, a reduction of approximately 66.67%. The brightness experiment increased mean pixel intensity from 37.95 to 93.39 using a +60 adjustment. The Gaussian blur experiment demonstrated that larger kernel sizes produced smoother images with fewer details. A custom dark dramatic filter was also created by combining brightness adjustment, contrast enhancement, and sharpening.

**Skills Developed:**
- Digital image representation
- Color space conversion
- Image enhancement and filtering
- Convolution and kernel operations
- Histogram analysis
- Geometric transformations
- Image processing pipeline development
- Experimental analysis and visualization

**Lab Resources:**
- [Lab Documentation](https://github.com/yu-cyber01/Cherluk-Sumdin-Computer-Vision-Portfolio/blob/main/Modules/Module%2002%20%3A%20Image%20Fundamentals%20and%20Processing/L02%20-%20Image%20Processing%20Fundamentals/README.md)
- [Jupyter Notebook](https://github.com/yu-cyber01/Cherluk-Sumdin-Computer-Vision-Portfolio/blob/main/Modules/Module%2002%20%3A%20Image%20Fundamentals%20and%20Processing/L02%20-%20Image%20Processing%20Fundamentals/L02_Sumdin_Cherluk_ITAI1378.ipynb)
- [Image Processing Adventure Quest](https://github.com/yu-cyber01/Cherluk-Sumdin-Computer-Vision-Portfolio/blob/main/Modules/Module%2002%20%3A%20Image%20Fundamentals%20and%20Processing/A02%20-%20Image%20Processing%20Adventure%20Quest/A02_Sole_CherlukSumdin_ITAI%201378.docx)

#### Lab 05 – Convolutional Neural Networks: Chihuahua vs. Muffin

- **Objective:** Build, train, and evaluate a Convolutional Neural Network (CNN) to distinguish between images of Chihuahuas and muffins.
- **Approach:** Implement a CNN using PyTorch with convolutional layers, ReLU activation, max pooling, fully connected layers, and dropout. Apply data augmentation and conduct three experiments by adjusting the number of epochs, learning rate, and model architecture.
- **Results:** The baseline CNN achieved 100% validation accuracy on 30 images. Increasing the number of epochs from 10 to 20 resulted in 90% accuracy, reducing the learning rate to 0.0001 resulted in 83.33% accuracy, and removing the third convolutional layer resulted in 96.67% accuracy. These experiments demonstrated that additional training and changes to model architecture do not always improve performance. The small validation set limits conclusions about generalization.

**Skills Developed:**
- CNN architecture design
- Image classification
- Data augmentation
- Hyperparameter tuning
- Model training and evaluation
- Deep learning with PyTorch

**Lab Resources:**
- [View Lab](https://github.com/yu-cyber01/Cherluk-Sumdin-Computer-Vision-Portfolio/tree/main/Modules/Module%2005%3A%20Convolutional%20Neural%20Networks)
- [Lab Documentation](https://github.com/yu-cyber01/Cherluk-Sumdin-Computer-Vision-Portfolio/blob/main/Modules/Module%2005%3A%20Convolutional%20Neural%20Networks/README.md)
- [Jupyter Notebook](https://github.com/yu-cyber01/Cherluk-Sumdin-Computer-Vision-Portfolio/blob/main/Modules/Module%2005%3A%20Convolutional%20Neural%20Networks/Lab05_CNN_Chihuahua_Muffin_CherlukSumdin.ipynb)
- [The Original Workshop](https://github.com/patitimoner/workshop-chihuahua-vs-muffin)

#### Lab 06 – Object Detection and Image Segmentation

- **Objective:** Explore object detection and instance segmentation using modern computer vision models and understand the differences between specialist models and foundation models.
- **Approach:** Implement pretrained YOLO11, YOLO11-seg, and SAM 2 models using the Ultralytics library. Experiment with confidence thresholds, bounding box predictions, and pixel-level segmentation masks. Combine YOLO11 and SAM 2 to create a detect-then-segment pipeline.
- **Results:** YOLO11 detected five people and one laptop in a custom test image, while YOLO11-seg generated seven segmentation masks. The experiments demonstrated that segmentation provides more detailed object boundaries than bounding boxes. However, some segmentation errors occurred when overlapping objects shared similar colors. The combined YOLO11 and SAM 2 pipeline successfully generated segmentation masks using detected bounding boxes. These observations are qualitative; detection accuracy was not measured against a labeled test set.

**Skills Developed:**
- Object detection
- Instance segmentation
- Bounding box analysis
- Confidence threshold tuning
- Pixel-level mask analysis
- Pretrained model implementation
- Foundation model integration
- Understanding of IoU, precision, recall, and mAP

**Lab Resources:**
- [View Lab](https://github.com/yu-cyber01/Cherluk-Sumdin-Computer-Vision-Portfolio/tree/main/Modules/Module%2006%3A%20%20Detection%20and%20segmentation)
- [Lab Documentation](https://github.com/yu-cyber01/Cherluk-Sumdin-Computer-Vision-Portfolio/blob/main/Modules/Module%2006%3A%20%20Detection%20and%20segmentation/README.md)
- [Jupyter Notebook](https://github.com/yu-cyber01/Cherluk-Sumdin-Computer-Vision-Portfolio/blob/main/Modules/Module%2006%3A%20%20Detection%20and%20segmentation/L06_Cherluk_Sumdin_ITAI_1378.ipynb)

---

## Overall Technical Skills

| Area | Skills and Technologies |
| --- | --- |
| Programming and Data Analysis | Python, Pandas, NumPy |
| Machine Learning | Data preprocessing, feature engineering, classification, Scikit-learn, XGBoost, ensemble learning |
| Natural Language Processing | NLTK, spaCy, topic modeling, sentiment analysis, summarization, semantic search, multilingual processing |
| Deep Learning | PyTorch, CNNs, data augmentation, pretrained models |
| Computer Vision | OpenCV, Pillow, image enhancement, YOLO11, instance segmentation, SAM 2 |
| Evaluation and Visualization | Accuracy, precision, recall, F1-score, ROC-AUC, Matplotlib, Seaborn |
| Development Tools | Google Colab, Jupyter Notebook, Git, GitHub |

---

## Reflection

Throughout the Applied AI and Robotics program, I have gained practical experience in developing and evaluating different types of AI systems. These projects and labs have helped me understand the importance of data quality, model selection, performance evaluation, and the limitations of artificial intelligence.

Moving forward, I plan to continue expanding my knowledge of artificial intelligence and cybersecurity, particularly in AI security, penetration testing, and secure application development.

---

[Return to Main Portfolio](./README.md)
