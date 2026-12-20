# Computational Theory 

## Description 
This repository contains the learning outcomes and knowledge obtained from the Computational Theory Module. The project is written in Python and Problems are presented in Jupyter Notebooks.

The purpose of this repository is to demonstrate the application of computational theory through problem-solving and Python implementations.

## Learning Objectives and Skills Demonstrated
This notebook demonstrates the following:
- An exploration and implementation of the SHA-256 hashing algorithm.
- An understanding of data representation, bitwise operations and fundamental cryptographic principles.
- The application of theoretical concepts to computational problem-solving.

It also develops technical skills in Python, NumPy, modular programming and the implementation of cryptographic standards.

## Assessment Problems
Problems are contained in **problems.ipynb**. Each problem includes an explanation of the task, the approach to solve it and relevant Python implementation, illustrations (flow charts) and the resulting outputs.

## Repository Structure
```text
computational_theory/
├── img/                     # images folder for illustrations used in the notebook
├── .gitignore               # Files excluded from version control
├── AGENTS.md                # File that provides operational context for AI
├── problems.ipynb           # Assessment problems and solutions
├── README.md                # Project documentation
└── requirements.txt         # Required Python packages
```

## Getting Started 
The repository can be accessed and run on various environments depending on the user.

### Dependencies
The following are required to run the project:
- Python 3.14 or later
- Jupyter Notebook
- The Python packages listed in `requirements.txt`

#### Python Compatibility
The notebook has been developed and tested using Python 3.14.  The Python versions could vary for different users and for consistent reproducible results, version `3.14` is recommended.

Python can be downloaded from the [Official Python Website](https://www.python.org/downloads/)

### Running the Notebook
The notebook can be run in multiple ways to allow flexibility with different users:

#### Option 1: Google Colab (Online)
Google Colab is a hosted Jupyter Notebook service from Google that lets a user write and run code in the browser with zero local setup.

[Open in Colab](https://colab.research.google.com/github/ZigareenKavumaNakintu/computational_theory/blob/main/problems.ipynb)

Install the required dependencies in a Colab code cell if the link is not enough:
```python
!git clone https://github.com/ZigareenKavumaNakintu/computational_theory.git
%cd computational_theory
%pip install -r requirements.txt
```
Open `problems.ipynb` and click **Run All**. Run all cells sequentially to reproduce the correct results.

#### Option 2: Running Locally
The notebook can be run locally on the user's machine according to the operating system. The steps are as follows:

##### Prerequisites
In order to run to run "problems.ipynb" you can need:
- [Python 3.14](https://www.python.org/downloads/)
- [Git](https://git-scm.com/install/)
- Jupyter Notebook

##### Windows (PowerShell)

Open PowerShell and execute the following commands:

```powershell
# Clone the repository
git clone https://github.com/ZigareenKavumaNakintu/computational_theory.git
cd computational_theory

# Create and activate a virtual environment
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1

# Install project dependencies
python -m pip install -r requirements.txt

# Launch the notebook
jupyter notebook problems.ipynb
```

##### macOS and Linux (Terminal)

Open a terminal and execute the following commands:

```bash
# Clone the repository
git clone https://github.com/ZigareenKavumaNakintu/computational_theory.git
cd computational_theory

# Create and activate a virtual environment
python3.14 -m venv .venv
source .venv/bin/activate

# Install project dependencies
python -m pip install -r requirements.txt

# Launch the notebook
jupyter notebook problems.ipynb
```
Open `problems.ipynb`, select the `.venv` Python kernel and click **Run All**. Run all cells sequentially to reproduce the correct results.

#### Option 3: Running Locally — Visual Studio Code

- Install [Visual Studio Code](https://code.visualstudio.com/).
- Install the Microsoft Python and Jupyter extensions in the IDE.
- Follow the local environment setup instructions for your operating system, excluding the notebook launch command.

Open the project directory in VS Code:

```bash
code .
```

Open `problems.ipynb`, select the `.venv` Python kernel and click **Run All**. Run all cells sequentially to reproduce the correct results.

## Author and Maintainer
This project was developed and is maintained by Zigareen Nakintu KAVUMA as part of Project work of Computational Theory Module.

**GitHub:** [ZigareenKavumaNakintu](https://github.com/ZigareenKavumaNakintu)

## Technologies used
- Python
- Jupyter Notebook
- SHA-256
- NumPy

## Guidance

For additional guidance on the problems, please refer to the [GitHub Issues](https://github.com/ZigareenKavumaNakintu/computational_theory/issues). Each relevant issue contains guidance and information to help with the corresponding problem.

