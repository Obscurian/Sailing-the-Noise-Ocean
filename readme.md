# Hybrid QCNN Noise Ablation Study

## Project Overview
This repository contains the codebase and results for an ablation study evaluating the resilience of Hybrid Quantum-Classical Convolutional Neural Networks (QCNNs) under simulated hardware noise. The project investigates two specific decoherence channels:
* **Depolarizing Error ($\alpha$)**
* **Thermal Relaxation ($\gamma$)**

The models were trained to classify the digits 0 and 1 from the MNIST dataset, utilizing custom noise parameters derived from median error rates on IBM quantum hardware.

## Model Architecture 

We use the hybrid quantum-classical-quantum convolutional neural network proposed in Long et. all [1] 

![Training Loss Ablation](data/qcqcnn_architecture.png)

## Repository Structure
* `QCNN_Noise_Ablation_Final.ipynb`: The primary, documented notebook containing the circuit architecture, custom noise models, training loops, and evaluation metrics.
* `results/`: Contains high-resolution Matplotlib visualizations of the training loss, validation accuracy, and the final low-noise ablation study. Also includes poster detailing and discussing the results. 
* `data/`: Contains the saved PyTorch `.pth` state dictionaries for the trained models in subfolders, along with data collected in a `.npz` file. Also contains the train / test / validation data in `.npz` files. 
* `Archive_Working_Notebook.ipynb`: The raw, unedited development notebook containing complete trial histories.

## Key Findings
1. **Barren Plateaus:** High-magnitude noise in both channels successfully flattens the loss landscape, trapping the classical optimizer and preventing convergence.
2. **Thermal Bias:** Thermal relaxation causes a biased collapse toward the ground state, which artificially reduces continuous loss without improving discrete classification accuracy.
3. **Architecture Resilience:** Under realistic, low-magnitude noise combinations, the QCNN demonstrates strong trainability and resilience, matching near-noiseless performance. 

## Setup and Execution
To view the code and results, simply open `QCNN_Noise_Ablation_Final.ipynb`. 
Dependencies required to run the code locally:
* `torch`
* `qiskit`
* `qiskit-aer`
* `matplotlib`
* `numpy`
You can run
```bash
pip install -r requirements.txt
```
to install all dependencies. 

## Reference 
> [1] C. Long, M. Huang, X. Ye, Y. Futamura, and T. Sakurai, “Hybrid quantum-classical-quantum convolutional neural networks,” Scientific Reports, vol. 15, no. 1, Aug. 2025, doi: https://doi.org/10.1038/s41598-025-13417-1.