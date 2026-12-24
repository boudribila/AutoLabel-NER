AutoLabel-NER is a free, offline annotation tool for building Named Entity Recognition (NER) datasets.

**To start:** download `AutoLabel-NER.exe` below and double-click it (Windows 10 or 11, 64-bit). No installation, account, or network connection is needed. The [step-by-step guide](https://github.com/boudribila/AutoLabel-NER#step-by-step-guide-for-beginners) explains the first annotation.

SHA-256: `DB2C09321C72896854BF65534D20BD9E2796E60CB67BD6605C7C4919AC17626A`

## New

- Start page with an example of eight annotated industrial systems
- Review of inconsistent and missing labels
- Pre-annotation from earlier projects
- Comparison of two annotators: Cohen's kappa, entity F1 score, and differences
- Keyboard selection, search, and recovery of unsaved work

## Corrected

In version 1.0.0, the BIO, CSV, and XLSX exports gave the tag `O` to every word of an entity after the first one, and stopped at the first double quotation mark. To repair a file, open its JSON project in this version, then use **Save Data**.

## Cite

Boudribila, A., Tajer, A., & Boulghasoul, Z. (2025). AutoFactory dataset to support AI in manufacturing systems. *Data in Brief*, 62, 111938. https://doi.org/10.1016/j.dib.2025.111938
