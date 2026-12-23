# Ultimate Image Converter

> Drag-and-drop image converter built with Python, TkinterDnD2, and Pillow, paired with a companion browser interface.

[![Live Demo](https://img.shields.io/badge/Web_App-Live-0ea5e9?style=for-the-badge)](https://image-converter-one-snowy.vercel.app)
[![Python](https://img.shields.io/badge/Python-3.7+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pillow](https://img.shields.io/badge/Pillow-PIL-1E293B?style=for-the-badge)](https://python-pillow.org/)

---

## Overview

This repository provides a desktop drag-and-drop image converter (`image_converter.py`) using Python, `tkinterdnd2`, and `Pillow`, along with a web landing/interface (`index.html`).

## Project Structure

```text
image_converter/
├── image_converter.py   # Desktop drag-and-drop GUI (TkinterDnD2 + Pillow)
├── requirements.txt     # Python dependencies
├── index.html           # Companion web page
├── robots.txt
├── sitemap.xml
├── CONTRIBUTING.md
└── SECURITY.md
```

## Requirements

- Python 3.7+
- Pillow
- `tkinterdnd2`

## Installation & Usage

```bash
git clone https://github.com/jahidulislamseo/image_converter.git
cd image_converter
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
python image_converter.py
```

## Contributing & Security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

---

Maintained by [Jahidul Islam](https://jahidulislam.dev)
