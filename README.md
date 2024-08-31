# Image Background Remover (Streamlit)

A simple Streamlit app to remove the background from images using `rembg`, with an adjustable transparency threshold.

- Python 3.9+
- Streamlit UI
- Rembg for background removal

## Features
- Upload PNG/JPG/JPEG images
- Remove background automatically
- Adjust transparency via threshold slider
- Preview and download processed PNG

## Setup
```bash
python -m venv .venv
.\.venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

## Run
```bash
streamlit run Remover.py
```
The app starts in your browser (default: http://localhost:8501).

## Usage
1. Upload an image
2. Adjust the threshold slider
3. Download the processed image as PNG

## Notes
- For best results, use images with clear subject/background separation.
- Large images may take longer to process.
