# Top Quark Tagging with Quantum Machine Learning

# Project Context
Developed as part of a Quantum Computing course, this project explores the intersection of quantum computing, machine learning, and high-energy particle physics, investigating the potential of quantum algorithms for top quark identification and classification.

# Overview
This project investigates the application of Quantum Machine Learning to top quark tagging, formulated as a binary classification problem using data from the ATLAS experiment at CERN.

The objective is to distinguish top quark events from background events using quantum machine learning models, investigating how different quantum circuit configurations and numbers of qubits affect classification performance.

Two quantum machine learning approaches are implemented: Variational Quantum Algorithms (VQA) and Quantum Support Vector Machines (QSVM).

# Methodology
1. Variational Quantum Algorithms (VQA)

The VQA approach employs parameterized quantum circuits to perform binary classification through a hybrid quantum-classical optimization procedure.

Different circuit configurations are compared to study their influence on model performance: different quantum circuit sizes are explored by changing the number of qubits and different circuit architecture are investigated by comparing simple circuit structures, with a single feature encoding stage followed by trainable quantum operations, and deeper architectures based on data re-uploading, in which input features are repeatedly encoded between trainable quantum layers.

This comparison aims to investigate the impact of circuit depth and repeated data encoding on the expressive power and classification performance of variational quantum models.

2. Quantum Support Vector Machines (QSVM)

The QSVM approach exploits quantum feature maps to encode classical input data into quantum states.

The quantum kernel, obtained by evaluating similarities between encoded quantum states, is then used by a classical Support Vector Machine to perform binary classification.

A comparison between quantum and classical kernel-based approaches is also established by evaluating QSVM performance alongside three classical Support Vector Machine models: Linear SVM, Polynomial SVM and RBF SVM.\
This comparison provides a classical reference for evaluating the potential advantages and limitations of quantum kernel methods in the top quark tagging task.

# Experimental Evaluation
The performance of the implemented models is mainly evaluated through the values of accuracy, loss function and ROC curve, amongst others.

The overall goal is to explore the relationship between quantum circuit design, feature encoding, and classification performance in a high-energy physics application.

# Technologies
Python – Main programming language.\
PennyLane – Quantum circuit design, simulation, and Quantum Machine Learning.\
PyTorch – Classical machine learning components and optimization.


## Authors & Contributors

This project was also developed by:

- **Benedetta Taricco**
- **Matteo Gobbato**
