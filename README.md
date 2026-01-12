# Document OCR Pipeline

A Python-based OCR (Optical Character Recognition) pipeline for extracting text from scanned documents using OpenCV and Tesseract.

## Features

- 📷 **Image Preprocessing** - Grayscale conversion, denoising, adaptive thresholding
- 🔍 **Text Extraction** - Powered by Tesseract OCR engine
- 📄 **Batch Processing** - Process multiple documents at once
- 💾 **Text Output** - Save extracted text to organized files
- 📊 **Before/After Samples** - Visual comparison of preprocessing stages

## Tech Stack

- **Python 3.10+**
- **OpenCV** - Image preprocessing and manipulation
- **Tesseract OCR** - Optical character recognition engine
- **NumPy** - Numerical computing
- **Pillow** - Image handling

## Requirements

- Python 3.10+
- Tesseract OCR installed on your system

### Install Tesseract

**macOS:**
```bash
brew install tesseract
```

**Ubuntu/Debian:**
```bash
sudo apt-get install tesseract-ocr
```

**Windows:**
Download from [GitHub Tesseract releases](https://github.com/UB-Mannheim/tesseract/wiki)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/aakashxyadav/ocr_pipeline.git
cd ocr_pipeline
```

2. Create a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Place your scanned document images in the `sample_images/` folder
2. Open and run the Jupyter notebook `document_ocr_pipeline.ipynb`
3. Extracted text will be saved to `output_text/`

## Project Structure

```
ocr_pipeline/
├── document_ocr_pipeline.ipynb  # Main Jupyter notebook
├── sample_images/               # Input document images
│   ├── invoice.png
│   ├── meeting_notes.png
│   └── Resume_Aakash_Python_developer-2.png
├── output_text/                 # Extracted text output
│   ├── invoice.txt
│   ├── meeting_notes.txt
│   └── Resume_Aakash_Python_developer-2.txt
├── preprocessing_samples/       # Before/after preprocessing images
├── requirements.txt             # Python dependencies
└── README.md
```

## Preprocessing Pipeline

The OCR pipeline applies the following preprocessing steps for better accuracy:

1. **Grayscale Conversion** - Convert color images to grayscale
2. **Denoising** - Remove noise using fastNlMeansDenoising
3. **Adaptive Thresholding** - Apply binary threshold for clear text

## Sample Results

The pipeline successfully extracts text from various document types:
- ✅ Invoices and receipts
- ✅ Resumes and CVs
- ✅ Meeting notes
- ✅ Business letters
- ✅ Technical documents

## Author

**Aakash Yadav**
- GitHub: [@aakashxyadav](https://github.com/aakashxyadav)

## License

MIT License
