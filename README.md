# Quantum and Classical Randomness Generation

## 📝 Description
This project explores methods for generating and processing random numbers using both quantum and classical techniques. It is divided into two main parts:

1.  **Quantum Random Number Generation (QRNG):** A simulation and comparative analysis of four different QRNG methods, demonstrating how quantum principles like superposition and entanglement can produce true randomness.
2.  **Classical Randomness Extraction:** A demonstration of the Von Neumann extractor, a classical algorithm used to remove bias from a noisy sequence of random bits.

## ✨ Features

### Quantum Simulations
-   Simulation of four QRNGs: Quantum Coin, Optical Beam Splitter, Entangled Photon, and Device-Independent.
-   Comparative analysis of the statistical properties (bias, autocorrelation, distribution) of the generated bitstreams.

### Classical Extraction
-   Generation of a biased (noisy) random bitstream.
-   Implementation of the Von Neumann extractor to produce a shorter, unbiased sequence.
-   Visualization of the bit distribution before and after extraction to show the debiasing effect.

## ⚙️ Installation
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    cd your-repository-name
    ```

2.  **Install the required Python packages:**
    ```bash
    pip install -r requirements.txt
    ```

## 🚀 Usage
The project consists of two main scripts. Run them from your terminal to see the outputs and generated plots.

-   **Run the Quantum Simulations:**
    ```bash
    python quantum_simulations.py
    ```

-   **Run the Classical Extractor:**
    ```bash
    python classical_extractor.py
    ```

## 🛠️ Technologies Used
-   Python 3
-   **QuTiP:** For quantum object and operations simulation.
-   **NumPy:** For numerical operations.
-   **Matplotlib:** For data visualization.
-   **SciPy:** For statistical functions.