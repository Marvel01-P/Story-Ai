# Fine-Tuned AI

A small project where I explored fine-tuning a language model on custom text data and building a simple interface to interact with it.

The idea was to take a pretrained model, train it on a dataset, and see how its responses could change based on the data it learns from. I used Python and Hugging Face's Transformers library for the model, along with Streamlit to build a basic web interface.

This project is part of my journey into learning more about machine learning and large language models.

## What does it do?

- Loads the pretrained `distilgpt2` language model and its tokenizer.
- Uses a custom dataset to prepare text for training.
- Fine-tunes the model using Hugging Face's training tools.
- Provides a simple Streamlit interface where you can enter a prompt and view the generated text.
- Runs inference on the CPU by default in the current implementation.

## Tech stack

- **Python** — main programming language
- **PyTorch** — model training and inference
- **Hugging Face Transformers** — loading and fine-tuning the model
- **Hugging Face Datasets** — preparing the training data
- **Pandas** — working with CSV data
- **Streamlit** — building the user interface

## Project structure

```text
Fine-TunedAi/
├── app.py
├── llm.ipynb
├── llm.csv
├── requirements.txt
├── README.md
└── LICENSE
```

- `llm.ipynb` — notebook containing the model setup, dataset preparation, training, and evaluation workflow.
- `llm.csv` — sample dataset included in the repository.
- `app.py` — Streamlit application for interacting with the saved model.
- `requirements.txt` — Python package dependencies.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/hexinitz/Fine-TunedAi.git
cd Fine-TunedAi
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install the dependencies

```bash
python -m pip install -r requirements.txt
python -m pip install torch jupyter
```

### 4. Train the model

Open the notebook:

```bash
jupyter notebook llm.ipynb
```

Run the notebook cells to load the model, prepare the dataset, and execute the training workflow.

### 5. Launch the interface

After training, make sure the saved model checkpoint is available at the path expected by `app.py`, then run:

```bash
streamlit run app.py
```

Streamlit will provide a local URL where you can open the application in your browser.

## A few things to keep in mind

This is an experimental learning project, not a production-ready AI application.

- The training notebook and the included CSV currently use different dataset structures, so the data-loading and preprocessing code may need to be adjusted before training.
- The application expects a trained checkpoint at `./output/model/checkpoint-1050`. That checkpoint must be created or placed there before the application can load it.
- `distilgpt2` is a relatively small language model. Its generated text may be repetitive, inaccurate, or unrelated to the prompt.
- Fine-tuning results depend on the quality, format, and size of the dataset, as well as the training settings.

## What I learned

This project gave me hands-on experience with loading a pretrained language model, preparing text data, using the Hugging Face training workflow, and connecting a model to a basic user interface.

There is still room to improve the data pipeline, make training easier to reproduce, and evaluate the model's responses more carefully.

## License

This project is available under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.
