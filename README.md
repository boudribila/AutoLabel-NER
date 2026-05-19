# AutoLabel-NER

**A Lightweight Offline Annotation Tool for Building Custom Named Entity Recognition Datasets**

AutoLabel-NER is an open-source, fully offline desktop application designed to make the creation of custom Named Entity Recognition (NER) datasets faster, simpler, and safer. It eliminates the need for cloud services, heavy server installations, or commercial licenses, making it ideal for researchers working with confidential data in any domain.

## Key Features

* **Fully Offline Operation:** Your data never leaves your machine. Perfect for sensitive or confidential corpora (e.g., medical, legal, or industrial documents).
* **No Setup Required:** Provided as a standalone executable. No server, database, or technical installation is needed.
* **Smart Auto-Tagging:** Label an entity once, and the tool can automatically propagate the label to all matching occurrences throughout the document.
* **Whitespace Normalization:** Automatically trims accidental whitespace from selections to ensure perfect alignment with token boundaries.
* **One-Click Outside-Tag Completion:** Easily assign the `O` (Outside) tag to all remaining unannotated tokens with a single click.
* **Standardized Export:** Directly export your annotations into formats compatible with major NLP libraries (Hugging Face Transformers, spaCy, Flair). Supported formats include:
  * BIO format
  * Structured JSON
  * Tabular XLSX and CSV
* **Customizable Labels:** Define your own label schema and colors tailored to your specific domain.

## How to Use the Application

This repository contains the compiled, ready-to-use version of AutoLabel-NER.

1. Download the `AutoLabel-NER.exe` file from this repository.
2. Double-click the executable to launch the application (no installation required).
3. Click **Open File** to load your text document.
4. Use **Edit Labels** to define your entity categories and assign colors/shortcuts.
5. Highlight text in the document and click the corresponding label button (or use keyboard shortcuts 1-9) to annotate.
6. Toggle **Auto-Tag Similar Instances** to automatically label recurring entities.
7. Click **Label Rest as O** when finished to complete the BIO sequence.
8. Click **Save Data** to export your annotated dataset.

## Paper / Citation
This tool was introduced in the paper:
*Boudribila, A., Tajer, A., & Boulghasoul, Z. "AutoLabel-NER: A Lightweight Offline Annotation Tool for Building Custom Named Entity Recognition Datasets."*
