# AutoFactory-NER Labeling Tool for Manufacturing Systems
AutoFactory-NER is a specialized application designed to streamline the annotation of named entities within requirement specifications for manufacturing systems. It is particularly valuable for researchers and engineers engaged in automating manufacturing processes through artificial intelligence. This tool aids in structuring textual data by identifying and classifying key components such as actuators, pre-actuators, and sensors.

Below is a screenshot of the NER Labeling Tool's user interface, showcasing its features and functionality:

![NER Labeler Interface](https://raw.githubusercontent.com/boudribila/AutoFactory-NER/refs/heads/main/screenshot_of_NER_Labeler_Interface.png?token=GHSAT0AAAAAAC7YZEZFYXPHFFV6WWQJIRPSZ6HIS3A)

## Key Features

- **User-Friendly Interface:**
  - Constructed with `customtkinter`, the tool provides a modern and customizable user interface.
  - Users have the option to switch between light and dark modes for optimal visual comfort.

- **Entity Labeling:**
  - Users can select text segments and apply predefined labels such as "ACTUATOR," "SENSOR," and others.
  - Labels are color-coded for easy visual identification, and users can customize these colors to suit their preferences.

- **Tag Management:**
  - The tool supports the addition, modification, or deletion of labels, offering flexibility for various data types.
  - An auto-tagging feature allows for the automatic labeling of all similar instances of selected text, enhancing efficiency.

- **Data Analysis and Export:**
  - Provides real-time statistics on text, including token count, sentence count, and labeled entities.
  - Labeled data can be exported in multiple formats, including JSON, TXT (BIO format), XLSX, and CSV, facilitating integration with diverse research workflows.

- **Advanced Features:**
  - Zoom functionality to adjust text size for better readability.
  - Context menu for quick actions such as tag removal.
  - Prevents overlapping tags to maintain clean and consistent data.

## Usage

1. **File Loading:** Users can load text files containing requirement specifications.
2. **Labeling:** By selecting text and applying labels, users can structure data for AI model training.
3. **Export:** Once labeling is complete, data can be saved and exported for further use.

## Installation

To utilize the NER Labeling Tool, ensure that Python is installed on your system. Additionally, you will need to install the following Python libraries:

1. **Python:** Ensure Python is installed on your system. You can download it from the official [Python website](https://www.python.org/).

2. **Required Libraries:**
   - Install the necessary libraries using pip:
     ```bash
     pip install customtkinter nltk pandas
     ```

3. **Running the Tool:**
   - Once the libraries are installed, you can run the tool by executing the script:
     ```bash
     python ner_labeler.py
     ```

## Conclusion

The NER Labeling Tool is designed to simplify the preparation of data for manufacturing automation systems. It offers a flexible and powerful solution for researchers aiming to transform textual specifications into structured data usable by AI. By employing this tool, researchers can enhance the efficiency and accuracy of their AI models, thereby contributing to advancements in industrial automation.

This detailed description is intended to guide researchers in effectively using and leveraging the tool's capabilities, while highlighting its benefits for research in manufacturing system automation.

