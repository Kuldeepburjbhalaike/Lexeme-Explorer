# 🎲 Wikidata Lexeme Explorer

A lightweight, single-file web tool to discover random words (Lexemes) from Wikidata in Punjabi, Urdu, and Persian. This tool helps Wikimedians visualize data, learn new words, and identify gaps in Lexeme coverage (e.g., missing proverbs or idioms).

[**Tool Link**](https://kuldeepburjbhalaike.github.io/Lexeme-Explorer/)

## ✨ Features

* **Multi-Language Support:** Specifically optimized for:
* Punjabi (ਪੰਜਾਬੀ)
* Urdu (اردو)
* Persian (فارسی)


* **Grammar Filters:** Filter results by **Noun**, **Verb**, **Adjective**, **Phrase**, **Proverb**, or **Idiom**.
* **Rich Data Display:**
* Definitions (Glosses)
* Synonyms
* Translations (in English, Hindi, Punjabi, Urdu, and Persian)
* Grammatical Gender (P5185)
* "Derived From" links (P5191)


* **True Randomness:** Uses a "Count & Offset" strategy to bypass Wikidata's server-side caching, ensuring a fresh result every time.
* **Gap Finding:** If a category (e.g., "Punjabi Proverbs") is empty, the tool provides a direct link to create the first entry.
* **Dark/Light Mode:** Automatically detects system preference with a manual toggle switch.

## 🚀 How to Use

### Method 1: Run Locally

1. Download the `index.html` file.
2. Open it in any modern web browser (Chrome, Firefox, Edge).
3. No server or installation required!

### Method 2: Host on GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html`.
3. Go to **Settings** > **Pages**.
4. Select the `main` branch as the source.
5. Access the tool using the provided GitHub Pages URL.

## 🧠 How it Works (Technical)

Standard `ORDER BY RAND()` queries on Wikidata are often cached aggressively by the Blazegraph server, leading to repeated results. This tool solves that using a **Two-Step Fetch Strategy**:

1. **Count:** The tool sends a SPARQL query to count the total number of items matching the selected Language and Category.
2. **Jump:** JavaScript calculates a random number between `0` and `Total - 1`.
3. **Fetch:** A second query uses `LIMIT 1 OFFSET [RandomNumber]` to fetch a specific item directly.

## 🛠️ Technologies Used

* **HTML5 / CSS3** (CSS Variables for theming)
* **JavaScript (ES6+)**
* **Wikidata Query Service (SPARQL)**
* **Fetch API**

## 📄 License

This project is open source. You are free to use, modify, and distribute it.

## ❤️ Credits

* Made with ❤️ by [Kuldeep](https://meta.wikimedia.org/wiki/User:Kuldeepburjbhalaike)
* Powered by [Wikidata](https://www.wikidata.org/)
