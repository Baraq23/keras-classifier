# Keras Neural Networks Learning Project

A hands-on exploration of deep learning fundamentals using Keras and TensorFlow. This project demonstrates key concepts including neural network architecture design, data preprocessing, and the critical importance of feature scaling in deep learning.

##  Project Overview

This repository contains Jupyter notebooks showcasing fundamental deep learning concepts through practical implementations:

- **Sequential Model Creation**: Building neural networks layer by layer
- **Dense Layer Configuration**: Understanding neurons, activations, and parameters
- **Model Architecture**: Designing networks for regression and classification tasks
- **Data Preprocessing**: Demonstrating the impact of feature scaling on model performance

##  Learning Objectives

- Understand basic neural network architecture using Keras Sequential API
- Learn to configure Dense layers with different activation functions
- Explore the relationship between network architecture and task type (regression vs classification)
- Discover the critical importance of data preprocessing and feature scaling
- Visualize training performance and compare different approaches

##  Project Structure

```
keras/
├── README.md                           # Project documentation
├── requirements.txt                    # Python dependencies
├── keras_models.ipynb                  # Neural network fundamentals
└── keras_training_optimize.ipynb       # Training optimization with scaling
```

##  Key Concepts Covered

### 1. Neural Network Basics (`keras_models.ipynb`)
- Creating Sequential models
- Configuring Dense layers with various parameters
- Understanding activation functions (sigmoid, linear)
- Model architecture summary and parameter counting
- Designing networks for regression tasks

### 2. Training Optimization (`keras_training_optimize.ipynb`)
- Binary classification with breast cancer dataset
- Comparing performance with and without feature scaling
- Model compilation with Adam optimizer
- Training visualization and performance metrics
- Real-world demonstration of preprocessing importance

##  Dependencies

```
numpy
tensorflow
scikit-learn
jupyter
matplotlib
```

Install dependencies:
```bash
pip install -r requirements.txt
```

##  Getting Started

1. **Clone or download** this repository
2. **Install dependencies** using the requirements file
3. **Launch Jupyter Notebook** in the project directory
4. **Start with** `keras_models.ipynb` for basic concepts
5. **Continue with** `keras_training_optimize.ipynb` for optimization techniques

```bash
# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

##  Key Results

### Feature Scaling Impact

The project demonstrates a dramatic performance improvement through proper data preprocessing:

- **Without scaling**: ~62% test accuracy
- **With scaling**: ~97% test accuracy
- **Improvement**: +35 percentage points

This showcases that proper data preprocessing can be more impactful than complex architectures for many real-world problems.

##  Educational Value

This project is ideal for:
- **Beginners** learning deep learning fundamentals
- **Students** exploring neural network architecture design
- **Practitioners** understanding the importance of data preprocessing
- **Anyone** wanting hands-on experience with Keras and TensorFlow

## 🛠 Technical Stack

- **Python 3.x**
- **TensorFlow/Keras** for neural network implementation
- **Scikit-learn** for data preprocessing and dataset loading
- **Matplotlib** for visualization
- **NumPy** for numerical operations
- **Jupyter Notebook** for interactive development

##  Next Steps

To extend this learning project, consider:
- Experimenting with different activation functions
- Trying various optimizers (SGD, RMSprop, etc.)
- Implementing regularization techniques (dropout, L1/L2)
- Exploring convolutional or recurrent architectures
- Working with more complex datasets

##  Learning Resources

This project serves as a practical companion to deep learning theory, demonstrating concepts that are fundamental to understanding modern neural networks and their applications.

---
*Part of a data science and AI learning journey*
