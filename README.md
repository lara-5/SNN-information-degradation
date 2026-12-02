# Analysis of the Impact of Different Encoding Methods and Time Window Values on Information Degradation in Directly Trained SNNs

Research project investigating how spatial input encoding methods (**Poisson rate**, **Bernoulli rate**, and **population rate** encoding) and temporal window sizes ($T \in \{2, 5, 10, 25\}$) affect **degeneration** and **saturation** in directly trained Spiking Neural Networks (SNNs) during forward propagation on **MNIST** and **CIFAR-10**.

## Author

- **Lara Krvavica** — Department of Data Science and Engineering, Faculty of Science, Split, Croatia (`lkrvavica@pmfst.hr`)

## Repository Contents

| Path | Description |
| --- | --- |
| `project_krvavica.ipynb` | Main Jupyter / Google Colab notebook implementing spatial encoders, a 5-hidden-layer LIF SNN (`snnTorch`), degeneration & saturation metrics, and comparative sweeps across encoding methods and time windows. |
| `project_krvavica.pdf` | Exported PDF version of the notebook with rendered outputs and figures. |
| `seminar_krvavica.pdf` | Seminar paper detailing the PRISMA literature review, technical background, methodology, experimental results, and conclusions. |
| `prezentacija_krvavica.pptx` | Presentation slides summarizing the research and findings. |
| `PRISMA_flow_diagram.docx` | PRISMA literature review flow diagram. |
| `PRISMA_screening_process.xlsx` | Full PRISMA screening records and exclusion criteria decisions. |
| `prisma_search.txt` | Scopus and Web of Science search queries used for the literature review. |
| `fig/analysis_MNIST.png` | Degeneration and saturation metrics across layers and time windows on MNIST. |
| `fig/analysis_CIFAR.png` | Degeneration and saturation metrics across layers and time windows on CIFAR-10. |
| `requirements.txt` | Python package dependencies for running the notebook locally. |

## Key Findings

- **Bernoulli and Poisson rate encoding** exhibit similar behavior on both MNIST and CIFAR-10: degeneration is highest in the first layer and decreases rapidly toward zero as the time window $T$ increases, with no noticeable saturation across layers.
- **Population rate encoding** ($N = 4$) exhibits increasing degeneration in deeper hidden layers (L2, L3) and steadily increasing saturation in L2 as the time window $T$ grows, due to higher accumulated input activity in the absence of training or normalization.

### Results Preview

![MNIST Analysis](fig/analysis_MNIST.png)

![CIFAR-10 Analysis](fig/analysis_CIFAR.png)

## Getting Started

### Running Locally

1. Create and activate a Python virtual environment:
   ```bash
   python -m venv .venv
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `project_krvavica.ipynb` in Jupyter Notebook or JupyterLab:
   ```bash
   jupyter notebook project_krvavica.ipynb
   ```

> **Note:** The notebook was originally developed in Google Colab (`MNIST_DATA_DIR = '/content/data'` and `kagglehub` for CIFAR-10). When running locally, update `MNIST_DATA_DIR` to a local folder such as `'./data'`.
