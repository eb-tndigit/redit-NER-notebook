# NER Person Extractor & Anonymizer

This notebook implements a pipeline to identify personal names within text data and replace them with a placeholder tag (`<Persona>`). It leverages a local instance of the **Tint API** (an Italian NLP pipeline) to perform Named Entity Recognition (NER).

## Project Overview

The primary goal is to process a dataset containing email-like communications (subject and body) and anonymize them by extracting entities specifically tagged as `PER` (Person).

### Key Activities

1.  **Environment Setup**:
    * Installation of required libraries: `pandas` and `requests`.
    * Configuration of the Tint API endpoint (`http://localhost:9999/re-api/tint`).

2.  **Data Loading**:
    * Loads a CSV dataset (`2026-04-07_ds_anonimizzazione_v01.csv`) containing two main text columns: `Oggetto` (Subject) and `Corpo` (Body).

3.  **Entity Extraction Logic**:
    * **`extract_per_entities`**: A logic block that parses the complex JSON response from Tint. It iterates through sentences and tokens, specifically looking for the `PER` NER tag. It includes logic to handle multi-word names (e.g., "Mario Rossi") as a single entity.
    * **Character Offsets**: The extractor tracks the start and end character positions of each identified name.

4.  **Anonymization Pipeline (`extractor` function)**:
    * Sends text strings to the NLP API.
    * Receives the list of identified persons.
    * If the `trim_per_entity` flag is set, it performs string replacement to substitute sensitive names with the `<Persona>` label.

5.  **Batch Processing**:
    * The notebook iterates through the entire input DataFrame.
    * It applies the anonymization logic to both the `Oggetto` and `Corpo` fields for every row.
    * Results are stored in a new structured list, keeping references to the original indices.

6.  **Data Export**:
    * Consolidates the processed data into a final DataFrame (`df_final`).
    * Exports the results to `extracted_results.csv` using `utf-8-sig` encoding to ensure compatibility with Italian character sets.

---

## Technical Requirements

* **Python 3.12+**
* **Libraries**: `pandas`, `requests`
* **External Service**: A running instance of the **Tint NLP server** on `localhost:9999`.

## Output Format
The resulting CSV contains:
* `original_index`: Reference to the source row.
* `original_oggetto` / `original_corpo`: The raw input text.
* `extracted_oggetto` / `extracted_corpo`: The anonymized text containing `<Persona>` placeholders.

    extracted_oggetto / extracted_corpo: The anonymized text containing <Persona> placeholders.
