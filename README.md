# Wikidata Lexeme Explorer

A lightweight, single-file web tool to discover random words (Lexemes) or search for specific ones from Wikidata in Punjabi, Hindustani, and Persian. This tool helps Wikimedians visualize data, learn new words, and identify gaps in Lexeme coverage.

[**Tool Link**](https://kuldeepburjbhalaike.github.io/Lexeme-Explorer/)

## ✨ Features

* **Dual Modes:**
    * **🎲 Random Mode:** Discover new words serendipitously.
    * **🔍 Search Mode:** Find specific Lexemes by **ID** (e.g., `L43403`) or by **Text** (e.g., `Mansa`).

* **Smart Search:**
    * **Global Text Search:** Searches across all languages to find matching lemmas.
    * **Disambiguation List:** Displays a list of up to 50 matching results with descriptions, allowing you to select the exact word you are looking for (e.g., distinguishing between *Mansa* in Punjabi vs. *Manso* in Esperanto).
    * **Fast Lookups:** Uses the Wikidata Action API for instant text matching.

* **Multi-Language Support:** specifically optimized for:
    * Punjabi (ਪੰਜਾਬੀ)
    * Hindustani (हिंदुस्तानी/ہندوستانی)
    * Persian (فارسی)

* **Grammar Filters:** Filter random results by **Noun**, **Verb**, **Adjective**, **Phrase**, **Proverb**, or **Idiom**.

* **Rich Data Display:**
    * Definitions (Glosses)
    * Synonyms
    * Translations (in English, Hindi, Punjabi, Urdu, and Persian)
    * Grammatical Gender (P5185)
    * "Derived From" links (P5191)

* **Gap Finding:** If a category (e.g., "Punjabi Proverbs") is empty, the tool provides a direct link to create the first entry.

* **Dark/Light Mode:** Automatically detects system preference with a manual toggle switch.

## 🚀 How to Use

### Method 1: Run Locally
1.  Download the `index.html` file.
2.  Open it in any modern web browser (Chrome, Firefox, Edge).
3.  No server or installation required!

### Method 2: Host on GitHub Pages
1.  Create a new repository on GitHub.
2.  Upload `index.html`.
3.  Go to **Settings** > **Pages**.
4.  Select the `main` branch as the source.
5.  Access the tool using the provided GitHub Pages URL.

## 🧠 How it Works (Technical)

This tool employs a **Hybrid Architecture** to ensure both randomness and speed:

### 1. Random Discovery (SPARQL)
Standard `ORDER BY RAND()` queries on Wikidata are often cached aggressively. We use a **Count & Offset Strategy**:
* **Count:** Sends a SPARQL query to count total items matching the filters.
* **Jump:** Calculates a random number between `0` and `Total - 1`.
* **Fetch:** Sends a second query using `LIMIT 1 OFFSET [RandomNumber]` to fetch a fresh item.

### 2. Search (Action API + SPARQL)
SPARQL is slow for text search. We solve this by splitting the task:
* **Find ID:** Uses the **Wikidata Action API** (`wbsearchentities`) to instantly find Lexeme IDs matching the user's input text.
* **Fetch Details:** Once the user selects an ID, the tool passes it to SPARQL to retrieve complex relationships like senses, translations, and derived forms.

## 🛠️ Technologies Used

* **HTML5 / CSS3** (CSS Variables for theming)
* **JavaScript (ES6+)**
* **Wikidata Query Service (SPARQL)**
* **Wikidata Action API**
* **Fetch API**

## 📄 License

This project is open source. You are free to use, modify, and distribute it.

## ❤️ Credits

* Made with ❤️ by [Kuldeep](https://meta.wikimedia.org/wiki/User:Kuldeepburjbhalaike)
* Powered by [Wikidata](https://www.wikidata.org/)
