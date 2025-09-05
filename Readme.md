# Business Card Named Entity Recognition (NER)

This project demonstrates an **end-to-end pipeline** for extracting information from **business card images** using **Tesseract OCR** and training a **custom spaCy NER model**.  
The system identifies entities such as **Name, Company, Phone, Email, and more**, and visualizes them with bounding boxes on the card.

<p align="center">
  <img src="images/visual_ner.png" alt="Business Card NER Workflow" width="600">
</p>

## Folder Structure

```
├── data/ # Training & testing data (.spacy, .pkl, images)
├── notebooks/ # Jupyter notebooks (preprocessing, predictions, analysis)
├── output/ # Trained spaCy models
├── docs/ # Presentations & workflows
├── images/visual_ner/ # Visualization assets for README
├── base_cfg.cfg # spaCy base configuration
├── config.cfg # spaCy final configuration
├── preprocess_and_train.py # Script to preprocess & create spaCy files
├── requirements.txt # Full project requirements
├── requirements_basics.txt # Minimal requirements
```

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/your-username/business-card-ner.git
cd business-card-ner

# Install minimal requirements
pip install -r requirements_basics.txt

# Or full requirements
pip install -r requirements.txt
```

## Usage

### 1. Preprocess Data

Convert raw OCR outputs into spaCy-compatible training data:

```
python preprocess_and_train.py
```

### 2. Train Model

```Bash
   python -m spacy init fill-config base_cfg.cfg config.cfg
   python -m spacy train config.cfg --output ./output --paths.train ./data/train.spacy --paths.dev data/test.spacy
```

### 3. Run Predictions

Use notebooks or scripts to test on business card images using `04_Predictions.ipynb`

## 📖 Tutorial

For a step-by-step tutorial, check out the [Notion Guide](https://www.notion.so/arooshahmad/Tutorial-Training-a-Named-Entity-Recognition-NER-Model-from-Business-Card-Images-using-Tesseract--2651e0ce2e1380d0a506eb0f0cd0179f?source=copy_link)

## License

MIT License. Feel free to use and modify for your own projects.
