# AutoLabel-NER: offline annotation tool for Named Entity Recognition (NER)

[![Release](https://img.shields.io/github/v/release/boudribila/AutoLabel-NER)](https://github.com/boudribila/AutoLabel-NER/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.txt)
[![DOI](https://img.shields.io/badge/Cite-10.1016%2Fj.dib.2025.111938-blue.svg)](https://doi.org/10.1016/j.dib.2025.111938)

**AutoLabel-NER is a free Windows desktop application for labelling text and building custom NER datasets.** Label a phrase once, and the tool labels its other occurrences. Check the result, then export it to BIO, JSON, CSV, and Excel, ready for spaCy, Flair, or Hugging Face Transformers.

Everything stays on your computer: no server, no account, no network connection.

**[Download AutoLabel-NER for Windows](https://github.com/boudribila/AutoLabel-NER/releases/latest/download/AutoLabel-NER.exe)** · [Step-by-step guide](#step-by-step-guide-for-beginners) · [Export formats](#export-formats) · [Questions](#frequently-asked-questions) · [Citation](#citation)

![AutoLabel-NER, an offline NER annotation tool, with eight annotated industrial systems](screenshot.png)

## Why AutoLabel-NER?

To train an NER model, every word of a text needs a tag. Doing this by hand is slow, and small mistakes damage the training data. AutoLabel-NER is made for researchers and domain experts who must label a text themselves, especially when it is confidential.

| Problem | What AutoLabel-NER does |
| --- | --- |
| The same phrase appears hundreds of times | **Labels all its occurrences** in one action, which one undo can cancel |
| A mouse selection cuts a word or takes a comma | **Always selects whole words**, so entity boundaries follow the tokens |
| The same phrase receives different labels | **Lists the inconsistencies** and takes you to each occurrence |
| A new text starts from zero | **Reuses the labels** of your earlier projects |
| You must report the agreement between annotators | **Computes Cohen's kappa and the entity F1 score** |
| The text is confidential | **Works offline**: the text stays in local files |

## Measured results

Measured on a corpus of 279,922 tokens and 37,658 entities, built from [AutoFactory](https://huggingface.co/datasets/boudribila/AutoFactory):

| Measure | Result |
| --- | --- |
| Annotation actions saved by propagation (simulated annotator) | **42% to 79%**, depending on the length of the document |
| Differences between the exported tags and the reference | **0** of 279,922, in all four formats |
| F1 score of labels reused on new texts, against expert labels | **0.979** (precision 95.9%, recall 99.9%) |
| Time to open the whole corpus as one document | **1.3 s** on a desktop computer |

These values come from one corpus with many repeated phrases. A more varied text would gain less.

## Step-by-step guide for beginners

You do not need to know programming. The first annotation takes a few minutes, with the example included in the tool.

**Three words to know**

- An **entity** is a phrase that interests you, for example *limit switch*.
- A **label** is the type that you give to it, for example `SENSOR`.
- A **token** is a word, a number, or a punctuation mark. Tokens outside any entity receive the tag `O` (Outside).

### Step 1. Download the tool

1. Click **[Download AutoLabel-NER.exe](https://github.com/boudribila/AutoLabel-NER/releases/latest/download/AutoLabel-NER.exe)** (about 55 MB, Windows 10 or 11, 64-bit).
2. Open your **Downloads** folder and double-click `AutoLabel-NER.exe`. There is nothing to install, and Python is not needed.

Windows may show the message *Windows protected your PC*, because the file has no paid digital signature. If you downloaded it from this page, click **More info**, then **Run anyway**.

<details>
<summary>Optional: check that the file is the original one</summary>

In PowerShell, run `Get-FileHash "$HOME\Downloads\AutoLabel-NER.exe"`. For version 2.0.0, the result must be:

```
DB2C09321C72896854BF65534D20BD9E2796E60CB67BD6605C7C4919AC17626A
```

</details>

### Step 2. Open the example

The start page appears. Click **Try the example**. It opens a text that describes eight industrial systems.

![Step 2: start page of AutoLabel-NER with the button Try the example](docs/start_page.png)

### Step 3. Select a phrase

With the mouse, select `double-acting cylinder` in the first sentence. If your selection is not exact, the tool extends it to whole words.

![Step 3: a phrase selected in the text](docs/step_select.png)

### Step 4. Give it a label

Press the key `1`, or click the button **1 ACTUATOR**. The phrase becomes coloured. The tool also finds the same phrase in the rest of the text: here, **3 occurrences are labelled in one action**.

![Step 4: the phrase and its other occurrences are labelled ACTUATOR](docs/step_label.png)

Continue with the other phrases of the first system:

| Select | Press | Label |
| --- | --- | --- |
| `5/2-way solenoid valve` | `2` | PREACTUATOR |
| `FL limit switch` | `3` | SENSOR |
| `BL limit switch` | `3` | SENSOR |
| `cylinder` (second sentence) | `1` | ACTUATOR |

**Tip.** Label long phrases first. If you start with `cylinder`, the tool also labels this word inside longer names.

**A mistake?** Press `Ctrl`+`Z` to undo. To remove a label, select the phrase and press `Delete`.

### Step 5. Check your work

Open the **Review** tab on the right. It shows the phrases that received different labels and those that you forgot in some places. Click a line to go to each occurrence, then correct it.

![Step 5: the Review tab lists inconsistent and missing labels](docs/review_panel.png)

### Step 6. Complete the other words

When all your entities are labelled, click **Label Rest as O**. All the remaining words receive the tag `O`, and the progress bar reaches 100%.

### Step 7. Save the results

Click **Save Data**, choose a folder and a file name, then click **Save**. The tool writes four files: JSON, TXT (BIO), CSV, and Excel.

![Step 7: the Save Data window with the four export formats](docs/step_save.png)

**To continue later**, click **Open a project** on the start page and choose your `.json` file.

### Step 8. Work on your own text

1. **Prepare the text.** Save it as a plain-text file (`.txt`). In Word: **File**, **Save As**, **Plain Text**.
2. **Open it.** Click **Open a text** on the start page, or **Open File** in the main window.
3. **Choose your labels.** Click **Edit Labels**. Write the name of each label, click the coloured square to change its colour, or click **Add Label**. Then click **Apply**.
4. **Label, check, and save** as in steps 3 to 7.

![Step 8: the Edit Labels window, to define your own NER labels](docs/step_labels.png)

### The whole process in one picture

![Workflow of NER annotation with AutoLabel-NER in six steps](docs/workflow.png)

The folder [`examples`](examples) contains the text of the example and the expected results (`industrial_systems_labelled.*`), so you can compare them with yours.

## Features

### Find inconsistent labels

The **Review** tab lists the phrases that have several labels, or that are labelled only in some places. A click takes you to each occurrence.

### Measure inter-annotator agreement

**Compare Annotators** compares two projects on the same text. It gives Cohen's kappa, the entity F1 score, and the list of differences.

![Inter-annotator agreement: Cohen's kappa, entity F1 score, and list of differences](docs/annotator_agreement.png)

### Pre-annotate new texts

**Pre-annotate from Project** applies the phrases labelled in earlier projects to the open text. No trained model is needed. A phrase that had several labels is left to you.

### Work safely

- Undo and redo, search, and light or dark theme.
- Unsaved work is copied every minute to `.autolabel_ner/recovery.json` in the user folder and offered at the next start. The copy is deleted after saving or a normal exit.
- The project file records the active annotation time and the number of actions, so you can report the annotation effort.
- **Text Settings** sets the language of the sentence splitter, and whether a line break ends a sentence.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `1` to `9` | give the label with this number |
| `0` | mark as Outside |
| `Left`, `Right` | previous, next word |
| `Shift`+`Left`, `Shift`+`Right` | shorten, extend the selection |
| `Delete` | remove the annotation |
| `N` | next word without annotation |
| `A` | Auto-Tag on or off |
| `Ctrl`+`Z`, `Ctrl`+`Y` | undo, redo |
| `Ctrl`+`O`, `Ctrl`+`S`, `Ctrl`+`E` | open a text, save the project, Save Data |
| `Ctrl`+`F` | find |

## Export formats

| File | Content | Typical use |
| --- | --- | --- |
| `.txt` | BIO (IOB2): `token tag` on each line, a blank line between sentences | training an NER model |
| `.json` | the project: text, labels and colours, entities with character offsets, tag of every token | resuming or sharing the work |
| `.csv` | `Sentence;Token;Tag`, UTF-8, separator `;` | data analysis |
| `.xlsx` | the same table | reading in Excel |

For example, the first words of the sample text give:

```
The O
double-acting B-ACTUATOR
cylinder I-ACTUATOR
is O
controlled O
```

### Load the annotations in Flair, Hugging Face, or spaCy

```python
# Flair
from flair.datasets import ColumnCorpus
corpus = ColumnCorpus("folder", {0: "text", 1: "ner"}, train_file="corpus.txt")

# Hugging Face
from datasets import Dataset
blocks = open("corpus.txt", encoding="utf-8").read().strip().split("\n\n")
rows = [[line.split(" ") for line in block.split("\n")] for block in blocks]
data = Dataset.from_dict({"tokens": [[t for t, _ in r] for r in rows],
                          "ner_tags": [[g for _, g in r] for r in rows]})
```

```
# spaCy
python -m spacy convert corpus.txt . -c ner -n 1
```

## Frequently asked questions

**Does AutoLabel-NER send my text to the Internet?**
No. It runs on your computer, without a server or an account. The language files it needs are included.

**Does it use an AI model?**
No. It compares words with exact rules, so the result is predictable. It prepares the data with which you train your own model.

**Is it free?**
Yes, under the MIT License, for research, teaching, and commercial work.

**Does it work on macOS or Linux?**
The application provided here is for Windows 10 and 11, 64-bit.

**Which domains can I use it for?**
You define the labels, so the text can come from any domain: industrial, medical, legal, financial, and others. It has been evaluated on industrial specifications in English.

**Which languages are supported?**
Words are split with the NLTK tokenizer, designed for English. Sentence models for French, German, Italian, Portuguese, and Spanish are included, but the tool has not been evaluated in these languages. Languages written without spaces, such as Chinese, are not supported.

**Can several people annotate the same text?**
Yes, each in their own file. **Compare Annotators** then shows where they differ. For shared online projects, use a server-based tool such as doccano, Label Studio, or INCEpTION.

**What can it not do?**
Entities are flat: no nested entities and no relations. Propagation compares words, not meaning, so turn it off for short or ambiguous words.

**Can I open projects made with version 1?**
Yes. Their misplaced `O` labels are repaired.

## Changes in version 2.0.0

- **Corrected**: in version 1.0.0, the BIO, CSV and XLSX exports gave the tag `O` to every word of an entity after the first one, and stopped at the first double quotation mark. Export again any file produced with version 1.0.0: open its JSON project, then **Save Data**.
- The JSON project now contains the label set, the colours and the character offsets.
- New: start page, review of inconsistencies, pre-annotation, comparison of annotators, keyboard selection, search, and recovery copy.

## Citation

If AutoLabel-NER helps your research, please cite this article. It presents AutoFactory, the open corpus annotated with the tool:

> Boudribila, A., Tajer, A., & Boulghasoul, Z. (2025). AutoFactory dataset to support AI in manufacturing systems. *Data in Brief*, 62, 111938. https://doi.org/10.1016/j.dib.2025.111938

```bibtex
@article{boudribila2025autofactory,
  title   = {{AutoFactory} dataset to support {AI} in manufacturing systems},
  author  = {Boudribila, Abderrahmane and Tajer, Abdelouahed and Boulghasoul, Zakaria},
  journal = {Data in Brief},
  volume  = {62},
  pages   = {111938},
  year    = {2025},
  doi     = {10.1016/j.dib.2025.111938}
}
```

The corpus was then used to compare transformer models for entity extraction:

> Boudribila, A., Tajer, A., & Boulghasoul, Z. (2025). Intelligent extraction of manufacturing system components from natural language using transformer models. *International Journal of Production Research*, 63(24), 10608–10632. https://doi.org/10.1080/00207543.2025.2554311

## Authors

Abderrahmane Boudribila, Abdelouahed Tajer, and Zakaria Boulghasoul, National School of Applied Sciences (ENSA), Cadi Ayyad University, Marrakech, Morocco.

Questions and suggestions are welcome in the [issues](https://github.com/boudribila/AutoLabel-NER/issues). If the tool is useful to you, a star helps other researchers to find it.

## License

[MIT](LICENSE.txt): free to use, modify, and share, including for commercial work.
